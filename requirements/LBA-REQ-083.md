# LBA-REQ-083: The mesh carries a second benchmark family (VI Analyzer)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0064]] -- the mesh carries a second benchmark family, roadmap Phase 2 <-> 3)

## Statement

The system shall fulfill the VI Analyzer benchmark through the mesh fulfillment engine as a benchmark
distinct from launch, so a fail-closed gate proves the mesh carries more than one benchmark family (the engine is
benchmark-generic).

## Rationale

the actor mesh (Phase 3) and the cross-plane benchmark suite (Phase 2) grew as two threads that meet
at a gap -- the mesh had only ever fulfilled the launch benchmark ([[LBA-REQ-072]]). The fulfillment engine
([[LBA-REQ-073]]) is written generically, but nothing PROVED it carries more than launch. VI Analyzer now has real
two-plane captures and a proven cross-plane identity ([[LBA-REQ-081]]), so it is the natural second family to run
through the mesh and close the gap.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + committed run live under `experiments/mesh-fulfillment/`
(`viAnalyzerMeshRun.mjs` / `.selftest.mjs` / `mesh-run-vi-analyzer-family.json`), grounded in the committed
`experiments/vi-analyzer/vi-analyzer-trend-live-evidence@1` captures; gate `mesh-benchmark-family-vi-analyzer` in
`verify-local-gates`. A mass-compile / unit-test mesh run is the same adapter + `buildFamilyRun` once real
two-plane captures exist. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-083]]

## CodeRef

experiments/mesh-fulfillment/viAnalyzerMeshRun.mjs; experiments/mesh-fulfillment/viAnalyzerMeshRun.selftest.mjs; experiments/mesh-fulfillment/mesh-run-vi-analyzer-family.json; experiments/mesh-fulfillment/meshFulfillment.mjs; experiments/vi-analyzer/viAnalyzerParity.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
