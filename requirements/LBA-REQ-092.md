# LBA-REQ-092: Run-bound cross-plane corroborate + compare (the ingested collection)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0075]] -- run-bound cross-plane corroborate + compare, roadmap Phase 3, the agent-autonomy campaign)

## Statement

The system shall corroborate a run-bound receipt collection across its planes and compare the planes'
benchmark metrics -- so a fail-closed gate blocks a cross-plane result unless the collected receipts span >= 2
distinct OS-planes, every plane's benchmark PASSED, and each re-derives the dispatched benchmark identity.

## Rationale

[[LBA-REQ-091]] binds a live dispatch + the actors' returned receipts into a run-bound collection, but the
campaign milestone ("corroborated + compared") needs that collection reduced to a single cross-plane verdict + a
benchmark comparison. The benchmark-store already has a governed cross-plane compare core (compareRuns, [[LBA-REQ-010]])
+ the mesh binds a benchmark identity end-to-end, but nothing consumed the run-bound collection to corroborate the
planes + compare them, fail-closed, for one dispatched run.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-092]]

## CodeRef

experiments/mesh-fulfillment/meshCorroborate.mjs; experiments/mesh-fulfillment/meshCorroborate.selftest.mjs; experiments/mesh-fulfillment/meshDispatch.mjs; experiments/benchmark-store/benchmarkStore.mjs; experiments/mesh-fulfillment/mesh-run-collection.json; experiments/verify-local-gates.mjs

## RTM Status

Proven
