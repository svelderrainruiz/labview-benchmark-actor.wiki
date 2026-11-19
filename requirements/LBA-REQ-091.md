# LBA-REQ-091: Run-bound mesh ingestion (bind a live dispatch + the actors' returned receipts)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0074]] -- run-bound mesh ingestion, roadmap Phase 3, the agent-autonomy campaign)

## Statement

The system shall ingest a live mesh-run dispatch and the actors' returned plane-tagged receipts into a
run-bound actor-tasking + receipt-collection bound to the dispatchId -- so a fail-closed gate blocks fulfillment
unless every collected receipt provably ran the dispatched benchmark on a tasked plane.

## Rationale

the fan-out ([[LBA-REQ-076]]) proves a COMMITTED tasking + collection are identity-bound + valid, but a LIVE
run must bind the actual dispatch (the workflow `client_payload`) + the actors' returned receipt artifacts into that
contract. Nothing governed that ingestion step, so an agent-driven live run could hand the fulfillment gate a receipt
set assembled outside the real dispatch. The agent-autonomy campaign (a real N=2 cross-plane run) needs a run-bound,
fail-closed ingestion seam.

## Acceptance Criteria

- `meshIngest.mjs` reads a validated live dispatch (`requestOk` + `identity === dispatchIdentity(benchmark)`,
  [[LBA-REQ-074]]) + a folder of `returned-receipt@1` files (`{ schema, taskId, actorId, plane, receipt }`), and REUSES
  the [[LBA-REQ-076]] fan-out (`deriveTasking` + `buildCollection` + `validateTasking` + `validateCollection`) to produce
  a run-bound tasking + collection bound to the `dispatchId`.
- Fails closed on: an uncovered requested plane, a declared/receipt plane mismatch, a returned receipt whose identity
  != the dispatched benchmark identity, a receipt bound to an unknown task, a duplicate actor, a malformed dispatch,
  or a malformed returned receipt.
- Proven deterministically by `meshIngest.selftest.mjs` (8/8), gated by `mesh-run-ingest` in `verify-local-gates`.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-091]]

## CodeRef

experiments/mesh-fulfillment/meshIngest.mjs; experiments/mesh-fulfillment/meshIngest.selftest.mjs; experiments/mesh-fulfillment/meshFanout.mjs; experiments/mesh-fulfillment/meshDispatch.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
