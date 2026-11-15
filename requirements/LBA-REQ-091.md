# LBA-REQ-091: Run-bound mesh ingestion (bind a live dispatch + the actors' returned receipts)

## Governed requirement

- **Requirement:** The system shall ingest a live mesh-run dispatch and the actors' returned plane-tagged receipts into a run-bound actor-tasking + receipt-collection bound to the dispatchId -- so a fail-closed gate blocks fulfillment unless every collected receipt provably ran the dispatched benchmark on a tasked plane.
- **Rationale:** The fan-out ([[LBA-REQ-076]]) validates COMMITTED tasking + collection fixtures, but a LIVE run must bind the actual dispatch (the workflow `client_payload`) + the actors' returned receipt artifacts into that contract; nothing governed that ingestion step, so an agent-driven live run could feed the fulfillment gate a receipt set assembled outside the real dispatch.
- **Fit criterion:** `meshIngest.mjs` reads a validated live dispatch (`requestOk` + identity self-consistency, [[LBA-REQ-074]]) + a folder of `returned-receipt@1` files and REUSES the [[LBA-REQ-076]] fan-out (`deriveTasking` + `buildCollection` + `validateTasking` + `validateCollection`) to produce a run-bound tasking + collection bound to the `dispatchId`; fails closed on an uncovered plane, a declared/receipt plane mismatch, a receipt identity mismatch, an unbound task, a duplicate actor, a malformed dispatch, or a malformed returned receipt.
- **Verification:** `node experiments/mesh-fulfillment/meshIngest.selftest.mjs` (8/8); gated by `mesh-run-ingest`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0074]] -- run-bound mesh ingestion, roadmap Phase 3, the agent-autonomy campaign)
- Statement: The system shall ingest a live mesh-run dispatch and the actors' returned plane-tagged receipts into a
  run-bound actor-tasking + receipt-collection bound to the dispatchId -- so a fail-closed gate blocks fulfillment
  unless every collected receipt provably ran the dispatched benchmark on a tasked plane.
- Rationale: the fan-out ([[LBA-REQ-076]]) proves a COMMITTED tasking + collection are identity-bound + valid, but a LIVE
  run must bind the actual dispatch (the workflow `client_payload`) + the actors' returned receipt artifacts into that
  contract. Nothing governed that ingestion step, so an agent-driven live run could hand the fulfillment gate a receipt
  set assembled outside the real dispatch. The agent-autonomy campaign (a real N=2 cross-plane run) needs a run-bound,
  fail-closed ingestion seam.
- Acceptance Criteria:
  - `meshIngest.mjs` reads a validated live dispatch (`requestOk` + `identity === dispatchIdentity(benchmark)`,
    [[LBA-REQ-074]]) + a folder of `returned-receipt@1` files (`{ schema, taskId, actorId, plane, receipt }`), and REUSES
    the [[LBA-REQ-076]] fan-out (`deriveTasking` + `buildCollection` + `validateTasking` + `validateCollection`) to produce
    a run-bound tasking + collection bound to the `dispatchId`.
  - Fails closed on: an uncovered requested plane, a declared/receipt plane mismatch, a returned receipt whose identity
    != the dispatched benchmark identity, a receipt bound to an unknown task, a duplicate actor, a malformed dispatch,
    or a malformed returned receipt.
  - Proven deterministically by `meshIngest.selftest.mjs` (8/8), gated by `mesh-run-ingest` in `verify-local-gates`.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0074]]
- **Tests:** [[T-091]]
- **RTM statement:** The system shall ingest a live mesh-run dispatch and the actors' returned plane-tagged receipts into a run-bound actor-tasking + receipt-collection bound to the dispatchId -- so a fail-closed gate blocks fulfillment unless every collected receipt provably ran the dispatched benchmark on a tasked plane.
- **Code references:**
  - [experiments/mesh-fulfillment/meshIngest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshIngest.mjs)
  - [experiments/mesh-fulfillment/meshIngest.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshIngest.selftest.mjs)
  - [experiments/mesh-fulfillment/meshFanout.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshFanout.mjs)
  - [experiments/mesh-fulfillment/meshDispatch.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshDispatch.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0074]] run-bound mesh ingestion (roadmap Phase 3, the agent-autonomy campaign): binds a LIVE mesh-run dispatch (the workflow client_payload) + the actors' returned plane-tagged receipts (returned-receipt@1 files) into a run-bound actor-tasking + receipt-collection bound to the dispatchId. meshIngest.mjs REUSES meshDispatch.requestOk ([[LBA-REQ-074]] dispatch validation) + meshFanout deriveTasking/buildCollection/validateTasking/validateCollection ([[LBA-REQ-076]] fan-out gating) -- no new gating logic; it is the LIVE data path into the committed fan-out contract. Fails closed on an uncovered requested plane, a declared/receipt plane mismatch, a returned receipt whose identity != the dispatched benchmark, a receipt bound to an unknown task, a duplicate actor, a malformed dispatch, or a malformed returned receipt (selftest 8/8). Gate mesh-run-ingest. The run-bound seam the agent driver feeds real Linux + Windows launch receipts through.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
