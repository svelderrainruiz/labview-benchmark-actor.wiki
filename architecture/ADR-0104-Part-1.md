# ADR-0104: Post-Stop trace collection lifecycle in the Windows manual runner (part 1 of 4)

- Status: Proposed
- Date: 2026-12-09
- Owner: WIN
- Traces to: [[LBA-REQ-141]]


## Context

[[ADR-0103]] exports the Windows
collection transaction (`collectTraces` in `src/traceCollect.ts`), and nothing
calls it. [[ADR-0102]] lists
what the integration still needs: reserve the inbox before the writers,
persist `pending` before the stopped run is advertised, require **Traces saved**,
allow retry or an explicit abandon, gate review and reports, and hand the copy
to one normal check. #224 is that lifecycle and UI slice of #215.

Native runs on #215 showed the last NI I/O Trace part written 3.0 s after LBA
Stop, and the DETT export 57–76 s after Stop. The operator's stop order
(#215 comment 7525532365) is: LBA Stop, then stop NI I/O Trace logging, then
stop DETT and finish its File » Export. Only then are the traces saved.


## Decision

`src/traceLifecycle.ts` holds the host-free lifecycle (`TraceAttachments`),
and `src/extension.ts` wires it into the Windows capture commands.


### Mode

- On Windows, a capture uses the trace inbox when `%USERPROFILE%\NITraces`
  exists at Start. `USERPROFILE` must be a drive path. Without the inbox, the
  capture keeps the [[ADR-0100]] manual save: Stop creates the run's `NITraces`
  and shows *Save your traces*. There is no setting.
- Linux never resolves or inspects a Windows profile (`traceInboxPath`
  returns nothing off Windows). Legacy runs and runs without traces stay on
  [[ADR-0100]].
- The capture folder must be on a local drive, outside the inbox, and must not
  contain it, because the collector refuses any other layout. Otherwise Start
  is refused with a remedy: set `captureStorageRoot`, or rename `NITraces` to
  capture without collecting traces.
- Both paths must also be folders the collector can open, because it refuses
  (`unsafe-path`) a drive that is not a local fixed or removable drive, a SUBST
  drive, a volume that is not NTFS or ReFS (exFAT or FAT, the format of many
  new USB drives), and a reparse point on any component, and would fail every
  retry of a run that Start let record. Before it arms, Start
  (`traceStartProblem`) first `lstat`s every folder of both paths, for an
  early message that names the path: a junction or symbolic link, a file, or
  a folder it cannot check refuses Start. It resolves no path, not even a
  drive root, so an 8.3 short name (`C:\Users\OPERAT~1`) or a second drive
  letter is never refused there. Then the collection helper itself decides
  (`checkTracePaths`): it runs the helper's own first operation, `open`, on
  both paths (folder chains opened by handle and both folders listed; nothing
  is created or changed), then `abort`, so Start and every collection apply
  one rule set. The check is asynchronous, bounded (30 s; about 0.7 s on a
  laptop) and fails closed: a refusal, a helper that cannot start, a timeout
  or a helper whose exit is not confirmed refuses Start with the cause and the
  remedy. It runs only when the inbox exists. The refusal takes the existing
  path: Start disarms and removes its empty run folder. Not covered: a path
  changed after Start, which fails collection as `unsafe-path`; the run then
  stays pending (retry or abandon).


### Arm at Start

- Start creates the run folder, `<capture root>/captures/run-<id>` (with
  `captures` on first use), before it arms the inbox, and arming makes sure
  that folder exists. Every armed reservation therefore names a folder its
  capture made, so a folder that is not there later never proves that the run
  did not start. A Start that does not hand the capture over (arming refused,
  an earlier trace set, **Recheck**, the operator cancels its prompt, or an
  error) disarms, then removes the run folder only while it is empty: a
  non-recursive remove, best effort, whose failure is logged and never fails
  the start. An empty leftover therefore never becomes the latest run. A host
  that ends at the Start prompt leaves an armed run whose folder is present:
  the next `resume` makes it pending and writes its record there, because the
  operator may already have started NI I/O Trace and DETT.
- The reservation is `lba-trace-inbox-reservation@4` in
  `<globalStorage>/trace-inbox/reservation.json`. Every window of this VS Code
  installation and profile shares it. It holds:
  - the run ID, the run folder and the inbox;
  - the owning extension host's identity: its PID (`ownerPid`), its Windows
    process creation time (`ownerStartedUtc`: an instant exactly as
    `Date#toISOString()` writes it, or `null` when it could not be read) and a
    random token of that host (`ownerToken`);
  - `armed` or `pending`;
  - the attempt count, and the last remedy;
  - while a collection helper may run, its identity: its PID (`helperPid`)
    and its Windows creation time (`helperStartedUtc`, in the same form, or
    `null`). Both fields are present or both are absent.
- A reservation that cannot be parsed is never taken over or released: Start
  in inbox mode stays refused with *The trace inbox reservation could not be
  read*, and only removing the file clears it. This includes:
  - an `@1`, `@2` or `@3` reservation from a pre-release test build;
  - an `ownerStartedUtc` or `helperStartedUtc` that is neither `null` nor the
    writer's exact form. The reader requires an exact round trip, so `"1"`, an
    offset, a time without milliseconds or 30 February is refused rather than
    normalised and never reaches the creation-time comparison. `armedUtc` and
    `updatedUtc` decide nothing, so only their type is checked;
  - a `helperPid` that is not a positive integer, or only one of the two
    helper fields.
- The reservation file is created exclusively: a hard link to a complete
  temporary file, so an existing file means the inbox is held. The reservation
  is then replaced by a single-link copy, and only after that is the claim name
  removed. On Windows, a file that loses one of its two links can refuse every
  later replace (EPERM, for minutes, with no process holding it), so the claim
  link is never removed from the reservation's own file. If the copy cannot be
  written, the claim is released and Start is refused (*The trace inbox could
  not be reserved*).
- Transitions run under `reservation.lock`. Each one re-reads the reservation
  and writes it with a temporary file and a rename. The lock names its holder
  (PID and host token) and carries a random nonce, so two holds never have
  the same content. Its holder removes it only while it still holds that
  exact content.
- A lock, like a recovery claim, is published complete. Its full content is
  written to a unique temporary name (`<name>.<nonce>.tmp`), which is then
  hard-linked to the lock's name. A link never replaces an existing name, so
  the lock stays exclusive, and no reader ever sees an empty or partly
  written lock. The temporary name stays until the hold ends and is removed
  after the lock's name, so the file never loses one of two links while its
  name is in use (the Windows rule above). A host that ends while it
  publishes leaves at most that temporary name, which nothing reads, and the
  next window takes the lock at once.
- A lock whose holder has ended (its PID has no process, or this PID with
  another token, which is an earlier host) is recovered without ever removing
  a lock that someone else has taken since:
  1. The recovering window claims that exact lock content: it publishes
     `reservation.lock.<hash>.claim` the same way, where the hash is that of
     the lock's name and the content it read. The name has a fixed length.
  2. Only the claim's winner re-reads the lock and removes it (then its
     temporary name), and only when it still holds the content read. Nobody
     else can remove that content, because its holder has ended, so it
     cannot change between that read and the removal.
  3. A window that took the lock meanwhile wrote another nonce, so its lock
     is never removed. The claim is then released.
- A claim whose claimant has ended is recovered the same way, up to 64 levels
  deep: the window follows the chain of claims, recovers the deepest ended
  claim first, then each level above it, then the lock, in one pass. A chain
  deeper than 64 levels (only repeated crashes during recovery leave one) is
  never removed: the transition is refused at once with its own remedy, which
  names the state folder: close the other VS Code windows, delete the
  `reservation.lock` files in that folder (keep `reservation.json`), then try
  again. A live holder or claimant is waited for (about 1 s). After that, the
  transition is refused with *Another VS Code window is updating the trace
  inbox reservation. Try again.*
- A link that the file system refuses with `EPERM`, `EACCES` or `EBUSY` is
  waited out like a taken name, because Windows gives those while a name is
  still being deleted. When the wait ends with no lock at the name and no
  refusal that found it taken, the refusal names the storage problem instead
  of another window: the state folder and the error code, and that the account
  must be able to write there on a drive with hard links (NTFS). There is no
  fallback to a lock written in place.
- A lock or claim whose content names no holder (empty or unreadable) is
  never removed: its holder cannot be verified and may be live. Only an
  interrupted pre-release test build, which wrote its lock in place, can
  leave one. After the wait, the refusal says so and gives the remedy: close
  the other VS Code windows, delete the `reservation.lock` files in that
  folder (keep `reservation.json`), then try again. The `.recover` claims of
  those builds are not read.
- Arming happens inside the capture command, before the recorder starts:
  1. An unresolved earlier run refuses the Start and shows that run's guide.
     This window's pending run, or one whose window has gone, counts.
  2. A reservation held by another live window, or by one whose process could
     not be verified, refuses the Start; the message says which.
  3. The reservation is claimed, and then the inbox must hold no trace
     candidate (`assertTraceInboxEmpty`: any `.txt`, `.xml`, `.det`,
     `.nitrace` or `.csv`). If it holds one, the claim is released and a modal
     says *Archive the previous traces, then recheck*, with **Recheck**. LBA
     never deletes, truncates or moves traces.
  4. A modal then asks the operator to start NI I/O Trace logging and DETT,
     and to select **Start capture**. Cancelling releases the inbox.
- A Start that does not hand over a capture releases what it armed. The
  capture carries `traceInbox`, so Stop knows its mode.


### Stop to pending

- `finalizeCapture` first takes the stop boundary and ends the measurement:
  the frame source watch and its capturing beacons (ending them writes
  nothing), the resource sampler, the GPU sampler and the recorder are asked
  to stop, with nothing awaited in between. Only then does it record
  `pending`, for both a stopped and a failed capture, so a wait for the
  transition lock never lengthens the measurement. The record is written
  before the session state, the beacon, the status bar, the correlator or any
  message advertises the stopped run. A host that ends between the two steps
  leaves the run `armed`, and `resume` makes it pending (below). There are two
  copies:
  - the run-local `trace-attachment.json` (`lba-trace-attachment@1`), outside
    `NITraces`. It holds `runId`, `state`, `attempts`, `files`, `remedy`,
    `reason` and `updatedUtc`, and no paths;
  - the reservation.
- The run-local record is written first and the reservation second, so no
  moment has a `pending` reservation without its record. The gates never
  treat a run's traces as optional while the reservation names that run:
  - while the reservation names the run and its record is missing, the gates
    treat the run as `pending`;
  - if the host ends between the two writes, the reservation is still
    `armed` with a `pending` record. That is gated, and the run is taken over
    and made pending when its window has gone;
  - if the record cannot be written, the reservation is still made `pending`.
    `resume` writes a missing record of a pending run again, for this
    window's run and for one it takes over, as soon as it can be written;
  - a run that reached Stop is never released by this window as an armed
    run that did not start, even when Stop could not take the lock or neither
    write succeeded. `resume` then makes it pending.
- Stop marks the run as stopped in this window before any step that can
  fail, including taking the lock. From then on this window never disarms
  it, and `resume` completes its pending transition. So when Stop cannot take
  the lock (another window holds it past the wait, or a file error), the
  armed reservation stays and keeps the run's gates closed, and the next
  Start's `resume` makes the run pending instead of releasing it. The mark
  is kept in memory only: after a reload the armed reservation remains, its
  owner (the earlier host) has gone, and `resume` in any window makes that
  armed run pending (see *Ownership, reload and windows* for when its folder
  cannot be seen).
- A failure to record is reported (*its traces stay required*) and never
  holds up Stop.
- The [[ADR-0100]] guide (an empty `NITraces` and its watcher) is not started for
  an inbox run. Its `NITraces` appears only through publication.

---

Generated from [docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md) on `develop`. Edit the source in the repository, not this page.

