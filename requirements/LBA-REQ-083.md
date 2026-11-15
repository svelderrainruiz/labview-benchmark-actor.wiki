# LBA-REQ-083: The mesh carries a second benchmark family (VI Analyzer)

## Governed requirement

- **Requirement:** The system shall fulfill the VI Analyzer benchmark through the mesh fulfillment engine as a benchmark distinct from launch, so a fail-closed gate proves the mesh carries more than one benchmark family (the engine is benchmark-generic).
- **Rationale:** The mesh (Phase 3) had only ever fulfilled the launch benchmark; the fulfillment engine ([[LBA-REQ-073]]) is written generically but nothing PROVED it carries the suite. VI Analyzer now has real 2-plane captures + a proven identity ([[LBA-REQ-081]]), so it is the natural 2nd family -- the Phase 2 <-> Phase 3 convergence.
- **Fit criterion:** `viAnalyzerMeshRun.mjs` REUSES `meshFulfillment` (073) + `trendFromEvidence` (081): two golden actors return their VI Analyzer trend from the real evidence, the 073 engine fulfills the run, and a `mesh-benchmark-family-run@1` proves it is a distinct family from launch.
- **Verification:** `node experiments/mesh-fulfillment/viAnalyzerMeshRun.selftest.mjs` (7/7) + the committed run (via the CLI, re-derived from the evidence) + the fulfillment + the distinct-from-launch identity; gated by `mesh-benchmark-family-vi-analyzer`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0064]] -- the mesh carries a second benchmark family, roadmap Phase 2 <-> 3)
- Statement: The system shall fulfill the VI Analyzer benchmark through the mesh fulfillment engine as a benchmark
  distinct from launch, so a fail-closed gate proves the mesh carries more than one benchmark family (the engine is
  benchmark-generic).
- Rationale: the actor mesh (Phase 3) and the cross-plane benchmark suite (Phase 2) grew as two threads that meet
  at a gap -- the mesh had only ever fulfilled the launch benchmark ([[LBA-REQ-072]]). The fulfillment engine
  ([[LBA-REQ-073]]) is written generically, but nothing PROVED it carries more than launch. VI Analyzer now has real
  two-plane captures and a proven cross-plane identity ([[LBA-REQ-081]]), so it is the natural second family to run
  through the mesh and close the gap.
- Acceptance Criteria:
  - `viAnalyzerMeshRun.mjs` REUSES both engines with no new logic: the two golden-VM actors return their VI Analyzer
    `workload-trend@1` via `trendFromEvidence` ([[LBA-REQ-081]], from the committed `vi-analyzer-trend-live-evidence@1`
    captures), and `meshFulfillment.buildReceipt` / `validateReceipt` ([[LBA-REQ-073]]) decides the cross-plane
    fulfillment.
  - A `mesh-benchmark-family-run@1` is `carried` iff the embedded [[LBA-REQ-073]] fulfillment is proven AND the identity
    is the VI Analyzer identity AND that identity is DISTINCT from the launch identity. `validateFamilyRun` fails
    closed if the fulfillment is not proven, the actor receipts do not descend from the real committed evidence, the
    run is not the VI Analyzer benchmark, it is not distinct from launch, or the digest is tampered.
  - The gate `mesh-benchmark-family-vi-analyzer` proves offline: the selftest (7/7); the committed run re-derives
    from the two VI Analyzer captures; the mesh carried a benchmark distinct from launch; the carried benchmark is
    VI Analyzer (the [[LBA-REQ-081]] identity); and the embedded fulfillment is a real [[LBA-REQ-073]] cross-plane
    fulfillment (>= 2 distinct actors, both planes).
- Change Guidance: the verifier + selftest + committed run live under `experiments/mesh-fulfillment/`
  (`viAnalyzerMeshRun.mjs` / `.selftest.mjs` / `mesh-run-vi-analyzer-family.json`), grounded in the committed
  `experiments/vi-analyzer/vi-analyzer-trend-live-evidence@1` captures; gate `mesh-benchmark-family-vi-analyzer` in
  `verify-local-gates`. A mass-compile / unit-test mesh run is the same adapter + `buildFamilyRun` once real
  two-plane captures exist. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0064]]
- **Tests:** [[T-083]]
- **RTM statement:** The system shall fulfill the VI Analyzer benchmark through the mesh fulfillment engine as a benchmark distinct from launch, so a fail-closed gate proves the mesh carries more than one benchmark family (the engine is benchmark-generic).
- **Code references:**
  - [experiments/mesh-fulfillment/viAnalyzerMeshRun.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/viAnalyzerMeshRun.mjs)
  - [experiments/mesh-fulfillment/viAnalyzerMeshRun.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/viAnalyzerMeshRun.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-vi-analyzer-family.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-vi-analyzer-family.json)
  - [experiments/mesh-fulfillment/meshFulfillment.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshFulfillment.mjs)
  - [experiments/vi-analyzer/viAnalyzerParity.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/viAnalyzerParity.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0064]] the mesh carries a 2nd benchmark family (roadmap Phase 2 <-> 3 convergence): proves the mesh fulfillment engine [[LBA-REQ-073]] is BENCHMARK-GENERIC by fulfilling the VI Analyzer benchmark ([[LBA-REQ-081]] identity, distinct from launch) through the same engine. viAnalyzerMeshRun.mjs REUSES meshFulfillment (buildReceipt/validateReceipt, 073) + trendFromEvidence (081) with NO new fulfillment logic: two golden actors (golden-linux + golden-win) return their VI Analyzer workload-trend@1 from the real committed vi-analyzer-trend-live-evidence@1, the 073 engine decides fulfillment. A mesh-benchmark-family-run@1 is carried iff the fulfillment is proven AND the identity is VI Analyzer AND distinct from launch. Fails closed on not-fulfilled/actor-receipts-not-descending-from-evidence/not-VI-Analyzer/not-distinct-from-launch/tampered-digest (selftest 7/7). Committed run re-derives byte-stably from the two evidence captures (currency+grounding). Gate mesh-benchmark-family-vi-analyzer. The mesh now provably carries >1 benchmark; further families are an instantiation, no new machinery.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
