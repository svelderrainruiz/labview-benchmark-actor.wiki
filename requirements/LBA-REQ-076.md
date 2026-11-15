# LBA-REQ-076: The live fan-out contract (actor-tasking + receipt-collection)

## Governed requirement

- **Requirement:** The system shall expand a validated mesh-run dispatch into per-plane actor tasking and validate the returned-receipt collection that feeds fulfillment, both identity-bound to the dispatch -- so a fail-closed gate proves every collected receipt provably descends from the dispatched tasks and ran the SAME benchmark.
- **Rationale:** The mesh dispatch->fulfill loop is governed at its ends ([[LBA-REQ-074]] dispatch + [[LBA-REQ-073]] fulfillment) but the MIDDLE -- how a dispatch tasks actors + how their receipts are collected -- was ungoverned, so an assembled receipt set could bypass the fan-out. The roadmap live fan-out needs an identity-bound tasking + collection contract.
- **Fit criterion:** `meshFanout.mjs` derives an `actor-tasking@1` set from the dispatch (one identity-bound task per requested plane) + validates a `receipt-collection@1` mapping returned receipts back to tasks; the committed tasking re-derives from the dispatch + the collection reconstructs the committed [[LBA-REQ-073]] fulfillment; `.github/workflows/mesh-run.yml` runs the fan-out step.
- **Verification:** `node experiments/mesh-fulfillment/meshFanout.selftest.mjs` (7/7) + the committed tasking + collection (via the CLI) + the tasking currency + the fulfillment reconstruction + the mesh-run.yml wiring; gated by `mesh-live-fanout-wired`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0057]] -- the live fan-out contract, roadmap Phase 3)
- Statement: The system shall expand a validated mesh-run dispatch into per-plane actor tasking and validate the
  returned-receipt collection that feeds fulfillment, both identity-bound to the dispatch -- so a fail-closed gate
  proves every collected receipt provably descends from the dispatched tasks and ran the SAME benchmark.
- Rationale: the mesh dispatch->fulfill loop is governed at its two ends (dispatch [[LBA-REQ-074]] + fulfillment
  [[LBA-REQ-073]]) but the MIDDLE was not -- nothing governed how a validated dispatch is expanded into per-actor
  tasking, nor how the actors' returned plane-tagged receipts are collected back into the fulfillment input. The
  roadmap live fan-out (task volunteer actors through the repo, collect their receipts as run artifacts) needs an
  identity-bound, fail-closed contract for the tasking + the collection.
- Acceptance Criteria:
  - `meshFanout.mjs` DERIVES an `actor-tasking@1` set from a validated dispatch: one task per requested plane,
    each carrying the `dispatchId`, the `benchmarkId` + `{ metric, workload, n }` spec, the plane, and the
    dispatched `launchIdentity` ([[LBA-REQ-072]]). `validateTasking` fails closed on an unbound task, an invalid or
    duplicate plane, a non-canonical `taskId`, a spec that does not hash to the identity, uncovered planes, or a
    tampered digest.
  - `meshFanout.mjs` maps a `receipt-collection@1` -- each returned plane-tagged receipt back to its task,
    producing the `{ actorId, plane, receipt }` set `meshFulfillment` consumes. `validateCollection` fails closed
    on a collected receipt with no matching task, a plane mismatch, an invalid trend, an identity mismatch, a
    duplicate actor, an uncovered tasked plane, or a tampered digest.
  - The gate `mesh-live-fanout-wired` proves offline: the selftest (7/7); the committed tasking + collection
    validate; the tasking re-derives from the committed dispatch (currency); the fan-out is identity-bound
    end-to-end; the collection RECONSTRUCTS the committed [[LBA-REQ-073]] fulfillment (grounding); and `mesh-run.yml`
    runs the fan-out step.
- Change Guidance: the verifier + selftest + committed tasking/collection live under
  `experiments/mesh-fulfillment/` (`meshFanout.mjs` / `.selftest.mjs` / `mesh-run-tasking.json` /
  `mesh-run-collection.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
  `mesh-live-fanout-wired` in `verify-local-gates`. Wiring the actors to actually run their task + upload their
  receipt slots into the collection contract with no new governance. Authored under the singular-requirement
  directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0057]]
- **Tests:** [[T-076]]
- **RTM statement:** The system shall expand a validated mesh-run dispatch into per-plane actor tasking and validate the returned-receipt collection that feeds fulfillment, both identity-bound to the dispatch -- so a fail-closed gate proves every collected receipt provably descends from the dispatched tasks and ran the SAME benchmark.
- **Code references:**
  - [experiments/mesh-fulfillment/meshFanout.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshFanout.mjs)
  - [experiments/mesh-fulfillment/meshFanout.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshFanout.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-tasking.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-tasking.json)
  - [experiments/mesh-fulfillment/mesh-run-collection.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-collection.json)
  - [.github/workflows/mesh-run.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/mesh-run.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0057]] the live fan-out contract (roadmap Phase 3): governs the two contracts BETWEEN dispatch ([[LBA-REQ-074]]) + fulfillment ([[LBA-REQ-073]]) -- how a dispatch TASKS actors (actor-tasking@1) + how their returned receipts are COLLECTED back into the fulfillment input (receipt-collection@1), both identity-bound to the dispatch via the [[LBA-REQ-072]] launchIdentity. meshFanout.mjs derives one identity-bound task per requested plane + validates a collection mapping each returned receipt to its task; fails closed on unbound-task/uncovered-plane/no-matching-task/plane-or-identity-mismatch/duplicate-actor/tampered-digest (selftest 7/7). The committed tasking re-derives from the committed dispatch (currency) + the collection reconstructs the committed [[LBA-REQ-073]] fulfillment (grounding: the collected set IS the fulfillment actor set). .github/workflows/mesh-run.yml runs the fan-out step between validating the dispatch + gating fulfillment. Gate mesh-live-fanout-wired. Wiring live actor execution slots into the collection contract with no new governance.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
