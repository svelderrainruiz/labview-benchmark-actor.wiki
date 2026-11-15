# LBA-REQ-092: Run-bound cross-plane corroborate + compare (the ingested collection)

## Governed requirement

- **Requirement:** The system shall corroborate a run-bound receipt collection across its planes and compare the planes' benchmark metrics -- so a fail-closed gate blocks a cross-plane result unless the collected receipts span >= 2 distinct OS-planes, every plane's benchmark PASSED, and each re-derives the dispatched benchmark identity.
- **Rationale:** [[LBA-REQ-091]] binds a live dispatch + returned receipts into a run-bound collection, but nothing consumed it to a single cross-plane verdict + comparison; "corroborated + compared" (the campaign milestone) was ungoverned over the ingested receipts.
- **Fit criterion:** `meshCorroborate.mjs` (`corroborateRun`) corroborates the collected plane receipts cross-plane (>= 2 planes, all PASS, each re-deriving `dispatchIdentity{metric,workload,n}` = the collection identity) + REUSES benchmark-store `compareRuns` ([[LBA-REQ-010]]) for the WIN-vs-LINUX delta, emitting a run-bound `mesh-cross-plane-report@1`; fails closed on a single-plane collection, a non-PASS plane, an identity mismatch, a malformed collection, a non-trend receipt, or a plane mismatch.
- **Verification:** `node experiments/mesh-fulfillment/meshCorroborate.selftest.mjs` (8/8) + the committed two-plane collection corroborates; gated by `mesh-cross-plane-corroborate`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0075]] -- run-bound cross-plane corroborate + compare, roadmap Phase 3, the agent-autonomy campaign)
- Statement: The system shall corroborate a run-bound receipt collection across its planes and compare the planes'
  benchmark metrics -- so a fail-closed gate blocks a cross-plane result unless the collected receipts span >= 2
  distinct OS-planes, every plane's benchmark PASSED, and each re-derives the dispatched benchmark identity.
- Rationale: [[LBA-REQ-091]] binds a live dispatch + the actors' returned receipts into a run-bound collection, but the
  campaign milestone ("corroborated + compared") needs that collection reduced to a single cross-plane verdict + a
  benchmark comparison. The benchmark-store already has a governed cross-plane compare core (compareRuns, [[LBA-REQ-010]])
  + the mesh binds a benchmark identity end-to-end, but nothing consumed the run-bound collection to corroborate the
  planes + compare them, fail-closed, for one dispatched run.
- Acceptance Criteria:
  - `meshCorroborate.mjs` (`corroborateRun({ collection })`) consumes the run-bound `receipt-collection@1` and
    corroborates cross-plane: the collected receipts span >= 2 distinct OS-planes (crossPlane), each plane's
    `workload-trend@1` PASSES, each `receipt.plane` matches its collected plane, and each re-derives the dispatch
    identity (`dispatchIdentity{metric,workload,n}` === `collection.identity`).
  - The comparison REUSES benchmark-store `compareRuns` ([[LBA-REQ-010]]) to pair the LINUX (baseline) + WIN (candidate)
    trends into the governed `cross-plane-compare@v1` delta; the run-bound `mesh-cross-plane-report@1` binds the
    corroboration + comparison to the `dispatchId` + `identity`.
  - Fails closed on a single-plane collection, a non-PASS plane, a plane that ran a different benchmark (identity
    mismatch), a malformed collection, a non-trend receipt, or a receipt/collected plane mismatch.
  - Proven deterministically by `meshCorroborate.selftest.mjs` (8/8) + the committed two-plane fan-out collection
    corroborating, gated by `mesh-cross-plane-corroborate` in `verify-local-gates`.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0075]]
- **Tests:** [[T-092]]
- **RTM statement:** The system shall corroborate a run-bound receipt collection across its planes and compare the planes' benchmark metrics -- so a fail-closed gate blocks a cross-plane result unless the collected receipts span >= 2 distinct OS-planes, every plane's benchmark PASSED, and each re-derives the dispatched benchmark identity.
- **Code references:**
  - [experiments/mesh-fulfillment/meshCorroborate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshCorroborate.mjs)
  - [experiments/mesh-fulfillment/meshCorroborate.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshCorroborate.selftest.mjs)
  - [experiments/mesh-fulfillment/meshDispatch.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshDispatch.mjs)
  - [experiments/benchmark-store/benchmarkStore.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-store/benchmarkStore.mjs)
  - [experiments/mesh-fulfillment/mesh-run-collection.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-collection.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0075]] run-bound cross-plane corroborate + compare (roadmap Phase 3, the agent-autonomy campaign): consumes the [[LBA-REQ-091]] run-bound receipt-collection@1 and reduces it to a single cross-plane verdict + comparison. corroborateRun corroborates the collected plane receipts cross-plane -- >= 2 distinct OS-planes, every plane's workload-trend@1 PASSES, each receipt.plane matches its collected plane, and each re-derives dispatchIdentity{metric,workload,n} = the collection identity (so every plane provably ran the SAME dispatched benchmark) -- then REUSES benchmark-store compareRuns ([[LBA-REQ-010]], the governed pure cross-plane compare core) to pair LINUX baseline + WIN candidate into the cross-plane-compare@v1 delta, emitting a run-bound mesh-cross-plane-report@1 bound to the dispatchId + identity. Fails closed on a single-plane collection, a non-PASS plane, an identity mismatch, a malformed collection, a non-trend receipt, or a plane mismatch (selftest 8/8). The committed two-plane fan-out collection corroborates (LINUX+WIN, latest WIN-LINUX = -22ms). Gate mesh-cross-plane-corroborate. No new corroboration/compare gating -- reuses compareRuns + dispatchIdentity.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
