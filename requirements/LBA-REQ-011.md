# LBA-REQ-011: CPU/RAM/disk usage correlation with a pre/post-trigger window

## Specification

- Status: Proposed
- Area: Analysis / Resource correlation
- Statement: The system shall correlate **CPU, RAM, and disk** usage samples to
  the benchmark **frame timeline** on a shared epoch-ms / frame axis and, anchored
  on a **trigger** instant (e.g. the LabVIEW Getting-Started-Window-visible frame
  or the benchmark-start marker), shall compute a **pre/post-trigger window
  analysis** — count, mean, min, max and the post-minus-pre delta — for each
  metric.
- Acceptance Criteria:
  - Every resource sample resolves to a frame index (floor of elapsed / frame
    interval; null before frame zero, never clamped), matching the frame-index
    rule the picture-cursor viewer uses ([[LBA-REQ-005]]).
  - The trigger instant resolves to a `triggerFrameIndex`, and each sample is
    classified `pre` or `post` relative to it, with `sinceTriggerMs` recorded.
  - Per metric (CPU %, RAM MB, disk %) a pre-window and a post-window summary
    (count, mean, min, max) and a `deltaMean = post.mean − pre.mean` are emitted;
    a sample whose counter was absent (null) is skipped in that metric's summary.
  - The core is pure and deterministic (no I/O, no capture dependency) so the
    local gate re-validates it: `[Confirmed 2026-07-28]` the self-test is 9/9
    green over a canonical series with a Getting-Started-Window-visible trigger at
    frame 12 (see `experiments/resource-usage-correlation/`).
- Change Guidance: Sampling (typeperf / logman / Get-Counter) and the live
  Getting-Started-Window capture live in the capture harness (the maintainer / VM
  step); keep this module pure so it stays a re-runnable gate artifact.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.6 Analysis in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-011]]
- **RTM statement:** The system shall correlate CPU, RAM, and disk usage samples to the benchmark frame timeline on a shared epoch-ms/frame axis and, anchored on a trigger instant, shall compute a pre/post-trigger window analysis (count, mean, min, max and post-minus-pre delta) for each metric.
- **Code references:**
  - [experiments/resource-usage-correlation/resourceUsageCorrelation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/resourceUsageCorrelation.mjs)
  - [experiments/resource-usage-correlation/receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/receipt.json)
  - [experiments/mprr-capture-ring/in-guest-resource-sampler.py](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/in-guest-resource-sampler.py)
  - [experiments/mprr-capture-ring/resource-correlated-record.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/resource-correlated-record.mjs)
  - [experiments/mprr-capture-ring/live-vbox-resource-correlation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/live-vbox-resource-correlation.mjs)
  - [experiments/mprr-capture-ring/fixtures/labview-launch-resource-correlation.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/fixtures/labview-launch-resource-correlation.json)
  - [experiments/mprr-capture-ring/verify-resource-correlated-record.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-resource-correlated-record.mjs)
  - [experiments/resource-usage-correlation/verify-resource-correlation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/verify-resource-correlation.mjs)
  - [experiments/resource-usage-correlation/performance-counter-schema.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/performance-counter-schema.json)
  - [experiments/resource-usage-correlation/frameMarkers.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/frameMarkers.mjs)
  - [experiments/resource-usage-correlation/frameMarkers.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/frameMarkers.selftest.mjs)
  - [experiments/resource-usage-correlation/performanceCounterCorrelation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/performanceCounterCorrelation.mjs)
  - [experiments/resource-usage-correlation/performanceCounterCorrelation.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/performanceCounterCorrelation.selftest.mjs)
  - [experiments/resource-usage-correlation/linuxProcSampler.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/linuxProcSampler.mjs)
  - [experiments/resource-usage-correlation/fixtures/linux-proc-12fps-capture.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/fixtures/linux-proc-12fps-capture.json)
  - [experiments/resource-usage-correlation/captureAndCorrelate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/captureAndCorrelate.mjs)
  - [experiments/resource-usage-correlation/captureAndCorrelate.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/captureAndCorrelate.selftest.mjs)
  - [experiments/resource-usage-correlation/fixtures/linux-proc-12fps-correlated-trigger.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/fixtures/linux-proc-12fps-correlated-trigger.json)
  - [experiments/mprr-capture-ring/frame-correlator.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/frame-correlator.mjs)
  - [experiments/mprr-capture-ring/frameCorrelatorMarkers.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/frameCorrelatorMarkers.selftest.mjs)
  - [experiments/mprr-capture-ring/frameCorrelatorMarkers.playwright.cjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/frameCorrelatorMarkers.playwright.cjs)
  - [experiments/mprr-capture-ring/fixtures/frame-correlator-markers-playwright-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/fixtures/frame-correlator-markers-playwright-receipt.json)
  - [experiments/mprr-capture-ring/liveV2Capture.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/liveV2Capture.mjs)
  - [experiments/mprr-capture-ring/liveV2Capture.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/liveV2Capture.selftest.mjs)
  - [experiments/mprr-capture-ring/fixtures/live-v2-capture-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/fixtures/live-v2-capture-receipt.json)
  - [experiments/mprr-capture-ring/inGuestSamplerV2.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/inGuestSamplerV2.selftest.mjs)
  - [experiments/mprr-capture-ring/fixtures/in-guest-sampler-v2-capture.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/fixtures/in-guest-sampler-v2-capture.json)
  - [experiments/resource-usage-correlation/winPdhSampler.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/winPdhSampler.ps1)
  - [experiments/resource-usage-correlation/winPdhSampler.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/winPdhSampler.selftest.mjs)
  - [experiments/resource-usage-correlation/fixtures/win-pdh-12fps-capture.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/resource-usage-correlation/fixtures/win-pdh-12fps-capture.json)

### RTM notes

Pure deterministic ESM correlation core; self-test 9/9 green over a canonical CPU/RAM/disk series with a Getting-Started-Window-visible trigger (frame 12; cpu/ram/disk deltaMean 37.25/227.5/23.75). LIVE capture + sampling now PROVEN on the VBox clean room: a REAL LabVIEW IDE launch was benchmarked through the visual ring while an in-guest Python sampler (in-guest-resource-sampler.py, /proc-based system CPU/RAM/disk, guest epoch-ms) ran in a persistent session; the samples were folded onto the host epoch-ms axis via a measured host<->guest offset and correlated to the frame timeline anchored on the UI-READY settle instant (the trigger), so the pre/post windows read machine load WHILE LAUNCHING vs ONCE SETTLED. Real fixture labview-launch-resource-correlation.json (169 samples, 22 pre / 147 post, launchMs 3241; RAM deltaMean +117MB as LabVIEW loads resident, a warm launch is RAM-bound). Re-runnable gate capture-ring-resource-correlation-live re-derives the committed pre/post windows from the committed host-epoch samples (no-rot); the resource-profile panel (buildResourcePanelHtml) + the Open Benchmark Resource Profile command surface it in the extension UI.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
