# ADR-0103: Windows post-Stop trace collection transaction (part 2 of 4)

### One process, one transaction, JSON lines

One helper holds every handle for the whole transaction. Node
(`src/traceCollect.ts`) drives it and decides the set with `traceInbox.ts`; the
helper carries **no naming policy** — the destination (`NITraces`), receipt,
staging and temporary-receipt names, and the planner's candidate suffixes
(`.txt`, `.xml`, `.det`, `.nitrace`, `.csv`, exported as
`TRACE_INBOX_CANDIDATE_SUFFIXES`), arrive in the `open` message.

1. `hello` → Node sends `open` (inbox, run folder, names, candidate suffixes).
2. Helper opens both chains and, before anything is listed, takes the run
   folder's admission (see Run admission): if another attempt holds it, the
   result is `busy`, with nothing listed, created or changed. It then
   enumerates the inbox and run folder through the held handles, describes an
   existing destination (entries, lengths, SHA-256) and reads an existing
   receipt → `opened`.
3. Node plans (planner refusals map to `missing`/`gap`/`competing-set`/
   `invalid-name`); planned members that are folders or reparse points are
   `unsafe-path`. Node lists the run folder's earlier-attempt leftovers
   (reported, never deleted; see Recovery), refuses `conflict` if one of them
   already carries this attempt's generation, or if there are
   `TRACE_COLLECTION_LEFTOVER_LIMIT` (4) or more and this attempt could
   create another, and sends `plan` with `mode` `stage` (no destination) or
   `compare` and the member names. The helper is never told to delete
   anything it did not create itself.
4. `stage`: the helper opens every source, creates the generation-named
   staging folder, copies, hashes, flushes and re-reads every staged copy →
   `ready` with names, lengths and SHA-256. Node validates the manifest
   (positive lengths: an empty export is `missing`).
5. `commit` → the helper re-enumerates the inbox through the held handle →
   `recheck`. Node re-plans; any added, removed or reclassified candidate, or
   a plan that now fails, is `changed` (late rollover part) and nothing is
   published.
6. `publish` (with the receipt text Node built) → the helper re-checks that
   every held source is unchanged and that the inbox's **candidate entries**
   (names ending in a candidate suffix, case-insensitively, plus any name the
   planner would refuse as `invalid-name` — not an exact Windows basename,
   e.g. a trailing dot or space — whatever it ends with, compared as a
   name-sorted set with their folder/reparse flags) still equal those Node
   approved at `recheck` (else `changed`; this closes the window between
   `recheck` and `publish`). Other files, such as `desktop.ini`, and the
   enumeration order are ignored, as [[LBA-REQ-141]] requires, while a new split
   part, a competing export, a second DETT or a late invalid name such as
   `Capture.000001.xml.` is still `changed`. The helper
   then renames staging to `NITraces` and verifies the published copy again
   (listing it before and again after hashing). Each published member is
   opened with share `FILE_SHARE_READ` only (no write, no delete sharing),
   hashed through that handle, and **the handle is kept open** → `verified`
   with the names, lengths and SHA-256 hashed through the held handles. A
   published member that another program already has open for writing (for
   example through a hard link from elsewhere) fails that open with a sharing
   violation: the result is `conflict`, no receipt is written and the folder
   is left in place (see below for why it is not `busy`).
7. Node checks that the `verified` reply is exactly the staged manifest:
   the same count, order, names, lengths and SHA-256 as Node's private,
   frozen copy of the manifest. A malformed, empty, reordered or different
   reply is a protocol `io-error` (Node sends `abort`), never an inbox
   outcome such as `missing` — unless the helper answers that `abort` by
   refusing the withdrawal as `conflict` (the published folder holds
   something it did not stage, or its ownership cannot be established, so it
   is left in place without a receipt). That `conflict` takes precedence,
   because it describes the folder the caller will find. Node then sends `seal` → the helper
   repeats the stability check — including that the published folder still
   lists exactly the verified members — just before the receipt is renamed
   into place, commits the receipt, and only then releases the held members
   (in a `finally`) → `published`. While they are held, a writer, a rename
   or a delete of a published member fails with a sharing violation, so the
   digests in the committed receipt are the bytes in `NITraces` at the
   moment the receipt is committed. Membership is guaranteed differently:
   the held handles do not stop a new name being created in the folder, and
   the last listing and the receipt rename are two steps, not one atomic
   operation. What is guaranteed is (a) the members' names and bytes, held
   from verification through the commit, and (b) the folder's membership as
   of the last listing immediately before the rename. A file created after
   that listing (or after the commit) is not prevented; it is detected
   later, because `already-collected` and receipt recovery require the
   folder's exact membership, so a retry reports `conflict`. On `abort` or a
   closed protocol at this pause, or if a source or inbox check fails after
   the rename, the helper releases the members (the withdrawal is a rename
   Windows refuses while a member is open) and withdraws the published
   folder **only while it provably holds nothing but what this helper
   staged**: exactly the staged names (case included), as plain files whose
   volume serial and file id equal those recorded when each was created. It
   is then renamed back to its staging name (never replacing anything) and
   only those files, each re-checked by identity, are deleted, then the
   empty folder; so no `NITraces` without a matching receipt is left behind.
   If the folder holds anything else (for example a file added after
   `verified`, or a replaced member), or its ownership cannot be established,
   it is left in place as `NITraces` without a receipt and the result is
   `conflict` (also after an `abort`, which the helper answers with that
   refusal). A listing or identity read that fails during this ownership
   check is handled exactly like a mismatch, never as an `io-error` that
   skips the restore: the folder is kept as `NITraces`, or, if it had already
   been renamed back to staging, renamed to `NITraces` again (`conflict`,
   "ownership could not be established"), and it is excluded from every
   later cleanup step of that helper. A file that appears between the ownership check and the
   deletions is never deleted: the folder cannot be removed, so it is renamed
   back to `NITraces` (`conflict`); if even that rename fails, it stays under
   its staging name (`conflict`) and later attempts never open or delete it
   (they report it as a leftover). A file in the published folder at the
   last listing before the receipt rename — added while it is verified, or
   after `verified` — is someone else's: the result is `conflict`, no receipt
   is written and the folder is left in place (it no longer holds only what
   the collector staged, so it is not the collector's to withdraw). A file
   created after that last listing is not prevented (see above). If it
   persists, a retry or recovery reports `conflict`, never
   `already-collected`; a retry does not prove that a transient entry,
   created and removed again, never existed. A
   member already open in another program is treated the same way, as
   `conflict` rather than `busy`: `busy` means that something the retry can
   simply wait for is still in progress (an *inbox source* still being
   written, or another attempt on the same run folder), whereas here a program has
   reached into the published copy, which is no longer owned staging that
   the collector may discard (the withdrawal rename would fail under the open
   file, and discarding would delete a file another program holds). The
   folder stays for the operator; a later retry recovers it by verification
   only if it still matches the inbox exactly. Only after `published` does
   Node return `collected`. The receipt's `publishedUtc` is read when Node
   requests publication, after the final recheck (and `beforePublish`),
   immediately before the rename — never when the copy was staged.

The ready/commit pause is also the deterministic test point for injecting a
late split part, and the `verified`/`seal` pause the one for a writer racing
the receipt commit. Any helper refusal arrives as `error` with a fixed code and a
fixed path-free sentence; Node shows that text only when it is short printable
ASCII without slashes. Malformed, out-of-order or missing output, an unknown
code, an early exit or the deadline (10 minutes by default) is `io-error`, and
the helper is killed. `collectTraces` waits for the helper process to exit
(stdin closed, then killed after 5 s if it lingers), and no timer of the
collection outlives the result (a caller's process can end as soon as it has
the result). Every result except `io-error` with `cleanup: 'unconfirmed'` is
returned only once no helper process of the attempt is running (it exited, or
none was started), so none of its held handles outlive that result. If even
the killed helper does not exit within the grace
period, the result is `io-error` with `cleanup: 'unconfirmed'` — never
`collected`, and never the refusal it would otherwise have returned: a refusal
such as `busy` or `changed` tells the caller a retry is safe, which is only
true once the helper (and any staging or sources it holds) is gone. The same
holds when an unexpected exception (for example thrown by the `onReady` or
`beforePublish` callback) ends the collection: if the helper exited, that
exception is rethrown unchanged; if it did not, the result is `io-error` with
`cleanup: 'unconfirmed'` and the exception as `cause`. The `onReady` and
`beforePublish` callbacks are bounded by the session: each wait races the
deadline, the helper's exit and broken output, so a callback that never
settles cannot hold the result. The collection then ends as `io-error` through
the same exit confirmation (`cleanup: 'unconfirmed'` if the helper does not
exit). `onReady` receives its own copy of the staged manifest; Node serializes,
compares and returns only its private, frozen copy, so a callback that changes
its argument, at once or later through a retained reference, changes nothing
that is published, sealed or returned. Once the helper is known to have
exited, Node sends it nothing more and waits for no reply from it: every
send checks for a known exit, not only `abort`, so a nonterminal reply the
helper wrote before it exited and Node reads afterwards (for example a
buffered `opened`) is never answered (no `plan` is written; the result is
`io-error`), and no acknowledgement of `abort` is awaited. Node only drains
the output the helper already wrote, for at most the 5 s grace period. A terminal message
written before the exit still counts, and a pipe that stays open after the
exit cannot hold the result until the deadline. Success also requires that the helper's
output ends cleanly: after the helper exits, its stdout must close with nothing
after the terminal message (`published`, `confirmed` or `done`) — no further
message, malformed line or unterminated text — or the result is `io-error`. A helper process that
could not be created at all (Node's failed spawn: no PID, an `error` from
`spawn`, never `exit`) is `io-error` with `cleanup: 'not-started'`, returned
without a grace period or kill and without advice to wait for an exit that
cannot occur; only a process that was created and then could not be confirmed
gone blocks a retry on cleanup grounds. Deviation from the brief: the commit step is split into
`commit` → `recheck` → `publish` → `verified` → `seal` so that the TypeScript
planner, not the helper, decides whether the re-enumerated set changed, and
Node seals only the bytes the helper holds.

---

Generated from [docs/architecture/adr/ADR-0103-trace-collection-transaction.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0103-trace-collection-transaction.md) on `develop`. Edit the source in the repository, not this page.

