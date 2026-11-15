# LBA-REQ-047: Live golden-VM status and idle-time analysis

## Governed requirement

- **Requirement:** The system shall stream the golden VM live status and analyze a captured timeline for idle spans, so a fail-closed gate proves the committed idle-time analysis is correctly derived from the samples.
- **Rationale:** The human-assisted golden-VM workflow has long stretches of "dead time" invisible to both human and agent (e.g. LabVIEW idle while VIPM silently waits to connect); a live monitor plus a deterministic idle-time analysis surface and quantify that dead time (advances [[ADR-0023]] Phase 1).
- **Fit criterion:** `vm-live-status.sh` streams overall CPU busy% + LabVIEW cpu/mem + vipm/Xvfb over the bridge and captures NDJSON series; `vmStatusAnalysis.mjs` derives idle vs busy spans, idle%, longest idle run; `validateStatusTimelineReceipt` fails closed unless the committed analysis re-derives from the samples and the digest is intact.
- **Verification:** Run `node experiments/vm-live-status/verify-vm-live-status.selftest.mjs` (7/7); gated by `vm-live-status-idle-analysis`. Live: 44s capture on lba-golden, 63.6% idle, longest idle run 18s.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0023]] Phase 1 -- live golden-VM visibility)
- Statement: The system shall stream the golden VM live status and analyze a captured
  timeline for idle spans, so a fail-closed gate proves the committed idle-time analysis
  is correctly derived from the samples.
- Rationale: The human-assisted golden-VM workflow has long stretches of "dead time"
  invisible to both human and agent -- LabVIEW sitting idle while VIPM silently waits to
  connect is the archetype. A live monitor that streams the VM's CPU busy% over the
  bridge, plus a deterministic idle-time analysis of a captured timeline, surface and
  quantify that dead time so it can be driven out (advances [[ADR-0023]] Phase 1).
- Acceptance Criteria:
  - `experiments/vm-live-status/vm-live-status.sh` streams overall CPU busy% (plus
    LabVIEW cpu/mem + vipm/Xvfb presence) over the bridge and can capture an NDJSON series.
  - `vmStatusAnalysis.mjs` derives contiguous idle vs busy spans, idle %, and the longest
    idle run from a sample series.
  - `validateStatusTimelineReceipt` fails closed unless the committed analysis re-derives
    exactly from the samples and the digest is intact.
  - Live evidence: a real 44s capture on `lba-golden` (a mid-capture CPU burst) yielded
    63.6% idle, two idle spans, longest idle run 18s; the receipt records it.
- Change Guidance: The analyzer `experiments/vm-live-status/vmStatusAnalysis.mjs` plus its
  self-test are gated by `vm-live-status-idle-analysis` in `verify-local-gates` and mapped
  in the RTM. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-047]]
- **RTM statement:** The system shall stream the golden VM live status and analyze a captured timeline for idle spans, so a fail-closed gate proves the committed idle-time analysis is correctly derived from the samples.
- **Code references:**
  - [experiments/vm-live-status/vmStatusAnalysis.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-live-status/vmStatusAnalysis.mjs)
  - [experiments/vm-live-status/vm-live-status.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-live-status/vm-live-status.sh)
  - [experiments/vm-live-status/verify-vm-live-status.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-live-status/verify-vm-live-status.selftest.mjs)
  - [experiments/vm-live-status/fixtures/vm-status-timeline-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-live-status/fixtures/vm-status-timeline-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1 (live VM visibility): vm-live-status.sh streams overall CPU busy% + LabVIEW cpu/mem + vipm/Xvfb over the bridge and captures NDJSON; vmStatusAnalysis.mjs derives idle vs busy spans, idle%, longest idle run; validateStatusTimelineReceipt fails closed unless the committed analysis re-derives from the samples and the digest is intact; PROVEN LIVE -- real 44s capture on lba-golden (mid-capture CPU burst) = 63.6% idle, 2 idle spans, longest idle run 18s; gate vm-live-status-idle-analysis (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
