# LBA-REQ-073: Mesh-run cross-plane fulfillment (the North Star loop)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0054]] -- mesh-run cross-plane fulfillment, roadmap Phase 3)

## Statement

The system shall prove fulfillment of a DISPATCHED cross-plane benchmark run by validating that
>= N distinct enrolled mesh actors from the requested planes each returned a valid plane-tagged receipt for the
SAME benchmark identity -- so a fail-closed gate proves the mesh run was fulfilled by enough independent
cross-plane actors, with no central results database (the returned receipts ARE the result).

## Rationale

the North Star is a horizontally-scaled, sandbox-isolated actor mesh -- a requester dispatches a
cross-plane benchmark run and independent volunteer golden-VM actors return plane-tagged receipts (roadmap
Phase 3, the section-8 metric "a requester dispatches a run and receives >= 2 independent, plane-tagged receipts
from volunteer actors"). The pieces existed but were uncomposed: [[LBA-REQ-039]] enrolls an actor (not fulfillment);
[[LBA-REQ-040]]/041 prove distributed shards + routing among ripgrep-only instances (not benchmark receipts);
[[LBA-REQ-018]] proves CLAIM/ACK/DONE dispatch for uplift/doc/test domains (not benchmark-mesh fulfillment).

## Acceptance Criteria

- A committed receipt (`experiments/mesh-fulfillment/mesh-run-fulfillment-receipt.json`, schema
  `mesh-run-fulfillment-receipt@1`) records a dispatch (`benchmarkId` + benchmark spec + `minActors` +
  `requestedPlanes`) and the actors' returned runs; it is FULFILLED iff >= `minActors` DISTINCT enrolled actors
  responded, the requested planes are covered, each returned a valid plane-tagged `workload-trend@1` (plane
  matching the actor), and all actors share the dispatched benchmark identity.
- `meshFulfillment.mjs` REUSES the [[LBA-REQ-072]] `launchIdentity` (`sha256` over metric + workload + n) as the
  cross-actor agreement invariant, and FAILS CLOSED on too few actors, a duplicate actor, an uncovered plane, an
  invalid receipt, an identity disagreement, or a tampered digest (selftest 7/7); the verdict + digest re-derive
  DETERMINISTICALLY (no VM / network / central DB at gate time).
- The committed receipt seals a REAL run: `labview-ide-launch` fulfilled by `golden-linux` (LINUX) + `golden-win`
  (WIN), each embedding its real plane-tagged launch-trend receipt.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + receipt live under `experiments/mesh-fulfillment/`
(`meshFulfillment.mjs` / `.selftest.mjs` / `mesh-run-fulfillment-receipt.json`); gate
`mesh-run-cross-plane-fulfillment` in `verify-local-gates`. Composes [[LBA-REQ-039]] (actor identity) + [[LBA-REQ-018]]
(dispatch primitives) + [[LBA-REQ-072]] (benchmark identity). The GitHub-native `repository_dispatch` transport is
the next Phase-3 increment. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-073]]

## CodeRef

experiments/mesh-fulfillment/meshFulfillment.mjs; experiments/mesh-fulfillment/meshFulfillment.selftest.mjs; experiments/mesh-fulfillment/mesh-run-fulfillment-receipt.json; experiments/launch-parity/launchParity.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
