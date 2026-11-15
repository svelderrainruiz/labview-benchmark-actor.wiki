# LBA-REQ-039: Mesh-actor registration gated on activation

## Governed requirement

- **Requirement:** The system shall register a golden VM as a mesh actor only after its activation receipt confirms LabVIEW is activated, so a fail-closed gate refuses registration for an unconfirmed or tampered receipt.
- **Rationale:** [[ADR-0023]]'s onboarding invariant is that activation is confirmed before a VM joins the mesh; binding registration to the [[LBA-REQ-038]] activation receipt enforces that an unactivated box cannot be enrolled as a benchmark actor — confirmation and enrollment are one fail-closed chain.
- **Fit criterion:** `registerGoldenActor` validates the `activation-receipt@1` (schema, digest, verdict) and only then composes the golden `mesh-actors.csv` row (idempotent by role+actor_id); an unactivated or tampered receipt is refused and the registry is left untouched.
- **Verification:** Run `node experiments/activation/registerMeshActor.selftest.mjs` (4/4); gated by `mesh-actor-registration-requires-activation` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0023]] Phase 1 — register the golden VM as a mesh actor)
- Statement: The system shall register a golden VM as a mesh actor only after its
  activation receipt confirms LabVIEW is activated, so a fail-closed gate refuses
  registration for an unconfirmed or tampered receipt.
- Rationale: [[ADR-0023]]'s onboarding invariant is that activation is confirmed
  before a VM joins the mesh. Binding registration to the [[LBA-REQ-038]] activation
  receipt enforces that an unactivated or non-operational box cannot be enrolled
  as a benchmark actor — the confirmation and the enrollment are one fail-closed
  chain.
- Acceptance Criteria:
  - `registerGoldenActor` validates the `activation-receipt@1` (schema, digest,
    verdict) and only then composes the golden `mesh-actors.csv` row.
  - Registration is idempotent: re-registering the same role + actor_id replaces
    the row and preserves existing mesh rows.
  - An unactivated or tampered receipt is REFUSED and the registry is left
    untouched (proven by the self-test).
- Change Guidance: The registrar `experiments/activation/registerMeshActor.mjs`
  plus its self-test are gated by `mesh-actor-registration-requires-activation` in
  `verify-local-gates` and mapped in the RTM. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-039]]
- **RTM statement:** The system shall register a golden VM as a mesh actor only after its activation receipt confirms LabVIEW is activated, so a fail-closed gate refuses registration for an unconfirmed or tampered receipt.
- **Code references:**
  - [experiments/activation/registerMeshActor.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/registerMeshActor.mjs)
  - [experiments/activation/registerMeshActor.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/registerMeshActor.selftest.mjs)
  - [experiments/activation/fixtures/activation-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/fixtures/activation-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1: registerGoldenActor enrolls the golden VM in mesh-actors.csv ONLY when the activation-receipt@1 validates as activated (idempotent by role+actor_id); unactivated/tampered receipt refused, registry untouched; gate mesh-actor-registration-requires-activation (selftest 4/4).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
