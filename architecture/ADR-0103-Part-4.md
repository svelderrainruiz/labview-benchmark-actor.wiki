# ADR-0103: Windows post-Stop trace collection transaction (part 4 of 4)

## Consequences and risks

- The Node module still cannot prove the operator finished saving; `busy` only
  catches writers holding the file. The next slice must keep the explicit
  acknowledgement, and the durable reservation/pending/abandon state of
  [[ADR-0102]]'s integration boundary.
- Held sources deny writers for the few seconds of a transaction. A writer
  that tries to reopen an export at that moment fails; the operator
  acknowledgement is meant to make that a non-event.
- **Native-acceptance risk:** `Add-Type` compiles through the .NET Framework
  compiler into `%TEMP%` and its P/Invoke source is scanned by AMSI and
  antivirus. On the VMware guest (Windows 10 19045, LabVIEW 2020 32-bit, NI I/O
  Trace 20.0) Defender or a third-party product could block or slow it; this
  must be checked there before the runner is enabled. A blocked compile is an
  `io-error`, never a partial success.
- The helper starts in about a second (PowerShell plus compile) per transaction.
- Run admission is scoped to one Windows session, the same session ID
  (`Local\`: the console or one RDP session), not to an authentication logon.
  A second attempt on the same run folder from another session (another
  signed-in user's session, a service in session 0, another remote session) is
  not serialized with it; the leftover bound and the one-attempt-per-run
  guarantee do not cover it. Other credentials or logons in the same session
  reach the same mutex, subject to its security descriptor: serialized
  (`busy`) if they may open it, `io-error` if they are denied. The next slice
  runs collection from the operator's own session.
- Published members are held read-shared only from their verification until
  the receipt is committed: within that window the committed receipt's
  digests are the bytes of those names in `NITraces` (a writer, rename or
  delete of a member is refused with a sharing violation; a member already
  open elsewhere is `conflict`). Folder membership is checked, not locked: it
  is compared at the last listing immediately before the receipt rename, and
  a file created after that listing is not prevented (the handles do not stop
  a new name, and listing and rename are not atomic). Such a file, if it
  persists, cannot make a later collection succeed: `already-collected` and
  recovery require the exact membership, so a retry reports `conflict`. A
  retry does not prove that a transient entry, created and removed again,
  never existed. After the receipt is
  committed and the helper exits, `NITraces` is ordinary run data; later
  changes are not prevented, and a later collection detects them by
  verification (`conflict`).
- Withdrawal and staging cleanup delete only what this attempt's helper
  created, each object re-checked by name and recorded identity on its
  deletion handle; a folder holding anything else, or whose ownership check
  failed, is left for the operator. So an interrupted collection can leave
  `NITraces` without a receipt (`conflict` on retry) or a staging folder or
  temporary receipt rather than delete someone else's file. Later attempts
  never delete those leftovers: they report them as `leftovers` and refuse
  to add a fifth.
- Not covered: a same-account adversary racing within the staging folder
  between verification and rename (the published copy is re-verified, which
  detects but cannot prevent it), hard-linked sources, and non-NTFS/ReFS or
  network volumes (refused). Leftovers from killed attempts are not
  inspected at all, so their contents are not covered.


## Verification

[[T-141]] adds `test/trace-collect.mjs` (in `npm test`). Host-free cases script a
fake helper: protocol order and the exact `open`/`plan`/`publish`/`seal` messages,
receipt contents, success only after `published`, the result only after the
helper exited (a lingering helper is killed; one that still does not exit is
`io-error` with `cleanup: 'unconfirmed'`, also when the helper had refused with
`busy` and when an `onReady` exception ended the collection, which is kept as
`cause` and rethrown unchanged when the helper exited), a real spawn of an
absent executable (`io-error`, `cleanup: 'not-started'`, no grace wait and no
advice to wait for an exit), no success on exit or a
publish refusal, on an exit at `seal`, or when the `verified` digests differ
from the staged manifest (`abort`), a `verified` reply that is empty for a
member, reordered, short or extended (`io-error`, never `missing`), a callback
that edits the manifest it was given, at once or through a retained reference
while the helper publishes (nothing sealed or returned changes; held bytes
that differ from the private staged copy are `io-error`), `onReady` and
`beforePublish` callbacks that never settle (bounded by the deadline or the
helper's exit, `cleanup: 'unconfirmed'` when the helper does not exit), output
after the terminal message — a malformed line, a second message or
unterminated text after `published`, `confirmed` or `done` (`io-error`, never
success), planner refusals abort before a plan, reparse/folder members,
late parts and stray leftovers at the recheck, every helper refusal code, an
empty export, malformed/out-of-order/unknown/silent output and the deadline,
invalid receipts and generations, receipts whose timestamps are not real
canonical UTC instants (`conflict`, never `already-collected`),
`publishedUtc` read after the ready pause and the recheck (an injected clock
advanced at the pause),
compare-mode no-op (acknowledged only after `confirmed`)/recovery/conflicts
plus a late part or destination change
after hashing, earlier attempts' leftovers reported by name and never sent for
deletion (a generation that collides with one, and a fifth that would be
created at the limit, are `conflict` before a plan; a matching receipt still
answers `already-collected`), a helper that exits while `onReady` is pending,
or while Node waits for its `abort` reply, with stdout left open after the
exit (settles within the grace period instead of the deadline; no reply
awaited, and no `abort` sent once it has exited), its last `published` still
drained into `collected`, no timer left running after the result when the
helper exits during either shutdown wait (on stdin close or only when killed),
a withdrawal `conflict` taking precedence over an
inconsistent `verified` reply, a nonterminal `opened` delivered after the
helper's `exit` event and before its stdout ends (nothing, in particular no
`plan`, is written after the exit; `io-error`), `leftovers` present exactly
after a valid `opened` (`[]` when there are none; omitted on a refusal before
it), a `busy` before `opened` reported as the run folder's admission, Linux
and unsafe paths without spawning. Windows-only cases run the real helper on
synthetic temp trees: the native any-name layout, unsplit XML, a 3+1-part
case-mixed family with NI-like sizes (200 × 1024 B, overshoots of 7 and 611 B)
and a short last part, no files, DETT only, missing inbox,
gap, competing sets, leftover `.det`/`.nitrace`/`.csv`, identical (no-op) and
different (conflict, untouched) destinations, a source held open for writing
(`busy`), a source whose last-write time changes after its copy (`busy` at
commit, nothing published, retry collects), an opened source touched while a
later split part's open is held inside the file system by a test oplock
(`busy` on a first collection and on a matching receipt instead of
`collected`/`already-collected`; retries collect, then confirm), a late part
written at the
ready/commit pause and one written after the recheck, just before `publish`
(both `changed`, nothing published, retry collects), late names the planner
refuses — `Capture.000001.xml.` (trailing dot) and `desktop.ini ` (trailing
space) — written after the recheck (`changed`, nothing published), a split part added just
before the matching-receipt `confirm` (`changed`, receipt and destination
untouched), a file added to the published folder while it is verified
(`conflict`, no receipt, the file left in place, retry `conflict`), a
published member rewritten (same name and length) and renamed at the
`seal` pause, between verification and the receipt commit (both refused with
a sharing violation, `collected`, every receipt digest equal to the SHA-256 of
the committed file), a published member already open for writing through a
hard link from outside the run (`conflict`, no receipt, left in place), an
`abort` or a closed protocol at the `seal` pause (withdrawn: no `NITraces`,
staging or receipt left; retry collects), the same with a file added to the
published folder after `verified` (`conflict`, the folder and that file left
in place, no receipt, retry `conflict`), a foreign file and a replaced staged
member in staging when a late part makes the collection `changed` (only the
collector's own staged file is deleted; the leftover is kept and reported,
also by the retry, which collects), an earlier attempt's staging folder
holding a member-named file and its temporary receipt, a staging-named file,
a temporary-receipt-named folder holding a member name and a staging folder
holding a member-named folder (all kept byte for byte and reported as
`leftovers`; the retry collects and a further retry is `already-collected`),
an ownership inspection that fails while withdrawing at the `seal` pause,
before and after the folder was renamed back (`conflict`, the folder kept or
restored as `NITraces` with nothing deleted; the retry recovers it), a
published member open in another program on a
retry with a matching receipt and on receipt recovery (`conflict`, nothing
written, as on first publication), a file added to `NITraces` after the
receipt commit (retry `conflict`, receipt untouched), an
existing receipt that is not valid UTF-8 (`conflict`, untouched), an
unrelated `desktop.ini`/`Thumbs.db` added mid-transaction (ignored: `collected`
or a recovered receipt) while a competing `.csv` export is still `changed`,
a run folder reached
through an 8.3 short alias inside the inbox (`unsafe-path`, skipped when short
names are disabled), junctions as the inbox, an ancestor, a candidate
and the destination, a killed helper then retry (its staging kept and
reported), and a published folder without receipt then retry (its temporary
receipt kept and reported), two overlapping attempts on one run folder holding
three leftovers (the second, started while the first holds admission and
before the first has created anything, is `busy` with the run folder
unchanged and no `leftovers`; the first collects; never more than 4 of the
collector's entries in the run), the same run folder through another case and
its 8.3 short name while an attempt holds it (`busy`; the 8.3 spelling when
short names exist) and a different run folder at the same time (`collected`),
an attempt killed holding admission while another process keeps the mutex
open (abandoned: the retry is admitted and collects), and `leftovers` omitted
when the receipt is refused before `opened` but `[]` after a clean
collection — with exact names, SHA-256 and an unchanged inbox.
No real profile inbox or run is touched. Native VMware acceptance remains open.

---

Generated from [docs/architecture/adr/ADR-0103-trace-collection-transaction.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0103-trace-collection-transaction.md) on `develop`. Edit the source in the repository, not this page.

