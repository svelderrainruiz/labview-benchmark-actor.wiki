# LBA-REQ-032: Mesh-stress performance-signature calibration

## Status

Proven

## Area

Analysis / mesh-stress performance signature (mesh-stress-signature@v1)

## Statement

The system shall calibrate a stress-ladder performance-signature
curve from repeated per-rung benchmark signatures so an observed signature maps
to an inferred stress level within the calibrated tolerance band.

## Rationale

The mesh-stress program (mesh-stress-signature@v1, design #272)
re-verifies the maximum drop-free streaming ceiling under a stressed actor mesh
where each actor runs at a different stress level; calibrating each actor's
42-counter performance signature across the stress ladder turns raw per-actor
counters into a monotone, separable, repeatable stress read for later ladder
testing. Builds on performance-counter-correlation@v2 ([[LBA-REQ-011]]).

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The three pure engines (signature extractor, calibration-curve
fitter, stress orchestrator) are delivered under `experiments/mesh-stress-signature/`
(mesh-stress-signature@v1), each with a self-test gated in `verify-local-gates`
and mapped in the RTM; the live Windows/Linux mesh ladder run is the remaining
phase. Builds on [[LBA-REQ-011]] (performance-counter-correlation@v2). Authored under
the singular-requirement directive (one `shall`).

## TestID

[[T-032]]

## CodeRef

experiments/mesh-stress-signature/mesh-stress-signature-schema.json; experiments/mesh-stress-signature/README.md; experiments/mesh-stress-signature/signatureExtractor.mjs; experiments/mesh-stress-signature/signatureExtractor.selftest.mjs; experiments/mesh-stress-signature/calibrationCurveFitter.mjs; experiments/mesh-stress-signature/calibrationCurveFitter.selftest.mjs; experiments/mesh-stress-signature/stressOrchestrator.mjs; experiments/mesh-stress-signature/stressOrchestrator.selftest.mjs; experiments/mesh-stress-signature/liveLadderRun.mjs; experiments/mesh-stress-signature/liveLadderRun.selftest.mjs; experiments/mesh-stress-signature/fixtures/mesh-live-ladder-receipt.json; experiments/mesh-stress-signature/meshCalibrationView.mjs; experiments/mesh-stress-signature/meshCalibrationView.selftest.mjs; experiments/mesh-stress-signature/actorLoad.mjs; experiments/mesh-stress-signature/perActorProcSampler.mjs; experiments/mesh-stress-signature/concurrentMeshRun.mjs; experiments/mesh-stress-signature/concurrentMeshRun.selftest.mjs; experiments/mesh-stress-signature/fixtures/mesh-concurrent-actors-receipt.json; experiments/mesh-stress-signature/winMeshActorCapture.ps1; experiments/mesh-stress-signature/winVmLadderRun.mjs; experiments/mesh-stress-signature/winVmLadderRun.selftest.mjs; experiments/mesh-stress-signature/fixtures/win-vm-ladder-receipt.json; experiments/mesh-stress-signature/concurrentVmMesh.mjs; experiments/mesh-stress-signature/concurrentVmMesh.selftest.mjs; experiments/mesh-stress-signature/fixtures/win-vm-concurrent-receipt.json; experiments/mesh-stress-signature/meshBoardView.mjs; experiments/mesh-stress-signature/meshBoardView.selftest.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
