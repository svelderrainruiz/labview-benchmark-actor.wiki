# LBA-REQ-074: GitHub-native mesh-run dispatch transport (repository_dispatch)

## Governed requirement

- **Requirement:** The system shall dispatch a cross-plane benchmark run GitHub-natively via a `repository_dispatch` event carrying a validated `mesh-run-dispatch@1` request bound to its fulfillment, and gate the returned receipts on cross-plane fulfillment -- so a fail-closed gate proves the dispatch->fulfill loop is wired with no central server (the repo IS the queue).
- **Rationale:** [[LBA-REQ-073]] governs mesh-run FULFILLMENT, but the GitHub-native DISPATCH transport did not exist -- no repository_dispatch workflow, no committed dispatch-request contract binding a dispatch to its fulfillment (the roadmap Phase 3 GitHub-native queue).
- **Fit criterion:** `meshDispatch.mjs` validates a `mesh-run-dispatch@1` request (benchmarkId + spec + minActors + planes + dispatchId, carrying the [[LBA-REQ-072]] identity) fail-closed; `.github/workflows/mesh-run.yml` triggers on `repository_dispatch[mesh-run]`, validates the dispatch, then gates `meshFulfillment`; the committed request binds to the [[LBA-REQ-073]] fulfillment (same identity).
- **Verification:** `node experiments/mesh-fulfillment/meshDispatch.selftest.mjs` (7/7) + the committed request (via the CLI) + the dispatch<->fulfillment binding + the mesh-run.yml wiring; gated by `mesh-run-dispatch-wired`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0055]] -- GitHub-native mesh-run dispatch transport, roadmap Phase 3)
- Statement: The system shall dispatch a cross-plane benchmark run GitHub-natively via a `repository_dispatch`
  event carrying a validated `mesh-run-dispatch@1` request bound to its fulfillment, and gate the returned
  receipts on cross-plane fulfillment -- so a fail-closed gate proves the dispatch->fulfill loop is wired with no
  central server (the repo IS the queue).
- Rationale: [[LBA-REQ-073]] governs the FULFILLMENT half of the North Star loop, but the GitHub-native DISPATCH
  transport did not exist -- no `.github/workflows/` used `repository_dispatch`, and there was no committed
  dispatch-request contract binding a dispatch to its fulfillment. The roadmap dispatches on-demand runs through
  the repo (`repository_dispatch` / Actions as the queue) -- no server, fully auditable, "coordinate runs, don't
  hoard data".
- Acceptance Criteria:
  - `meshDispatch.mjs` validates a `mesh-run-dispatch@1` request (`benchmarkId` + `{ metric, workload, n }` spec +
    `minActors` >= 1 + a non-empty valid `requestedPlanes` set + a `dispatchId`) fail-closed, and carries the same
    `launchIdentity` ([[LBA-REQ-072]]) as the fulfillment so a dispatch + its fulfillment are provably the SAME run.
  - `.github/workflows/mesh-run.yml` triggers on `repository_dispatch` (event type `mesh-run`; the client_payload
    IS the request), validates the dispatch (`meshDispatch.mjs`), then gates the returned receipts on cross-plane
    fulfillment (`meshFulfillment.mjs`, [[LBA-REQ-073]]).
  - The gate `mesh-run-dispatch-wired` proves offline: the request validates + fails closed on a malformed request;
    the committed request BINDS to the [[LBA-REQ-073]] fulfillment (same `benchmarkId` + identity + `minActors` +
    planes); and `mesh-run.yml` is wired (triggers on `repository_dispatch[mesh-run]` + runs both verifiers).
- Change Guidance: the verifier + selftest + committed request live under `experiments/mesh-fulfillment/`
  (`meshDispatch.mjs` / `.selftest.mjs` / `mesh-run-dispatch-request.json`); the workflow is
  `.github/workflows/mesh-run.yml`; gate `mesh-run-dispatch-wired` in `verify-local-gates`. The live fan-out
  (actor tasking + receipt collection as Actions artifacts) is the next Phase-3 increment. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0055]]
- **Tests:** [[T-074]]
- **RTM statement:** The system shall dispatch a cross-plane benchmark run GitHub-natively via a repository_dispatch event carrying a validated mesh-run-dispatch@1 request bound to its fulfillment, and gate the returned receipts on cross-plane fulfillment -- so a fail-closed gate proves the dispatch->fulfill loop is wired with no central server (the repo IS the queue).
- **Code references:**
  - [experiments/mesh-fulfillment/meshDispatch.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshDispatch.mjs)
  - [experiments/mesh-fulfillment/meshDispatch.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshDispatch.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-dispatch-request.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-dispatch-request.json)
  - [.github/workflows/mesh-run.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/mesh-run.yml)
  - [experiments/mesh-fulfillment/meshFulfillment.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshFulfillment.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0055]] GitHub-native mesh-run dispatch transport (roadmap Phase 3): closes the dispatch->fulfill loop. meshDispatch.mjs validates a mesh-run-dispatch@1 request (benchmarkId + {metric,workload,n} spec + minActors>=1 + non-empty valid requestedPlanes + dispatchId), carrying the [[LBA-REQ-072]] launchIdentity so a dispatch + its fulfillment ([[LBA-REQ-073]]) are provably the SAME run; fails closed on missing-benchmarkId/bad-minActors/empty-or-invalid-planes/identity-mismatch/tampered-digest (selftest 7/7). .github/workflows/mesh-run.yml triggers on repository_dispatch[mesh-run] (the client_payload IS the request; the repo IS the queue), validates the dispatch, then gates the returned receipts with meshFulfillment (no central DB). Gate mesh-run-dispatch-wired proves offline: the committed request validates + BINDS to the [[LBA-REQ-073]] fulfillment (same benchmarkId + identity + minActors + planes) + mesh-run.yml is wired (repository_dispatch[mesh-run] + both verifiers). Live fan-out (actor tasking + receipt-collection artifacts) is the next Phase-3 increment.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
