# ADR-0104: Post-Stop trace collection lifecycle in the Windows manual runner (part 3 of 4)

### Ownership, reload and windows

- The owner is the extension host process. Its identity is its PID and its
  Windows process creation time, both read from Windows. The wall clock and
  the process uptime are never used, so a clock change after the owner starts
  moves neither side. The host's random token tells it its own reservation,
  even when its creation time could not be read. Only this host's PID with its
  token is this window. The owner of another reservation is:

  | The recorded owner | Verdict |
  | --- | --- |
  | this PID, another token | gone: an earlier host (this process holds the PID now); no query |
  | a PID no process has | gone; no query |
  | a live PID, no recorded creation time | unknown: treated as live; no query |
  | a live PID created at the recorded time (within 1 s) | live |
  | a live PID created at another time, earlier or later | gone: Windows reused the PID |
  | a live PID whose creation time cannot be read, or not in 5 s | unknown: treated as live |

  Both times come from the same query, so the same process matches exactly;
  the 1 s only absorbs rounding. A mismatch in either direction is another
  process: after a backward clock change, a reused PID can carry an earlier
  time than the owner's.
- The creation time comes from one Windows PowerShell 5.1 (System32, no
  profile) reading `Win32_Process.CreationDate` through CIM, bounded at 5 s.
  The PID is an integer, so the command holds no untrusted text. A foreign
  owner is queried only when its PID is live and its creation time was
  recorded, at most once per operator action. Elsewhere the result is
  unknown.
- This host's own creation time is queried lazily, at most once per host, and
  only by Start (arming) and by a collection. Creating the store and `resume`
  never query it, so extension activation adds no query. A takeover before
  that query records `null`, and the run's first collection records the
  creation time. When it cannot be read (failure, timeout, or not Windows), it
  stays `null`: the owner window still collects or abandons its run through
  its token, and every other window treats the owner as unknown while its PID
  exists.
- When the owner has gone, `resume` takes the run over (a reload starts a new
  host, so this is the usual case):
  - a pending run stays pending, and keeps its recorded helper;
  - an armed run whose host died had no Stop, so it becomes pending. Its run
    folder existed when it was armed, so a folder that is not there now
    (moved, another disk at its drive letter, an unplugged or unreadable
    drive) never releases it: no release decision depends on the run folder.
    The reservation becomes pending and keeps the run's gates closed. No
    record is written into a folder that is not there; a later `resume`
    writes it once the folder is back. Such a run is collected or abandoned
    (see *Abandon* for an abandonment its folder cannot take);
  - a run whose record is already terminal is settled instead, once its
    recorded helper has gone (until then it is taken over as pending).
- A live or unknown owner's reservation is left alone: no takeover, no
  release, and no abandon. An unknown owner's refusal says that the window
  could not be verified, not that it is active. A second run cannot claim an
  unresolved inbox from this window or another.
- *Show pending traces* for a run held by such a window gives that reason.


### Gates

`traceAttachmentPolicy` decides what a run's record allows:

| Record | Trace check | Open in DIAdem | Manual-test report |
| --- | --- | --- | --- |
| none ([[ADR-0100]]) | yes | yes | not required |
| `pending` | no | no | blocked |
| `copied` | yes | yes | attached |
| `abandoned` | yes | only after the operator confirms incomplete evidence | incomplete, never a successful report |

- A record that cannot be read counts as `pending`, and so does a missing
  record of a run that the inbox reservation names.
- *Check Traces for Capture* and *Open Capture in DIAdem Reviewer Station*
  apply this policy. Open in DIAdem still rechecks the exact launch set
  ([[ADR-0100]]).
- LBA has no manual-report sealer yet, so the `report` field is the contract
  for the runner (#207/#208).


### Checker handoff after a crash

- The durable handoff is the `copied` record. Its one check is queued within
  the extension host, after the reservation is released.
- If the host ends before the release, the run is settled later, and that
  check is queued then (see *Terminal records*). If it ends after the release
  but before the check runs, the check is not queued again. The operator's
  *Check Traces for Capture*, or the recheck at Open in DIAdem, runs it
  instead.
- So each collection has at most one automatic check. It is not exactly-once
  across a crash.


## Consequences and risks

- The reservation is scoped to one VS Code installation and profile, through
  its global storage. Two different VS Code profiles or editions on one
  Windows account do not serialize their arming. The capture account runs one.
- Ownership is a PID and that process's Windows creation time, so a crashed
  owner's PID reused by an unrelated process no longer keeps the run, and a
  wall-clock change in either direction never ends a live owner (#227
  reviews). An owner whose creation time cannot be read, recorded or now,
  fails closed: Start stays refused, saying the owner could not be verified,
  until the query succeeds or that PID's process ends. A run taken over
  stays in that state until its first collection records the new owner's
  creation time. The collection helper has the same identity, so a reused
  helper PID does not block the run; a helper whose creation time could not be
  read blocks retry and abandon until its PID's process ends, even when that
  PID was reused. The transition lock names its holder by PID and host token,
  without a creation time, so a dead holder's PID reused by another process
  makes transitions wait and then ask to try again until that process ends;
  this fails closed. A lock or claim that names no holder (only an
  interrupted pre-release test build leaves one), or a chain of more than 64
  recovery claims, also fails closed: it stays until the operator deletes it,
  as the refusal says. A run folder that is not there at a reload (moved,
  another disk at its drive letter, an unplugged or unreadable drive) keeps an
  armed run's reservation (pending), so the next Start stays refused until
  the run's traces are collected or abandoned; an abandonment its folder
  cannot take is kept in this machine's LBA state until the folder is back
  here, and a folder that comes back on another machine is not covered. A
  host that ends while
  it publishes a lock or claim leaves a stray `.tmp` name in the storage
  folder; nothing reads or removes it. Activation can still query a foreign owner synchronously
  (#228). A
  collection queries the new helper's creation time synchronously, once,
  bounded at 5 s.
- The operator still has to know when the writers have finished. A paused
  writer can look idle, and `busy` only catches a writer that holds a file.
  The guide's stop order and the retry cover this.
- Enabling the runner for release still needs the native two-run VMware
  acceptance (#225). LBA 3.1.0 bundles the compatible released DRS v0.3.0
  (#216, PR #231). This ADR adds no runtime pin gate.

---

Generated from [docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0104-trace-collection-lifecycle.md) on `develop`. Edit the source in the repository, not this page.

