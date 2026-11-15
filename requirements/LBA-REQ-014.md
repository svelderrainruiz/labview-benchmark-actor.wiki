# LBA-REQ-014: Cross-plane benchmark comparison

## Specification

- Status: Proven
- Area: Analysis / storage (extends [[LBA-REQ-009]] storage, [[LBA-REQ-004]] viewer,
  [[LBA-REQ-010]] analysis)
- Statement: The system shall let each plane (LINUX, WIN) produce a
  deterministic benchmark run from the SAME mprr short-packet input, store it on
  a plane-local big drive, and compare the two planes' runs of a shared
  `benchmarkId` -- reporting numeric metric deltas AND content-digest agreement,
  so the next agent can repeat the comparison and get the same verdict.
- Acceptance Criteria:
  - The absorbed mprr short-ring core (`ingestShortPackets`) deterministically
    projects a short-packet stream to a viewer-renderable `[{ t, v }]` series +
    a benchmark summary (blocks, boundary-variation, admission), byte-identical
    for identical input on BOTH planes (the deterministic cross-plane anchor).
  - The shipped viewer renders that series; the deterministic screenshot harness
    captures it twice and asserts BYTE-IDENTICAL per plane (repeatability),
    recording `seriesHash` + `pngSha256`.
  - The benchmark store registers each plane's run (ring-buffer capture BY
    REFERENCE) under a shared `benchmarkId`, and `crossPlaneCompare` reports
    numeric `deltas` + a `digests` section: the deterministic `seriesHash` MUST
    match across planes; the per-plane `pngSha256` is a visual witness; a
    single-plane compare fails closed.
  - The comparison is re-runnable and deterministic (mprr core + projection +
    store are dependency-free): gated by `verify-mprr-ring` (9/9),
    `verify-benchmark-store` (6/6), and local gates #27/#28.
- Change Guidance: Keep the mprr core + projection deterministic and
  dependency-free -- the cross-plane anchor rests on a byte-identical
  `seriesHash`. Treat a cross-OS screenshot pixel difference as an expected
  witness, not a failure. Proven 2026-07-31: a REAL second-plane (WIN) Node run
  (win32/x64, Node v22.15.0, on `actor-win11-decouple` over WinRM) independently
  produced the identical `seriesHash` `7ad1c75d...`, and `crossPlaneCompare`
  confirms the match with all metric deltas 0 (`cross-plane-comparison-receipt.json`,
  gate `cross-plane-comparison-proven-green`). The prior identical-to-LINUX WIN
  `pngSha256` was a synthetic placeholder and has been removed; the per-plane WIN
  screenshot visual witness remains a maintainer step (browser, non-CI).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.6 Analysis in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-014]]
- **RTM statement:** The system shall let each plane (LINUX, WIN) produce a deterministic benchmark run from the same mprr short-packet input, store it on a plane-local big drive, and compare the two planes' runs of a shared benchmarkId, reporting numeric metric deltas and content-digest agreement (the deterministic seriesHash must match across planes; the per-plane screenshot hash is a visual witness).
- **Code references:**
  - [experiments/mprr-ring/mprrRing.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/mprrRing.mjs)
  - [experiments/mprr-ring/mprrViewerSeries.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/mprrViewerSeries.mjs)
  - [experiments/mprr-ring/verify-mprr-ring.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/verify-mprr-ring.mjs)
  - [experiments/mprr-ring/fixtures/short-packet-run.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/fixtures/short-packet-run.json)
  - [experiments/benchmark-store/benchmarkStore.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/benchmarkStore.mjs)
  - [experiments/benchmark-store/register-mprr-run.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/register-mprr-run.mjs)
  - [experiments/benchmark-store/verify-benchmark-store.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/verify-benchmark-store.mjs)
  - [playwright/screenshot.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/playwright/screenshot.mjs)
  - [playwright/screenshot-receipt-LINUX.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/playwright/screenshot-receipt-LINUX.json)
  - [scripts/stage-media.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/stage-media.mjs)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [experiments/benchmark-store/run-LINUX.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/run-LINUX.json)
  - [experiments/benchmark-store/run-WIN.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/run-WIN.json)
  - [experiments/benchmark-store/cross-plane-comparison-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/cross-plane-comparison-receipt.json)
  - [experiments/mprr-capture-ring/workload-cross-plane.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/workload-cross-plane.selftest.mjs)
  - [experiments/mprr-capture-ring/verify-cross-plane-trend.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-cross-plane-trend.mjs)
  - [experiments/mprr-capture-ring/verify-trend.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-trend.mjs)

### RTM notes

LINUX side PROVEN + gated; the cross-plane loop is now PROVEN on a real WIN plane. The absorbed mprr zero-copy short-ring core (mprrRing.mjs, faithful to MPRR-REQ-094/104-119) deterministically ingests a short-packet stream into a viewer series + benchmark summary (verify-mprr-ring 9/9). The shipped viewer renders it and playwright/screenshot.mjs captures a byte-identical PNG twice on LINUX (seriesHash 7ad1c75d0824..., pngSha256 26efa11e6540...). The benchmark store crossPlaneCompare reports numeric deltas + a digests section (the deterministic seriesHash MUST match cross-plane; the per-plane screenshot pngSha256 is a witness), failing closed on a single-plane compare (verify-benchmark-store 6/6); local gates #27/#28. The real LINUX mprr run is registered on the big drive (benchmarkId mprr-short-ring-fixture). PROVEN 2026-07-31: a real WIN Node run (win32/x64, Node v22.15.0, on actor-win11-decouple over WinRM) independently produced the identical deterministic seriesHash 7ad1c75d0824; crossPlaneCompare confirms the match with all metric deltas 0 (gate cross-plane-comparison-proven-green). The prior identical-to-LINUX WIN pngSha256 was a synthetic placeholder and has been removed; the per-plane WIN screenshot visual witness is a pending maintainer step (browser, non-CI). The shipped extension viewer (src/extension.ts) now renders this mprr series by default -- media/mprr-series.json is build-generated by scripts/stage-media.mjs from the fixture via the ring core and bundled into the .vsix -- so the DEPLOYED viewer shows real mprr ring-buffer data (the demo series is only a fallback). PROVEN 2026-07-28: WIN produced the real Windows-native mprr run (PR #80, run-WIN.json) and the first real cross-plane comparison PASSES -- compare-cross-plane.mjs pairs run-LINUX.json + run-WIN.json into cross-plane-comparison-receipt.json with the deterministic seriesHash MATCHING (7ad1c75d0824...) and every numeric metric delta 0; local gate cross-plane-comparison-proven-green re-validates it.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
