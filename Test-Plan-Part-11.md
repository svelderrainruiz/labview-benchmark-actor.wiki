# labview-benchmark-actor — Test Plan (part 11 of 11)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-127]] | [[LBA-REQ-127]] | Host-free (planned) | Stub run-scoped safe-start confirmation, the process list, LabVIEW CLI results and an I/O Trace Options UIA tree; model capture/logging taking effect at launch. Assert missing, invalid, revoked or prior-run confirmation prevents both initial and export launches, before startup side effects. Assert distinct refusals for an existing I/O Trace, another LabVIEW process, unexpected active capture, each of the five option mismatches and a failed or timed-out CLI call. Unexpected startup capture invalidates confirmation, stops/closes only the owned instance, reports possible launch-time capture and never automatically retries or opens Options while capturing. Assert no preference write, previous log removal, foreign process stop or synthetic input; the admitted run reads options, cancels the dialog and marks `ioTraceActive`. |
| [[T-128]] | [[LBA-REQ-128]] | Deterministic (offline, host-free) | Run `node test/capture-tdms.mjs` (fake worker and clock): a sink writes before its first frame (`writing`, 0 frames, threshold 20000 ms); a worker reply that fails with `TDMS_LOW_SPACE` gives `onStop` the reason and the code, and `status()` is `stopped` with them, the frames written and the capture time of the last frame committed, and keeps the first reason at Stop; a dead worker is `stopped` with `TDMS_WORKER`, and after Stop its `framesWritten` and `lastFrameAt` count the frame recovered from the journal; a worker that takes two frames and hangs, with a frame each second, is not stalled while its oldest waiting frame has waited exactly 20 s and is `stalled` 1 s later, told once however long it lasts, with the reason, `framesWritten` and `lastFrameAt`; its next commit makes it `writing` again, told once; frames that stop arriving, and a slow capture whose one frame was skipped for the backlog and whose next is handed over, are not stalled; a commit once Stop has started is not told; a stall that lasts until Stop is what Stop reads; frames that arrive while a PNG write never completes stall TDMS from their arrivals alone, and the stall ends when the frame is offered and committed, while a slow capture whose next frame arrives before the last is offered is not stalled and arrivals after Stop are ignored; a frame the ring deferred is not awaited as an offer, so the next frame after a pause of more than 20 s, handed over at once, is not stalled, while frames the ring keeps deferring with no commit for 20 s stall TDMS; a commit while a later frame is still pending (its PNG write hung, including one that arrived before the committed frame was offered, or in flight and never answered) does not end the wait, so frames that keep arriving stall TDMS once 20 s have passed since that commit and not before; after a pause of more than 20 s, a frame skipped for the backlog, offered after a frame of a second already taken, is not stalled; a frame awaited since 2 s while frames of a second already taken are written 10 s apart ahead of it, with no commit, is not stalled at 22 s and is `stalled` at 23 s, told once through 45 s; the ring tells each frame as it arrives, before its PNG write completes and when the ring is full, and a callback that throws stops nothing; with a PNG write that never completes and 40 frames arriving a second apart, the sink never awaits more frames than the ring holds to write (2), and the frames the ring defers stall TDMS. `node test/extension-activation.mjs`: a palette frame stops TDMS with `TDMS_WRITE`, in the Output line with the code, in the capturing beacon while the capture goes on and in the stop beacon; a worker that cannot start is `stopped` with `TDMS_START`, and its stop beacon's `updatedAt` is when Stop read it; a capture with TDMS off has no `tdms`; a capture whose TDMS kept up ends `writing`; frames TDMS skips for the backlog while a clock passes 20 s stall it, in one Output line and the capturing beacon, and the stall stays in the stop beacon; a third frame that is written makes it `writing` again in the Output and the beacons; a stalled TDMS whose commit arrives during Stop tells no Output line and ends `writing` in the stop beacon; a TDMS stop just before Stop, its rewrite still queued or waiting for the beacon builder, writes no capturing beacon after Stop starts, only the stop beacon with the code; the staged builder carries `tdms` in each beacon and refuses each wrong field. `node test/branch-coverage.mjs`: a `TDMS_START` stop is valid in a failed beacon and a stop with no code is refused. The `handoff-capture-status` gate runs the capture-status self-test (8/8): each beacon carries a valid `tdms`, and a wrong state, count or time, a stop without a code, a stall with a code or a writer with a reason is refused. |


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


## Wiki canonical test pages (evidence adapter)

The `Wiki Canonical Test Pages` CI job turns the real execution results into `rsr/test-evidence@1` evidence so
that a wiki test page can be canonical. It adds no tests and skips none. `node scripts/wikiEvidence.mjs` runs
`node experiments/verify-local-gates.mjs` and each `node <file>` step of `npm test` once, at the current commit:
every gate is a case of `experiments/verify-local-gates.mjs`; every tracked script a gate launches (recorded at run
time by `scripts/wikiEvidenceTrace.mjs`, not guessed from the source) is a case of that script, passing only when its
gate passed; each `npm test` step is one case that passes when the process exits 0. `observations.py evidence
--format jest-json` converts the report, and `python3 scripts/check_wiki_canonical.py` builds the wiki twice from
`docs/` with the canonical block of `.wiki-canonical.json` (merged into `.wiki-generator.json` at run time, so the
`wiki-vault` gate and `wiki-publish` keep generating without evidence), and requires identical output, no
placeholder page and `observations.py check` passing.

A test page is canonical only when a file in the `CodeRef` of a requirement that links it ran and passed at the
same commit and no such file failed. A page whose requirements name no file that ran stays a stub: for example
a verifier script that no gate launches, a receipt, a document, or a Planned or Superseded requirement. The
evidence is execution evidence at a commit on one platform (linux-x64); it does not say the extension is verified,
and the lanes in `docs/testing/not-executed.json` are not run.

`wiki-publish` runs the same adapter and checks before it checks out the wiki, publishes with
`scripts/check_wiki_canonical.py --out .wiki`, and compares a fresh clone of the published wiki with the canonical build
from the same evidence (`--check-dir`); a failing gate, test or check stops the job before anything is published.


## Entry / exit criteria (29119-2)

- **Entry:** the run-result schema and bus message schema are frozen for the
  slice under test.
- **Exit:** every `LBA-REQ` under the slice has a passing deterministic test;
  the local CI/CD gate (`experiments/verify-local-gates.mjs`) is green on both
  runners; the deterministic-logic suites enforce a line-coverage **threshold**
  of at least 75% (`fail-under` 75% in local CI/CD) once the actor logic is
  implemented; transport and deployment items are validated on the real targets
  and recorded as maintainer evidence.

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

