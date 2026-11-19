# LBA-REQ-003: Agentic infrastructure drives benchmark runs

## Status

Proposed

## Area

Benchmarking

## Statement

The extension shall expose the agentic infrastructure as the
driver for **benchmark runs**, producing a time-series of metrics and a
time-indexed sequence of captured pictures (frames) for each run.

## Rationale



## Acceptance Criteria

- A benchmark run emits a schema-versioned result containing (i) an ordered
  metric time-series and (ii) an ordered set of captured pictures, each
  stamped with a monotonic run-relative timestamp.
- Metric samples and captured pictures share one run clock so any time can be
  resolved to both a metric value and the nearest picture.
- A run is reproducible: the same inputs and golden VM produce an
  equivalently-shaped result (bounded numeric variance is allowed and
  documented).
- Captured pictures are recorded into the VM-local **mprr ring buffer**
  (long-packet stream) and indexed via the short-packet stream; the
  run-result frame `ref` points at that local store, never at bytes carried
  over the coordination bus ([[LBA-REQ-009]], [[ADR-0005]]).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Treat the run-result schema as the contract between the
actor and the viewer; version it explicitly. Frame payloads are stored via
mprr, not embedded in the envelope. mprr's short-packet analysis summary
already yields the ordered timeline (`timingTicks64` + `frameId` +
`payloadDescriptorId`) this contract needs — confirmed by a headless live
capture (see `experiments/mprr-live-capture/`).

## TestID

[[T-003]]

## CodeRef

experiments/mprr-live-capture/evidence/short-packet-analysis-summary.json; experiments/manual-procedure-record/fingerprint.selftest.mjs; experiments/manual-procedure-record/frame-diff.selftest.mjs; experiments/manual-procedure-record/verify-capture-adapter.mjs; experiments/manual-procedure-record/verify-counter.mjs; experiments/manual-procedure-record/verify-producer.mjs; experiments/manual-procedure-record/verify-reader.mjs; experiments/mprr-boot-benchmark/verify-boot-benchmark.mjs; experiments/mprr-boot-benchmark/verify-boot-benchmark-diff.mjs; experiments/mprr-boot-benchmark/verify-boot-benchmark-vmware.mjs; experiments/mprr-capture-ring/capture-ring-recorder.selftest.mjs; experiments/mprr-capture-ring/fiducial-capture.selftest.mjs; experiments/mprr-capture-ring/settle-detect.selftest.mjs; experiments/mprr-capture-ring/vbox-vnc-source.selftest.mjs; experiments/mprr-capture-ring/vmware-vnc-source.selftest.mjs; experiments/mprr-capture-ring/verify-launch-capture.mjs; experiments/mprr-capture-ring/verify-visual-dual-clock.mjs; experiments/mprr-capture-ring/verify-workload-benchmark.mjs; experiments/windows-docker-container/experiment-core.selftest.mjs; experiments/windows-docker-container/feasibility-core.selftest.mjs; experiments/windows-docker-container/tcp-relay.selftest.mjs; experiments/windows-docker-container/verify-display-probe.mjs; experiments/windows-docker-container/verify-display-probe.selftest.mjs; experiments/windows-docker-container/verify-evidence.selftest.mjs; experiments/windows-docker-container/verify-feasibility-receipt.mjs; experiments/windows-docker-container/verify-vm-capture.mjs; experiments/windows-docker-container/transport-replay-core.selftest.mjs; experiments/windows-docker-container/verify-transport-replay.mjs; experiments/windows-docker-container/verify-transport-replay.selftest.mjs

## RTM Status

Proven
