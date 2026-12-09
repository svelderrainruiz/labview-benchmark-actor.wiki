# ADR-0103: Windows post-Stop trace collection transaction (part 3 of 4)

### Path safety

- Only absolute paths on a local drive letter are accepted; UNC, device,
  relative, drive-root and alternate-stream spellings, and an inbox and run
  folder nested in each other, are refused before the helper starts. The
  helper refuses drives that are not fixed/removable and volumes that are not
  NTFS or ReFS.
- Every component of both paths is opened by handle relative to its held
  parent (`NtCreateFile` with `RootDirectory`, `FILE_DIRECTORY_FILE`,
  `FILE_OPEN_REPARSE_POINT`; the root via `CreateFileW` with
  `FILE_FLAG_BACKUP_SEMANTICS | FILE_FLAG_OPEN_REPARSE_POINT`). Any reparse
  point (`FileAttributeTagInfo`) is `unsafe-path`. Each component's volume
  serial and 128-bit file id (`FileIdInfo`) are recorded; if the run chain
  contains the inbox folder or the inbox chain contains the run folder (e.g.
  reached through an 8.3 short-name alias that defeats the string check), it
  is `unsafe-path`. The handles stay open
  without `FILE_SHARE_DELETE`, so no component can be renamed or replaced
  during the transaction.
- Enumeration uses `GetFileInformationByHandleEx`
  (`FileFullDirectoryRestartInfo`/`FileFullDirectoryInfo`) on the held handle.
- Sources open relative to the held inbox handle with `FILE_OPEN_REPARSE_POINT
  | FILE_NON_DIRECTORY_FILE` and share `FILE_SHARE_READ` only. A sharing
  violation means another process still has the file open for writing (or
  without read sharing) and is refused as `busy`. That is a writer-not-finished
  **signal**: a writer that closes between writes is not detected, so the
  explicit acknowledgement in the next slice remains required. While held,
  sources cannot be written, renamed or deleted. Each source's length,
  last-write time and change time are snapshotted by handle immediately after
  that source is opened, before the next source is opened (so an attribute
  write to an earlier source while a later part is being opened shows as a
  change rather than being absorbed into its baseline), and
  compared after its copy, again after an existing destination is re-hashed,
  and again at `commit` or before a recovered receipt. Any difference (a part still
  growing or touched, e.g. through an attribute write the read-only share
  does not block) is `busy` and retryable, never a copied half-written part.


### Run admission

One collection attempt per run folder runs at a time. After both chains are
open and before the inbox or the run folder is listed, the helper creates or
opens the named mutex `Local\LbaTraceCollect.Run.<volume serial>.<file id>`
with `System.Threading.Mutex` (no extra P/Invoke). The key is the run folder's
identity, read with `FileIdInfo` from the handle the helper already holds,
never its path, so another case, an 8.3 short name or any other spelling of
the same folder gives the same key, and different run folders never share
one. The helper tries the mutex once, without waiting (`WaitOne(0)`):

- Held by another attempt: the result is `busy` (another trace collection of
  this run folder is in progress), before any
  listing, creation or change in the run folder, and without `leftovers`
  (nothing was listed). `busy` is retryable: the retry is admitted once that
  attempt has finished. Before `opened` this is the only `busy` the helper
  reports, so Node names the run folder rather than DETT or NI I/O Trace.
- Abandoned (`AbandonedMutexException`: the previous holder died without
  releasing it, while another process still had the mutex open): that
  holder cannot still be collecting, so the attempt is admitted. When no
  other process has it open, a dead holder's mutex simply no longer exists.
- Any other failure to open or wait on the mutex is `io-error`.

The helper holds the mutex until it has written its terminal reply and
released every other handle, and releases it on every path (in a `finally`);
Windows releases a killed helper's. Every result except `io-error` with
`cleanup: 'unconfirmed'` is returned only after the helper has exited, so a
sequential retry after such a result is never refused by the attempt it
follows. With `cleanup: 'unconfirmed'` the helper may still be running and
holding admission and its handles (see Outcomes): the caller must not retry
until the helper's exit is confirmed (a retry before then can be `busy`).
Because one attempt at a time lists and creates in a run folder, the
leftover limit (see Existing destinations and interruptions) is a bound for
the run, not only for one listing.

The scope is one Windows session: the same session ID (the console session or
one RDP session). `Local\` is that session's kernel object namespace
([Kernel object namespaces](https://learn.microsoft.com/en-us/windows/win32/termserv/kernel-object-namespaces)),
which separates session IDs, not authentication logons (LSA logon IDs).
Attempts in other sessions (another signed-in user's session, a service in
session 0, another remote session) do not see the mutex and are out of scope,
as are non-Windows platforms (which never collect). Within one session,
processes running under other credentials or logons (for example through
`runas`) reach the same mutex, subject to its security descriptor: an attempt
that may open it is serialized with the others (`busy`), and one that is
denied access is `io-error` before anything is listed. A process in the same session
that opens and holds the mutex name can make attempts on that run folder
`busy`, or `io-error` if it denies access; it cannot make one succeed.


### Staging, publication and receipt

- Staging is `<run>\.lba-trace-staging-<generation>` (32 hex digits from a
  CSPRNG), created with `FILE_CREATE` relative to the held run handle on the
  destination volume. Every attempt draws a fresh generation, so its staging
  and temporary-receipt names never coincide with an earlier attempt's
  leftovers; a generation whose names are already present (only possible
  when one is injected) is refused as `conflict` before anything is created,
  and `FILE_CREATE` would refuse the collision anyway. Members are created with `FILE_CREATE`, written, flushed,
  closed and re-read from staging before `ready`.
- Publication is `NtSetInformationFile(FileRenameInformation)` on the held
  staging handle with `RootDirectory` = the held run handle and
  `ReplaceIfExists = FALSE`. An existing name gives
  `STATUS_OBJECT_NAME_COLLISION` → `conflict`; nothing is overwritten. The
  published folder is verified again through the same handle, and its
  members stay open read-shared only until the receipt is committed (step 7).
- The receipt `<run>\trace-collection.json` (schema `lba-trace-collection@1`)
  sits outside `NITraces`. It is written to
  `.lba-trace-collection-<generation>.tmp` with `FILE_CREATE`, flushed and
  renamed without replacement. It holds `status`, `generation`, `startedUtc`,
  `publishedUtc`, `recovered` and, per member, `name`, `kind`, `sequence`,
  `bytes` and `sha256` — names only, never paths or account names.
  `startedUtc` is read when the collection starts; `publishedUtc` when Node
  requests publication after the final recheck (for a recovered receipt, when
  recovery requests the receipt commit, since the original publication time
  is unknown). Both are canonical `toISOString()` UTC instants.
- The inbox is never written, moved or deleted. Old traces remain the
  operator's to archive.


### Existing destinations and interruptions

- `NITraces` present: the helper hashes the sources and the destination;
  identical names (case included), lengths and SHA-256 with a matching receipt
  is `already-collected` and nothing is written. Any other content, an extra
  file, a non-folder destination or a receipt that does not match is
  `conflict`, left untouched. A receipt is evidence only if it is valid UTF-8
  (otherwise the helper refuses it as `conflict`, like an oversized one),
  parses as `lba-trace-collection@1` and both timestamps are canonical, real
  UTC instants (exactly their own `toISOString()`; `2026-02-30` or `24:00` is
  `conflict`). A destination that is a junction/link is
  `unsafe-path`. A receipt without `NITraces` is `conflict`. A published
  member that another program holds open incompatibly when the destination is
  described or re-hashed (a sharing violation) is `conflict`, left untouched,
  exactly as on first publication; any other read failure stays `io-error`
  (`busy` is kept for inbox sources and run admission). After hashing,
  the helper re-hashes the destination, re-checks every source snapshot (a
  source touched after its own hash is `busy`, never a verified no-op) and
  re-enumerates the inbox through the held handles (`hashed`); Node re-plans
  and refuses a late part as `changed` and
  a destination that changed since it was opened as `conflict`, so a no-op
  is never confirmed against a stale listing. Node then validates the
  existing receipt and, only if it matches, sends `confirm`: the helper
  repeats the full stability check (destination re-hash, source snapshots,
  inbox candidate entries) and answers `confirmed`, so a split that appears
  between `hashed` and the acknowledgement is `changed`, not
  `already-collected`. A mismatching receipt is refused with `abort`.
- Recovery is by verification, never assumption, and deletion is
  **owned-only**: a helper deletes only objects it created itself in this
  attempt, each re-checked on the handle that deletes it against the name and
  identity (volume serial and file id) recorded when it was created. It never
  opens, empties or deletes anything an earlier attempt left — a staging
  folder or temporary receipt from an interrupted or killed attempt, of
  whatever type and contents, even one holding only plain files named as
  this plan's members. A matching name is no proof of ownership, and neither
  is a file id saved after its handle closed (a hard link shares it). Node
  reports such entries (run-folder names matching
  `.lba-trace-staging-<32 hex>` or `.lba-trace-collection-<32 hex>.tmp`) by
  name only, sorted, as `leftovers` on the result, for the operator to check
  and remove; the new attempt works under its own fresh generation, so
  collection is not blocked. Leftovers sit beside `NITraces`, not in it, and
  the receipt is `trace-collection.json`, so they take no part in
  `already-collected`, recovery or any membership check. Accumulation is
  bounded: an interrupted attempt leaves at most one staging folder or one
  temporary receipt (it never holds both at once), and while 4 or more
  leftovers (`TRACE_COLLECTION_LEFTOVER_LIMIT`) are present, an attempt that
  could create another (a first collection, or receipt recovery) is refused
  as `conflict` before anything is created. Run admission makes this a bound
  for the run rather than for one listing: no other attempt in the same
  Windows session can list or create in the run folder between this attempt's listing
  and its creation, so with 3 leftovers the one admitted attempt brings the
  run to at most 4 of the collector's entries, and the next is refused.
  `leftovers` still names every exact match; it is never truncated. Checking
  an existing destination against its matching receipt creates nothing and
  still answers `already-collected` (with `leftovers`).
  A crash between publication and receipt leaves `NITraces` without a
  receipt; the retry verifies it against the inbox and writes the receipt
  with `recovered: true` (`already-collected`). Before any receipt the helper
  re-hashes the destination first, then re-checks the sources and the inbox's
  candidate entries, so a source touched during that final hash is `busy`, a
  late part or competing export is `changed`, and no receipt is written. A
  helper failure before publication deletes the files it staged (each only
  while it is still the file created under that name) and then the folder; a
  staging folder that still holds someone else's file, or whose ownership
  could not be established, is left in place. A killed helper cannot clean
  up: its staging or temporary receipt stays, and later attempts report it as
  a leftover and never delete it.


### Outcomes

`collected` and `already-collected` carry the receipt. Refusals:
`busy`, `missing`, `gap`, `competing-set`, `invalid-name`, `changed`,
`conflict`, `unsafe-path`, `io-error`, and `unsupported-platform` (any non-
Windows platform, returned without starting a process or touching a profile).
A refusal carries `cleanup` only with `io-error`: `'unconfirmed'` when a
helper process was created and could not be confirmed to have exited (the
caller must not retry until it has; after an unexpected exception that
exception is the `cause`), `'not-started'` when the helper process could not be
created, so nothing was opened or changed.
`busy` covers an inbox source that is still open or changing and another
attempt holding the run folder's admission; both are retryable.
A result carries `leftovers` exactly when Node received a valid `opened` (the
helper's listing of the run folder): the names of every staging folder and
temporary receipt earlier attempts left there, sorted, never truncated, and
`[]` when there are none. A result that ended before Node received a valid
`opened` — a refusal while the folders, the destination or the receipt were
inspected, a `busy` admission, a helper that could not start, a refused path
or another platform — omits the property, and that omission is not proof that
the run folder holds no leftovers. The `#224` UI can show them as
"left by an interrupted collection; check and remove".
The inbox and run folder are explicit parameters; the module never derives
`%USERPROFILE%`.

---

Generated from [docs/architecture/adr/ADR-0103-trace-collection-transaction.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0103-trace-collection-transaction.md) on `develop`. Edit the source in the repository, not this page.

