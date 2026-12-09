# ADR-0104: Post-Stop trace collection lifecycle in the Windows manual runner (part 2 of 4)

### The guide

- The post-Stop guide states the stop order exactly
  (`TRACE_COLLECTION_GUIDE`): *LBA Stop (already done), then stop NI I/O
  Trace logging, then stop DETT and finish its File » Export, then select
  Traces saved*. It also says that LBA copies the traces and that the operator
  does not move or copy them.
- Its actions:
  - **Traces saved** and **Abandon traces**;
  - after a refusal, the remedy with **Retry collection** and **Abandon
    traces**.
- A *Traces pending* status bar item reopens a dismissed guide. It uses the
  internal, uncontributed command `labviewBenchmarkActor.showPendingTraces`.
  A dismissed guide (or one an error closed) offers nothing more, so a late
  answer is ignored, but it keeps its run until the run is resolved or a
  newer guide replaces it. A click then reopens the run as verified now: a
  lost run with **Abandon traces** only, a run this window holds with its
  normal choices.
- Reopening a run's guide (from its status bar item) depends on what the
  guide is doing:
  - while its collection runs, or while it asks for the abandon reason, the
    guide is kept: no second guide offers **Traces saved** for a run that is
    being copied, and none interrupts the reason;
  - while it only waits on its choices, they are shown again, because a
    notification that VS Code has hidden never answers. The waiting guide is
    retired, so its late answer is ignored. The new guide shows only what
    was verified for this request: a run that `resume` returns to this
    window gets its full choices and its reservation's remedy, and no lost
    label or remedy is inherited from the retired guide. A lost run's guide
    is shown again the same way, after its loss is verified again;
  - before the choices are shown again, the run's record is read: a run
    already `copied` or `abandoned` is offered nothing. That outcome is
    shown and the guide and its status bar item end.
- A run is labelled lost (it may only be abandoned) only when that is
  verified: the reservation file does not exist, or it names another run.
  While it names the run, the window that holds it is named instead (another
  window, or this one that is still capturing it). When the reservation
  cannot be read, because the transition lock stays held past the wait, the
  file is unreadable, or any other error, the guide is not shown as lost: a
  warning says *The pending traces of run … could not be read* with the
  error, and **Retry** reads it again. This applies after Stop, at
  activation, from the status bar item and from *Show pending traces*.
- Each guide has its own status bar item, so a guide that ends removes only
  its own item, never the item of a newer guide.
- Activation on Windows resumes this window's pending run and shows its guide.


### Collection

- **Traces saved** or **Retry collection** calls `collectTraces` exactly once,
  with the inbox and run folder from the reservation. The operator never
  browses for files. A second selection while a collection runs starts
  nothing.
- `collected` or `already-collected`:
  - the run-local record becomes `copied`, with the counts of DETT exports and
    XML files;
  - the reservation is released;
  - exactly one normal trace check of the run copy is queued, never of the
    inbox. `copied` is not a trace pass.
- Any refusal leaves the run `pending`, with the collector's specific remedy
  as the message and any `leftovers` named. A busy or late writer is one such
  refusal. Nothing is partly published ([[ADR-0103]]). The retry record is written
  only after the run's decision is read again under the lock (see *Unreadable
  is not absent* below).
- The collection helper is recorded on the reservation as soon as it is
  created, before the collector sends it any work: its PID, and its creation
  time from the same Windows query as the owner's. A window that takes the run
  over after this host ends therefore still knows it. A helper that cannot be
  recorded is stopped at once, and the run stays pending with *LBA could not
  record the trace collection helper…*. The record is cleared when the
  collector returns, because every result except an `io-error` with
  `cleanup: 'unconfirmed'` comes after the helper exited; that one keeps it.
- While a recorded helper may still run, a retry is refused, in any window:
  - a helper whose PID no process has, or whose PID names a process created at
    another time (more than 1 s apart), has gone;
  - a helper created at the recorded time is live: *has not exited yet*;
  - a helper whose creation time could not be read, then or now, while its PID
    exists, is unknown and treated as live: *could not be verified to have
    exited*.
- A run whose record is already `copied` or `abandoned` is never collected
  again (see *Terminal records* below).
- A window that does not own the run's pending reservation never collects.
  This is the `lost` outcome: it may only abandon. Losing a reservation never
  authorizes a collection into the run, so a later run's traces cannot be
  imported into it.


### Abandon

- **Abandon traces** requires a reason: one line, at most 200 characters.
- The run-local record becomes `abandoned`, with that reason. The reservation
  is released when this window or a window that has gone owns it. While a
  live or unverified window holds the run's reservation, abandon is refused
  and writes nothing.
- The first terminal outcome wins. Under the lock, abandon is refused when the
  run's record, or its stored outcome (below), is already `copied` or
  `abandoned`; the refusal names that outcome, and an earlier abandon reason
  is kept.
- Abandon is also refused when the run's record or stored outcome exists but
  cannot be read (see *Unreadable is not absent* below): it writes nothing,
  releases nothing and keeps the reservation, and the refusal names the file
  and its error code (or *invalid contents*) and asks to try again once that
  file can be read.
- When the run folder cannot take the record (it was moved, another disk is
  mounted at its drive letter, or its drive is unplugged), the abandonment is
  stored instead, under the lock and written complete (temporary name, then
  rename), as `lba-trace-outcome@1` in
  `<globalStorage>/trace-inbox/outcomes/run-<id>.json`: the run ID, run folder,
  reason, attempts and time. The reservation is released only after the
  record or the stored outcome is written; when both fail, nothing is released
  and the error reaches the operator. The run then reads as `abandoned` with
  its reason, never as trace-optional. Every `resume` (activation, Start and
  *Show pending traces*) first writes up to 64 stored outcomes into their run
  folders that are back, when the folder's record is missing or `pending` for
  that run, and only then deletes the stored copy. A folder that already holds
  that run's `copied` or `abandoned` record keeps it, and the stored copy is
  deleted; another run's record, or one that cannot be read, is never
  overwritten. Nothing here is fatal: an outcome not written yet stays and is
  tried again. A run folder that comes back on another machine is not
  covered: the stored outcome stays in this machine's LBA state, and there the
  folder keeps the record it had (`pending`, or none).
- Abandon is refused while a collection runs, after `copied`, and while the
  run's recorded helper is live or unknown, with the retry's wording: the
  inbox is not released under a helper that may still read it.


### Terminal records

- Collection and abandon write the run-local `copied` or `abandoned` record
  first and release the reservation second. If the host ends between them, or
  the reservation cannot be deleted, a `pending` reservation remains for a run
  that is already terminal.
- Under the lock, `resume` and a collection first read the run's record. When
  it names the same run and is `copied` or `abandoned`, or the run's
  abandonment is stored, the reservation is
  released and the record is kept as it is: the run is not offered or
  collected again, so a retry never turns `copied` into `pending` or
  `abandoned` into `copied`, and the abandon reason is kept. A `copied` run
  then gets its one check of the run copy, which the interrupted collection
  had not queued yet (it follows the release). Retry collection reports
  *already copied* or *already abandoned* and closes the guide.
- The release waits for the run's recorded collection helper, at every
  settle (`resume`, the start of a collection, and a collection that ends
  without a receipt). While that helper is live or unknown, the reservation
  is kept with its helper identity, no record is written (the terminal record
  stays as it is), and the run stays pending: a retry gets the helper
  refusal, and `resume` keeps (or takes over) the pending run. A collection
  whose cleanup is unconfirmed keeps its helper in the same way. The helper
  query runs before the lock, and its verdict is reused under it. Once the
  helper has gone, the next retry or `resume` settles the run as above. A
  receipt comes only after the helper has exited ([[ADR-0103]]), so it settles at
  once. Otherwise a new run could Start into the inbox while the old helper
  still moves files, and traces from two runs would be mixed.
- This applies to this window's reservation and to one whose window has gone.
  A live or unverified owner's reservation is left to that window.


### Unreadable is not absent

At every mutation (abandon, collection, settle in `resume` or a collection,
and the reconcile of stored outcomes), "there is no outcome" must be proven,
never inferred from a failed read. Under the lock, one helper classifies a
run's decision:

- **none**: the run folder's record is verifiably absent (`ENOENT`) or is this
  run's `pending` record, and no abandonment is stored for the run (its file
  or the `outcomes` folder is absent: `ENOENT`, `ENOTDIR`);
- **terminal**: this run's `copied` or `abandoned` record, or its stored
  abandonment;
- **unreadable**: a record or stored outcome that exists but cannot be read
  (any other error code), is not valid, or names another run.

An unreadable decision changes nothing: abandon is refused (above), `resume`
neither settles nor releases the run, which stays pending, and the reconcile
leaves that folder and the stored copy alone. A collection checks the decision
before it calls the collector: unreadable means no collector call, the
reservation is kept and the remedy names the file. When the collector
returns, the collection checks again under the lock before it writes
anything, whether it returned a receipt or a refusal (busy, changed, conflict,
I/O error):

- a terminal outcome that appeared meanwhile is kept, and the run is settled
  (or, after an unconfirmed cleanup, kept pending with its helper until that
  helper has gone; see *Terminal records*);
- an unreadable one keeps the run pending, its record as it is and the
  reservation, with the remedy naming the file. After a receipt, the copied
  traces are in the run folder. After a refusal, only the reservation's
  attempts, remedy and helper are updated, and the helper is kept while its
  exit is unconfirmed;
- only `none` writes `copied` or the retry record.

Gate lookups (`attachment()`) still fail closed as before; their own
follow-ups are on #228.

Every other write of the record or the reservation either reads this decision
under the same lock (`resume`, `abandon`, settle) or cannot replace an outcome:

- arm creates the reservation exclusively;
- disarm releases only this window's armed run that never reached Stop;
- Stop writes the run's first record;
- the owner's start time and the collection helper are reservation fields
  only;
- the reconcile writes a stored abandonment, itself the decision, only where
  the folder's record is none.

---

Generated from [docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md) on `develop`. Edit the source in the repository, not this page.

