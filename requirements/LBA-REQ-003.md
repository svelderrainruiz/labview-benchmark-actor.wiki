# LBA-REQ-003: Agentic infrastructure drives benchmark runs

## Specification

- Status: Proposed
- Area: Benchmarking
- Statement: The extension shall expose the agentic infrastructure as the
  driver for **benchmark runs**, producing a time-series of metrics and a
  time-indexed sequence of captured pictures (frames) for each run.
- Acceptance Criteria:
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
- Change Guidance: Treat the run-result schema as the contract between the
  actor and the viewer; version it explicitly. Frame payloads are stored via
  mprr, not embedded in the envelope. mprr's short-packet analysis summary
  already yields the ordered timeline (`timingTicks64` + `frameId` +
  `payloadDescriptorId`) this contract needs — confirmed by a headless live
  capture (see `experiments/mprr-live-capture/`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.3 Actor / run-result in [[Architecture-Packet]]
- **Decisions:** [[ADR-0001]], [[ADR-0005]], [[ADR-0007]], [[ADR-0009]], [[ADR-0086]]
- **Tests:** [[T-003]]
- **RTM statement:** The agentic infrastructure shall drive benchmark runs, producing a metric time-series and a time-indexed sequence of captured pictures per run.
- **Code references:**
  - [experiments/mprr-live-capture/evidence/short-packet-analysis-summary.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-live-capture/evidence/short-packet-analysis-summary.json)
  - [experiments/manual-procedure-record/fingerprint.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/fingerprint.selftest.mjs)
  - [experiments/manual-procedure-record/frame-diff.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/frame-diff.selftest.mjs)
  - [experiments/manual-procedure-record/verify-capture-adapter.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/verify-capture-adapter.mjs)
  - [experiments/manual-procedure-record/verify-counter.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/verify-counter.mjs)
  - [experiments/manual-procedure-record/verify-producer.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/verify-producer.mjs)
  - [experiments/manual-procedure-record/verify-reader.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/manual-procedure-record/verify-reader.mjs)
  - [experiments/mprr-boot-benchmark/verify-boot-benchmark.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-boot-benchmark/verify-boot-benchmark.mjs)
  - [experiments/mprr-boot-benchmark/verify-boot-benchmark-diff.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-boot-benchmark/verify-boot-benchmark-diff.mjs)
  - [experiments/mprr-boot-benchmark/verify-boot-benchmark-vmware.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-boot-benchmark/verify-boot-benchmark-vmware.mjs)
  - [experiments/mprr-capture-ring/capture-ring-recorder.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/capture-ring-recorder.selftest.mjs)
  - [experiments/mprr-capture-ring/fiducial-capture.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/fiducial-capture.selftest.mjs)
  - [experiments/mprr-capture-ring/settle-detect.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/settle-detect.selftest.mjs)
  - [experiments/mprr-capture-ring/vbox-vnc-source.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/vbox-vnc-source.selftest.mjs)
  - [experiments/mprr-capture-ring/vmware-vnc-source.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/vmware-vnc-source.selftest.mjs)
  - [experiments/mprr-capture-ring/verify-launch-capture.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-launch-capture.mjs)
  - [experiments/mprr-capture-ring/verify-visual-dual-clock.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-visual-dual-clock.mjs)
  - [experiments/mprr-capture-ring/verify-workload-benchmark.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-workload-benchmark.mjs)
  - [experiments/windows-docker-container/experiment-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/experiment-core.selftest.mjs)
  - [experiments/windows-docker-container/feasibility-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/feasibility-core.selftest.mjs)
  - [experiments/windows-docker-container/tcp-relay.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/tcp-relay.selftest.mjs)
  - [experiments/windows-docker-container/verify-display-probe.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-display-probe.mjs)
  - [experiments/windows-docker-container/verify-display-probe.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-display-probe.selftest.mjs)
  - [experiments/windows-docker-container/verify-evidence.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-evidence.selftest.mjs)
  - [experiments/windows-docker-container/verify-feasibility-receipt.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-feasibility-receipt.mjs)
  - [experiments/windows-docker-container/verify-vm-capture.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vm-capture.mjs)
  - [experiments/windows-docker-container/transport-replay-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/transport-replay-core.selftest.mjs)
  - [experiments/windows-docker-container/verify-transport-replay.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-transport-replay.mjs)
  - [experiments/windows-docker-container/verify-transport-replay.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-transport-replay.selftest.mjs)

### RTM notes

Run-result frame model (timingTicks64 + frameId + payloadDescriptorId) proven on real mprr TDMS bytes (20 frames).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
