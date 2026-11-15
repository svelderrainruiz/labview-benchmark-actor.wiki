# LBA-REQ-032: Mesh-stress performance-signature calibration

## Governed requirement

- **Requirement:** The system shall calibrate a stress-ladder performance-signature curve from repeated per-rung benchmark signatures so an observed signature maps to an inferred stress level within the calibrated tolerance band.
- **Rationale:** The mesh-stress program re-verifies the maximum drop-free streaming ceiling under a stressed actor mesh (mesh-stress-signature@v1); calibrating each actor's 42-counter performance signature across a stress ladder turns raw per-actor counters into a monotone, separable, repeatable stress read for later ladder testing (design #272, builds on performance-counter-correlation@v2).
- **Fit criterion:** The signature extractor derives per-counter features (mean/std/percentiles/drift/periodicity) plus across-repeat stability (signature vs noise) plus MAD outliers plus cross-counter outlier co-occurrence from repeated runs; the calibration-curve fitter maps each per-rung signature to an expected value plus tolerance band, scores the monotone/separable/repeatable invariants, drops non-tracking features, and inverse-reads an observed signature to an inferred rung with a confidence; the stress orchestrator emits the monotone commanded ladder (per-actor VirtualBox throttle plus host/guest stress-ng) pinning each actor to a distinct level.
- **Verification:** Run `node experiments/mesh-stress-signature/signatureExtractor.selftest.mjs` (5/5), `calibrationCurveFitter.selftest.mjs` (4/4), and `stressOrchestrator.selftest.mjs` (5/5); gated by `mesh-stress-signature-extractor` / `mesh-stress-signature-calibrator` / `mesh-stress-orchestrator` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Analysis / mesh-stress performance signature (mesh-stress-signature@v1)
- Statement: The system shall calibrate a stress-ladder performance-signature
  curve from repeated per-rung benchmark signatures so an observed signature maps
  to an inferred stress level within the calibrated tolerance band.
- Rationale: The mesh-stress program (mesh-stress-signature@v1, design #272)
  re-verifies the maximum drop-free streaming ceiling under a stressed actor mesh
  where each actor runs at a different stress level; calibrating each actor's
  42-counter performance signature across the stress ladder turns raw per-actor
  counters into a monotone, separable, repeatable stress read for later ladder
  testing. Builds on performance-counter-correlation@v2 ([[LBA-REQ-011]]).
- Acceptance Criteria:
  - A performance signature is the repetitive (stable) plus outlier features of
    the per-actor counter series across repeated runs; a feature is signature when
    its across-repeat coefficient-of-variation is within the stability threshold,
    else it is noise.
  - The calibration curve gives, per counter-feature dimension, an expected value
    plus a tolerance band per stress rung, and its fit is scored against the design
    invariants monotone (salient features track the rung), separable (adjacent rung
    bands resolve on at least one dimension), and repeatable (each rung retains
    stable signature features); a non-tracking feature is dropped.
  - An observed signature inverse-reads to an inferred stress rung with a
    confidence derived from the band distance.
  - The commanded ladder is monotone (CPU cap decreases, workload increases from
    idle to saturate) and pins each mesh actor to a distinct level.
- Change Guidance: The three pure engines (signature extractor, calibration-curve
  fitter, stress orchestrator) are delivered under `experiments/mesh-stress-signature/`
  (mesh-stress-signature@v1), each with a self-test gated in `verify-local-gates`
  and mapped in the RTM; the live Windows/Linux mesh ladder run is the remaining
  phase. Builds on [[LBA-REQ-011]] (performance-counter-correlation@v2). Authored under
  the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.6 Analysis in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-032]]
- **RTM statement:** The system shall calibrate a stress-ladder performance-signature curve from repeated per-rung benchmark signatures so an observed signature maps to an inferred stress level within the calibrated tolerance band.
- **Code references:**
  - [experiments/mesh-stress-signature/mesh-stress-signature-schema.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/mesh-stress-signature-schema.json)
  - [experiments/mesh-stress-signature/README.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/README.md)
  - [experiments/mesh-stress-signature/signatureExtractor.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/signatureExtractor.mjs)
  - [experiments/mesh-stress-signature/signatureExtractor.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/signatureExtractor.selftest.mjs)
  - [experiments/mesh-stress-signature/calibrationCurveFitter.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/calibrationCurveFitter.mjs)
  - [experiments/mesh-stress-signature/calibrationCurveFitter.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/calibrationCurveFitter.selftest.mjs)
  - [experiments/mesh-stress-signature/stressOrchestrator.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/stressOrchestrator.mjs)
  - [experiments/mesh-stress-signature/stressOrchestrator.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/stressOrchestrator.selftest.mjs)
  - [experiments/mesh-stress-signature/liveLadderRun.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/liveLadderRun.mjs)
  - [experiments/mesh-stress-signature/liveLadderRun.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/liveLadderRun.selftest.mjs)
  - [experiments/mesh-stress-signature/fixtures/mesh-live-ladder-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/fixtures/mesh-live-ladder-receipt.json)
  - [experiments/mesh-stress-signature/meshCalibrationView.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/meshCalibrationView.mjs)
  - [experiments/mesh-stress-signature/meshCalibrationView.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/meshCalibrationView.selftest.mjs)
  - [experiments/mesh-stress-signature/actorLoad.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/actorLoad.mjs)
  - [experiments/mesh-stress-signature/perActorProcSampler.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/perActorProcSampler.mjs)
  - [experiments/mesh-stress-signature/concurrentMeshRun.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/concurrentMeshRun.mjs)
  - [experiments/mesh-stress-signature/concurrentMeshRun.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/concurrentMeshRun.selftest.mjs)
  - [experiments/mesh-stress-signature/fixtures/mesh-concurrent-actors-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/fixtures/mesh-concurrent-actors-receipt.json)
  - [experiments/mesh-stress-signature/winMeshActorCapture.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/winMeshActorCapture.ps1)
  - [experiments/mesh-stress-signature/winVmLadderRun.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/winVmLadderRun.mjs)
  - [experiments/mesh-stress-signature/winVmLadderRun.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/winVmLadderRun.selftest.mjs)
  - [experiments/mesh-stress-signature/fixtures/win-vm-ladder-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/fixtures/win-vm-ladder-receipt.json)
  - [experiments/mesh-stress-signature/concurrentVmMesh.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/concurrentVmMesh.mjs)
  - [experiments/mesh-stress-signature/concurrentVmMesh.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/concurrentVmMesh.selftest.mjs)
  - [experiments/mesh-stress-signature/fixtures/win-vm-concurrent-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/fixtures/win-vm-concurrent-receipt.json)
  - [experiments/mesh-stress-signature/meshBoardView.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/meshBoardView.mjs)
  - [experiments/mesh-stress-signature/meshBoardView.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-stress-signature/meshBoardView.selftest.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

The three pure mesh-stress-signature engines (mesh-stress-signature@v1, design #272) are delivered + gated: signatureExtractor (per-counter features mean/std/percentiles/drift/periodicity + across-repeat stability signature-vs-noise + MAD outliers with std-fallback + cross-counter co-occurrence; selftest 5/5, gate mesh-stress-signature-extractor), calibrationCurveFitter (per counter-feature stressRung to expected+tolerance band + monotone/separable/repeatable invariants + inverse read; selftest 4/4, gate mesh-stress-signature-calibrator), stressOrchestrator (monotone commanded ladder cpuExecutionCap 100 to 20 + per-actor VBox cpuexecutioncap/bandwidthctl throttle + host/guest stress-ng + ladder plan pinning each actor to a distinct level; selftest 5/5, gate mesh-stress-orchestrator). Builds on performance-counter-correlation@v2 ([[LBA-REQ-011]]). The live Win/Linux mesh ladder run + a receipt is the remaining phase.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
