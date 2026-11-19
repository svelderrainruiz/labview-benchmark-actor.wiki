# LBA-REQ-076: The live fan-out contract (actor-tasking + receipt-collection)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0057]] -- the live fan-out contract, roadmap Phase 3)

## Statement

The system shall expand a validated mesh-run dispatch into per-plane actor tasking and validate the
returned-receipt collection that feeds fulfillment, both identity-bound to the dispatch -- so a fail-closed gate
proves every collected receipt provably descends from the dispatched tasks and ran the SAME benchmark.

## Rationale

the mesh dispatch->fulfill loop is governed at its two ends (dispatch [[LBA-REQ-074]] + fulfillment
[[LBA-REQ-073]]) but the MIDDLE was not -- nothing governed how a validated dispatch is expanded into per-actor
tasking, nor how the actors' returned plane-tagged receipts are collected back into the fulfillment input. The
roadmap live fan-out (task volunteer actors through the repo, collect their receipts as run artifacts) needs an
identity-bound, fail-closed contract for the tasking + the collection.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + committed tasking/collection live under
`experiments/mesh-fulfillment/` (`meshFanout.mjs` / `.selftest.mjs` / `mesh-run-tasking.json` /
`mesh-run-collection.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
`mesh-live-fanout-wired` in `verify-local-gates`. Wiring the actors to actually run their task + upload their
receipt slots into the collection contract with no new governance. Authored under the singular-requirement
directive (one `shall`).

## TestID

[[T-076]]

## CodeRef

experiments/mesh-fulfillment/meshFanout.mjs; experiments/mesh-fulfillment/meshFanout.selftest.mjs; experiments/mesh-fulfillment/mesh-run-tasking.json; experiments/mesh-fulfillment/mesh-run-collection.json; .github/workflows/mesh-run.yml; experiments/verify-local-gates.mjs

## RTM Status

Proven
