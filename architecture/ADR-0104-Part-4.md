# ADR-0104: Post-Stop trace collection lifecycle in the Windows manual runner (part 4 of 4)

## Verification

[[T-141]] adds `test/trace-lifecycle.mjs` (in `npm test`). It drives
`TraceAttachments` host-free, with a scripted collector and synthetic run and
inbox folders, and covers:

- arming refused while each earlier trace kind remains, with the inbox
  untouched and `desktop.ini` ignored;
- Start's folder check, with an injected `lstat` probe: a junction on the
  inbox, its parent or a run-folder ancestor, a file on the path and a folder
  that cannot be checked are refused, a plain pair passes after every folder
  is checked and no path is resolved, so an 8.3 short name or a second drive
  letter passes; on Windows, a real `mklink /J` junction is refused and a real
  8.3 name passes;
- Start's helper check, through the real protocol client and a scripted
  helper: exFAT and FAT are refused and NTFS and ReFS pass (only `open`, then
  `abort`), a SUBST or other non-local drive is refused with the helper's
  reason, and a helper that cannot start, times out, answers wrongly or
  outlives its kill refuses Start; the helper is not asked when the `lstat`
  walk refuses. On Windows the real helper accepts a plain pair, leaving both
  folders unchanged, and refuses a junction. Through the extension, a
  junctioned capture root, exFAT, FAT, a helper that cannot start and a
  timeout each refuse Start before anything is armed or the NI writers are
  asked for, with the run folder removed, and a Start without the inbox runs
  no check;
- a second run unable to claim an unresolved inbox, from this window or
  another;
- `pending` surviving a reload, and an armed run whose window has gone
  becoming pending; on a fresh capture root (no `captures` folder yet) the
  run folder exists, empty, once the run is armed, and a host gone at the
  Start prompt leaves a pending run whose record is in that folder; a run
  folder moved away (its root readable, no record) never releasing the run;
  a capture root that is missing, or a run folder or root that cannot be read
  or written (`EIO`, `EACCES`), keeping the reservation pending with its gates
  closed and no record written, and the record written by `resume` once the
  root is back;
- abandon with the run folder away storing the outcome and releasing the
  inbox (the run reads as `abandoned` with its reason in every window), a
  stored outcome written into the folder with its reason by `resume` once the
  folder is back and only then removed, a collection settling a run whose
  abandonment is stored (no collector call), and an outcome that cannot be
  stored releasing nothing and reaching the caller; the first terminal
  outcome winning (a second abandon keeps the first reason, in the folder or
  stored; abandon after `copied` is refused);
- an unreadable outcome never taken for no outcome: abandon while the run's
  `copied` or first `abandoned` record is invalid JSON, a directory, or fails
  to read with `EBUSY` or with an error without a code is refused, naming the
  file and the problem, with nothing written or released and the record
  intact once restored; a record that names another run (`pending` or
  `copied`) refuses abandon and collection (no collector call) and `resume`
  keeps the run pending; a stored abandonment that cannot be read, while this
  window still owns the pending reservation, means no collector call, closed
  gates and a kept reservation, and once it can be read `resume` settles the
  run, still with no collection; an `abandoned`, `copied` or invalid record
  that appears while the collector runs is never overwritten by `copied`
  (settled, with a copied run's one check, or kept pending); a collection that
  ends without a receipt (`busy`, `conflict`, `io-error`) while the run's
  record became `abandoned` or `copied` settles it with the record intact,
  while it became invalid or names another run keeps the record, the
  reservation and closed gates (keeping an unconfirmed helper, clearing an
  exited one), and with no change writes the retry record;
- stored outcomes read strictly (invalid JSON, a non-object, and each invalid
  field are unreadable; a run ID that is not a plain name is stored under its
  digest and written back from there), and the reconcile skipping a file not
  named for its run, another run's record and a folder still away, keeping a
  `copied` record while deleting the stored copy, writing at most 64 per call,
  and never failing `resume` when it cannot take the lock;
- the empty run folder of a Start that did not begin removed only while it is
  empty, with only a real failure logged;
- a collection's leftovers reported with `copied`, a non-`Error` collector
  failure kept pending, a reservation lost during a collection (the helper
  stopped, nothing written) or lost just before the collection takes the lock
  (`lost`, no collector call), and a missing record written again by `resume`
  with the run's remedy;
- **Traces saved** calling the collector exactly once;
- `busy` staying pending with a retry, and a `gap` remedy kept with its
  leftovers;
- a retry reaching `copied`, with exactly one check queued on the run copy;
- a second selection during a collection starting nothing;
- abandon requiring a valid reason and releasing the inbox;
- a lost reservation never collecting;
- owner identity: a crashed owner's PID reused by a process created a minute
  earlier or later is taken over (resume, collect, abandon, then the next run
  arms), with no self-query by resume and one by the first collect; a live
  owner keeps the run through a 10-minute wall-clock change either way; a
  live owner and an unverifiable owner keep the run (no takeover, release or
  abandon; the latter's refusal says it could not be verified); a window
  whose own creation time cannot be read keeps, collects and abandons its run
  while other windows leave it alone; this PID with another token is a dead
  earlier host; a dead PID is taken over without a query; the recorded start
  ignores a shifted wall clock and uptime; and the production check (on
  Windows, the real CIM query) reads this process as live and a minute-earlier
  or minute-later time as a reused PID;
- a recorded creation time of `"1"`, 30 February, an offset or no
  milliseconds making the reservation unreadable, with a live or dead owner
  PID: left byte for byte, never taken over by Resume, Abandon or Start, and
  never compared; a canonical time and `null` behave as before;
- under a model of the Windows rule that a file which lost one of two links
  refuses replacement, the first write after arm, a collection and the next
  arm succeeding with no claim name left; and a reservation that cannot be
  completed after its claim refusing Start and leaving nothing behind;
- an unconfirmed helper exit blocking retry and abandon until that helper has
  gone (its PID free, or reused by a process created at another time), with
  an unreadable helper creation time protected as unverified;
- the helper recorded on the reservation before the collector gives it work
  and cleared after a confirmed exit; a helper that cannot be recorded
  stopped, with the run left pending; and helper fields read only in the @4
  form;
- a host that ends during a collection: another window takes the run over
  with its helper and neither collects nor abandons while that helper is live;
- a `copied` or `abandoned` record whose reservation was not released (the
  delete fails): its own window's resume or retry, or another window once the
  owner has gone, releases it without calling the collector, keeps the record
  and its reason, and queues the one check of a copied run; a live owner's
  reservation is left alone;
- a terminal record and a recorded helper that is live or unknown: a
  collection that ends with an unconfirmed cleanup while the record became
  `copied` or `abandoned`, a retry, and a `resume` (its own window, and a new
  window that takes the run over) keep the reservation with the helper's
  identity, write no record and queue no check; once the helper has gone, the
  next retry or `resume` settles the run, with a copied run's one check;
- the pending, copied and abandoned gates, with an unreadable record failing
  closed;
- Stop interrupted between its writes: a pending reservation whose record is
  missing keeps the traces required, and the owner's resume, or a reloaded
  window's takeover, writes the record again; a record that cannot be written
  still leaves the reservation pending and the traces required until resume
  can write it; a run whose Stop wrote neither is not disarmed, and resume
  makes it pending; a Stop that cannot take the lock keeps its run: the next
  Start's resume makes it pending and never releases it, its gates stay
  closed meanwhile, and after a reload another window's resume makes it
  pending;
- the transition lock: two windows that saw the same ended holder, where the
  second to recover never removes the lock the first took and only one runs
  a transition at a time; an ended holder's lock and this PID's earlier
  host's lock are recovered, with nothing left behind; a live holder's lock,
  and an empty or partly written lock (which names no holder), are never
  removed, and the transition is refused, the latter with the remedy;
- a lock or claim written only under a temporary name and then linked, never
  written in place; a host that ends while publishing leaves no partial lock,
  so the next window takes it at once; chains of claims left by ended
  windows, three, two and 64 deep, recovered with nothing left behind; a
  65-deep chain refused at once with its own remedy, every level left in
  place; and a running or unverifiable claimant two deep waited for, with
  every level left in place and nothing written;
- a lock link refused with `EPERM` on every attempt while no lock exists
  reported as a storage error naming the state folder and the code, with
  nothing changed or left behind, while a lock held by a live window still
  gets the *another window* refusal;
- the guide's exact stop order;
- the Windows-only inbox path and the run folder layout rule.

`test/extension-activation.mjs` runs the wired flow on Windows hosts with a
synthetic profile and a fake collector:

- Start arms the inbox and asks for the NI writers;
- on a fresh capture root, the run folder exists (empty) when Start arms the
  inbox, and a Start cancelled at its prompt disarms and removes that empty
  folder, leaving `captures` empty;
- Stop kills the resource sampler and asks the recorder to quit while the
  reservation is still `armed`, and the run is `pending` when the capture's
  status bar item goes (seams on the fake sampler, recorder and status bar
  item);
- Stop shows the stop-order guide, not the save guide, and creates no
  `NITraces` itself;
- **Traces saved** collects once and checks the run copy;
- a busy writer keeps the run pending, and its trace check is refused;
- **Abandon traces** records the reason and frees the inbox;
- reopening the guide while its collection runs, or while it asks for the
  abandon reason, keeps that guide and offers nothing again; reopening it
  while it waits on its choices shows them again, with one status bar item,
  and the old prompt's late answer does nothing (also for a lost run); a
  dismissed lost run's status bar item offers **Abandon traces** again; a
  guide that ends leaves a newer guide's status bar item shown;
- a pending read that fails (another window holds the transition lock past
  the wait) shown with **Retry**, never as a lost run, from *Show pending
  traces* and from the status bar item; a later click, or **Retry**, whose
  read succeeds showing the full choices; and a run whose record is already
  `copied` when its choices would be shown again offered nothing, with that
  outcome shown and its guide ended.

The harness runs under a synthetic `USERPROFILE`, so a host's own inbox
cannot change other tests. Native acceptance on the VMware guest remains
pending (#225).

---

Generated from [docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md) on `develop`. Edit the source in the repository, not this page.

