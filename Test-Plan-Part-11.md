# labview-benchmark-actor — Test Plan (part 11 of 12)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-127]] | [[LBA-REQ-127]] | Host-free (planned) | Stub run-scoped safe-start confirmation, the process list, LabVIEW CLI results and an I/O Trace Options UIA tree; model capture/logging taking effect at launch. Assert missing, invalid, revoked or prior-run confirmation prevents both initial and export launches, before startup side effects. Assert distinct refusals for an existing I/O Trace, another LabVIEW process, unexpected active capture, each of the five option mismatches and a failed or timed-out CLI call. Unexpected startup capture invalidates confirmation, stops/closes only the owned instance, reports possible launch-time capture and never automatically retries or opens Options while capturing. Assert no preference write, previous log removal, foreign process stop or synthetic input; the admitted run reads options, cancels the dialog and marks `ioTraceActive`. |
| [[T-128]] | [[LBA-REQ-128]] | Deterministic (offline, host-free) | Run `node test/capture-tdms.mjs` (fake worker and clock): a sink writes before its first frame (`writing`, 0 frames, threshold 20000 ms); a worker reply that fails with `TDMS_LOW_SPACE` gives `onStop` the reason and the code, and `status()` is `stopped` with them, the frames written and the capture time of the last frame committed, and keeps the first reason at Stop; a dead worker is `stopped` with `TDMS_WORKER`, and after Stop its `framesWritten` and `lastFrameAt` count the frame recovered from the journal; a worker that takes two frames and hangs, with a frame each second, is not stalled while its oldest waiting frame has waited exactly 20 s and is `stalled` 1 s later, told once however long it lasts, with the reason, `framesWritten` and `lastFrameAt`; its next commit makes it `writing` again, told once; frames that stop arriving, and a slow capture whose one frame was skipped for the backlog and whose next is handed over, are not stalled; a commit once Stop has started is not told; a stall that lasts until Stop is what Stop reads; frames that arrive while a PNG write never completes stall TDMS from their arrivals alone, and the stall ends when the frame is offered and committed, while a slow capture whose next frame arrives before the last is offered is not stalled and arrivals after Stop are ignored; a frame the ring deferred is not awaited as an offer, so the next frame after a pause of more than 20 s, handed over at once, is not stalled, while frames the ring keeps deferring with no commit for 20 s stall TDMS; a commit while a later frame is still pending (its PNG write hung, including one that arrived before the committed frame was offered, or in flight and never answered) does not end the wait, so frames that keep arriving stall TDMS once 20 s have passed since that commit and not before; after a pause of more than 20 s, a frame skipped for the backlog, offered after a frame of a second already taken, is not stalled; a frame awaited since 2 s while frames of a second already taken are written 10 s apart ahead of it, with no commit, is not stalled at 22 s and is `stalled` at 23 s, told once through 45 s; the ring tells each frame as it arrives, before its PNG write completes and when the ring is full, and a callback that throws stops nothing; with a PNG write that never completes and 40 frames arriving a second apart, the sink never awaits more frames than the ring holds to write (2), and the frames the ring defers stall TDMS. `node test/extension-activation.mjs`: a palette frame stops TDMS with `TDMS_WRITE`, in the Output line with the code, in the capturing beacon while the capture goes on and in the stop beacon; a worker that cannot start is `stopped` with `TDMS_START`, and its stop beacon's `updatedAt` is when Stop read it; a capture with TDMS off has no `tdms`; a capture whose TDMS kept up ends `writing`; frames TDMS skips for the backlog while a clock passes 20 s stall it, in one Output line and the capturing beacon, and the stall stays in the stop beacon; a third frame that is written makes it `writing` again in the Output and the beacons; a stalled TDMS whose commit arrives during Stop tells no Output line and ends `writing` in the stop beacon; a TDMS stop just before Stop, its rewrite still queued or waiting for the beacon builder, writes no capturing beacon after Stop starts, only the stop beacon with the code; the staged builder carries `tdms` in each beacon and refuses each wrong field. `node test/branch-coverage.mjs`: a `TDMS_START` stop is valid in a failed beacon and a stop with no code is refused. The `handoff-capture-status` gate runs the capture-status self-test (8/8): each beacon carries a valid `tdms`, and a wrong state, count or time, a stop without a code, a stall with a code or a writer with a reason is refused. |
| [[T-129]] | [[LBA-REQ-129]] | Deterministic (offline, host-free) | Run `node test/drs-runtime.mjs`: a `drs-trace-check@1` line is accepted bare or wrapped in `{code:0,check}`, and a wrong schema, verdict, level, finding field, series, span, UTC offset or input, a verdict that does not match its findings, two lines and non-JSON are refused; the gate opens a `pass` and the lone `no-traces` warn without asking, asks for `iotrace-history-depth` or `no-traces` beside another warn, and blocks a `fail`; the UTC offset is `+hh:mm` or `-hh:mm` and read from the capture's `startMs` only; the Output lines, the status text and the findings show the verdict, the trace kinds, the aggregates and each finding with its fix; the guide steps hold the Call history depth step before the DETT and NI I/O Trace save steps; a check error shows its cause with the run folder and the station paths removed, together with what follows them after a separator, quoted or unquoted and in any case, and with every other drive, forward-slash drive, `\\host\share` or `//host/share` path removed whole, quoted or unquoted and with spaces, while a URL and a cause without a path are unchanged, an apostrophe inside a quoted path such as `O'Brien` does not close it, a cause longer than 2,000 characters is cut and marked ` (truncated)`, and 100,000 repetitions of `/` or `"//a` are redacted in well under a second; the folder watcher on a fake clock checks a set once after 2 s of stable names, sizes and write times, waits 30 s for a `.det` without its `.txt`, starts again on a change, checks again a set that returns after no files and a file saved again with the same name and size, never overlaps checks and stops on dispose; the check queue makes an on-demand or pre-open request during a pending automatic check wait for it and then run one fresh check shared by every waiting request, applies results in order so the newer status stays, drops a stale result of another run that ends last, and still runs the waiting check after a failed one; a run's trace identity holds the sorted relative names under `NITraces`, subfolders included, and changes with a file's size or write time; a run's queue key is its real path, the same through a junction and, on Windows, in another case, lower-cased on Windows, and the absolute path for a folder that cannot be resolved; the station call on a package fixture without `tools/check-traces.ps1` (DRS v0.1.0) is `unsupported`, and with it passes `-RunFolder` and `-ExpectUtcOffset` as one argument, and refuses stderr, invalid stdout and a runner error. `node test/extension-activation.mjs` with a fake station check: Stop on Windows creates `NITraces` and shows the guide, whose Copy NITraces path, Reveal in File Explorer, Show steps and Check traces act and show it again, and a stable set is checked once; Open Capture in DIAdem blocks a `fail` with each fix, asks for another `warn` and opens only on Open anyway, opens a `pass` and the lone `no-traces` warn without asking, asks when the check cannot run, waits for a check of the run already in flight and then opens on a fresh check while the older result leaves the newer status, and opens as before with "The pinned station cannot check traces" for DRS v0.1.0; a warning accepted while its traces changed to `fail`, or while a newer check of the run found a `fail`, does not start DIAdem and shows the current `fail`, and a change that keeps the same warning asks once more and opens on Open anyway; traces replaced during the station's preparation (stubbed package verification) are checked again immediately before launch: a `fail` starts nothing, a `warn` asks again and opens once on Open anyway and not on cancel, and unchanged traces open once with a single check; `runDrs` calls `beforeLaunch` only after the package is verified and right before the spawn, spawns nothing when it resolves false, and is unchanged without it; Check Traces for Capture checks the latest, a picked or a passed run and writes no path, and with a `captureStorageRoot` of `\Private Captures`, `C:relative\x` or `rel\dir` does not reject but writes its diagnostic and shows its warning naming the setting and none of its value; with a junction or, on Windows, a case-different spelling as the `captureStorageRoot`, the picker's check of a run waits for the guide's check of it in flight, then runs one fresh check. Run `node test/drs-trace-check-real.mjs` (#195): `checkDrsTraces` runs the real `tools/check-traces.ps1` from the pinned DRS v0.2.0 archive (powershell.exe on Windows, pwsh elsewhere; under CI a missing PowerShell or Node.js 24 fails the test) on synthetic `run-<uuid>` folders: no traces is a `warn` with only `no-traces`, two `.det` files a `fail` with the `nitraces` `two-traces` finding, `-ExpectUtcOffset:-05:00` is accepted, a folder not named `run-<uuid>` is refused with a cause naming no path, and each run folder's tree digest is unchanged. |


### Live DETT and I/O Trace demonstration

The operator designated this workload and setup for the [[T-122]] and [[T-126]] laptop demonstrations (grant G26,
6 December 2026):

- **Workload:** NI's example `Serial Write and Read on Two Ports.vi`, opened from `examples\Instrument IO\Serial\`
  in the LabVIEW 2026 installation under test. Its NI-VISA serial calls give I/O Trace content, and its VI
  execution gives DETT content.
- **Serial pair:** a FabulaTech Virtual Serial Port pair joins COM5 and COM6. Both ports must be present.
  `VISA Resource (write)` is COM5 and `VISA Resource (read)` is COM6. The workload sets them for each run and
  never saves the example ([[LBA-REQ-124]]).
- **Bitness:** the demonstration runs once on 32-bit and once on 64-bit LabVIEW 2026. Each run reads that
  installation's VI Server port from its own `LabVIEW.ini` ([[LBA-REQ-124]]). On the laptop the two installations
  used different ports, and the assignment changed between checks ([[ADR-0098]]).
- **Safe startup:** each run requires [[LBA-REQ-127]]'s confirmation from separately authorized preparation
  before either I/O Trace launch. Do not start an unprepared instance merely to discover its startup options;
  the requirements themselves grant no permission for preparation or possible launch-time recording.
- **Data boundary:** the example stays in the NI installation. The demonstration does not copy, attach or
  publish the example or its traces; it records verdicts and counts only.


## Browser / UI validation

- The cursor and picture-panel behavior is verified in a real browser
  (headless is acceptable) over a synthetic run result, mirroring the parent
  repo's preview-viewer harness practice — assert cursor tracking, keyboard
  paging, synchronized picture updates, and the no-frame state, not just
  Node-level logic. `[Assumption]` browser harness stays out of hosted CI (it
  ships as a maintainer harness), consistent with `vi-history-suite`.


## Test coverage (PR Coverage Gate)

Test coverage is measured with **c8** (V8 coverage) and enforced by the **PR Coverage Gate**
(`.github/workflows/coverage.yml`, status context `PR Coverage Gate / coverage`): `npm run test:coverage`
runs the suite under c8, emits a **Cobertura** `coverage/cobertura-coverage.xml` (the retained coverage
artifact), and FAILS below the line-coverage **threshold** (fail-under). The thresholds are parametrized in
`coverage-thresholds.json` (the single knob) and RATCHET upward gradually -- `npm run coverage:bump` raises
each floor toward the measured coverage by at most `step`, capped at `target`, and never lowers a floor.
Adoption floors: lines/statements 70%, functions 58%, branches 45% (measured 73/73/62/49%). Gated locally by
`coverage-artifact-meets-floor` in `verify-local-gates`.


## Local CI/CD verification (local gate)

Local CI/CD **is** testing for this package: the retained experiment receipts
and the RTM `Proven` evidence are re-validated by a real, re-runnable pass/fail
gate rather than trusted as static files.

- **Gate:** `node experiments/verify-local-gates.mjs` (dependency-free ESM). It
  asserts the bus-prototype receipt is green (12/12), the OCR-primitive engine
  is available with byte-exact readback, the shared retained inputs
  (`ground-truth-ledger.json`, `surface-metadata.json`) are present, every
  RTM `Proven` row cites an existing evidence path, and the CPU/RAM/disk
  resource-usage correlation receipt is green ([[LBA-REQ-011]]). Exit code is
  non-zero on any failure.
- **Cross-platform by design.** The seeded workflow
  `.github/workflows/lba-local-gates.yml` runs the gate on **both** a
  `linux-native` and a `windows-native` runner. That parity is the near-term
  horizon — linux-native mirroring the same mprr **ring-buffer** read/replay
  capability windows-native has (best effort). The ring-buffer read/replay path
  is already cross-platform (the mprr `ReviewCaptureTransportReader` targets
  `net8.0` plain, build-proven on windows-native); only surface render and the
  `Windows.Media.Ocr` image-derived-timing production remain windows-bound.
- The workflow is **dormant** while the package is a subtree and activates at
  the standalone repository root ([[LBA-REQ-008]], `docs/cm/cm-plan.md` move step 2).

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

