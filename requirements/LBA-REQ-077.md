# LBA-REQ-077: The opt-in verified tier (enrolled-actor receipt attestations)

## Governed requirement

- **Requirement:** The system shall admit a returned mesh-actor receipt into a verified collection only when it carries a valid attestation from its declared, enrolled actor -- so a fail-closed gate proves each collected receipt provably came from a REAL enrolled actor (not a fabricated trend).
- **Rationale:** The fan-out ([[LBA-REQ-076]]) proves a receipt is identity-bound + structurally valid but not that it came from a real enrolled actor -- a rogue participant could fabricate a plausible trend. A public volunteer mesh needs each receipt cryptographically bound to the enrolled actor that produced it; the [[ADR-0016]] enrolled-key engine already exists to reuse.
- **Fit criterion:** `meshVerifiedTier.mjs` REUSES acg-provenance `signBundle`/`verifyWitnessAttestation` (Ed25519, [[ADR-0016]]): each returned receipt is signed by the actor's enrolled key, and a `verified-receipt-collection@1` admits it only when the attestation verifies against the enrolled `mesh-actor-keys.json` allowlist; the committed verified collection re-verifies its attestations offline.
- **Verification:** `node experiments/mesh-fulfillment/meshVerifiedTier.selftest.mjs` (7/7) + the committed verified collection (via the CLI) + every collected receipt attested by its declared enrolled actor + the mesh-run.yml wiring; gated by `mesh-verified-tier-attested`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0058]] -- the opt-in verified tier, roadmap Phase 3)
- Statement: The system shall admit a returned mesh-actor receipt into a verified collection only when it carries a
  valid attestation from its declared, enrolled actor -- so a fail-closed gate proves each collected receipt
  provably came from a REAL enrolled actor (not a fabricated trend).
- Rationale: the fan-out collection ([[LBA-REQ-076]]) proves a returned receipt is identity-bound + structurally valid,
  and fulfillment ([[LBA-REQ-073]]) proves enough distinct actors responded, but nothing proves a receipt actually came
  from a REAL enrolled actor -- a rogue or buggy participant could fabricate a plausible plane-tagged trend. A
  public volunteer mesh with no central server needs each receipt cryptographically bound to the enrolled actor
  that produced it. The [[ADR-0016]] acg-provenance enrolled-key attestation engine already provides this and is reused.
- Acceptance Criteria:
  - `meshVerifiedTier.mjs` attests each returned receipt with the actor's ENROLLED Ed25519 key by REUSING the
    [[ADR-0016]] `signBundle` (an `acg-witness-attestation-v1` whose subject digest is the canonical digest of the
    exact receipt, whose `witnessIdentity` is the actor id).
  - A `verified-receipt-collection@1` binds a validated [[LBA-REQ-076]] collection (by digest) to one attestation per
    collected receipt; `validateVerifiedCollection` requires the collection to validate, the wrapper to bind to it,
    and -- for every collected receipt -- a valid attestation from its declared, enrolled actor (via
    `verifyWitnessAttestation` against `mesh-actor-keys.json`). It fails closed on an unsigned/forged receipt, an
    un-enrolled actor, a key that does not match the enrolled one, an attestation not by the declared actor, an
    orphan attestation, or a tampered digest.
  - The gate `mesh-verified-tier-attested` proves offline: the selftest (7/7); the committed verified collection
    re-verifies against the committed collection + enrolled keys; every collected receipt is attested by its
    declared enrolled actor; and `mesh-run.yml` runs the verified-tier step. The enrolled PUBLIC keys are committed;
    the private keys are not.
- Change Guidance: the verifier + selftest + committed verified collection + enrolled keys live under
  `experiments/mesh-fulfillment/` (`meshVerifiedTier.mjs` / `.selftest.mjs` / `mesh-run-verified-collection.json` /
  `mesh-actor-keys.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
  `mesh-verified-tier-attested` in `verify-local-gates`. Enrolling an actor is publishing its public key to
  `mesh-actor-keys.json`. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0058]]
- **Tests:** [[T-077]]
- **RTM statement:** The system shall admit a returned mesh-actor receipt into a verified collection only when it carries a valid attestation from its declared, enrolled actor -- so a fail-closed gate proves each collected receipt provably came from a REAL enrolled actor (not a fabricated trend).
- **Code references:**
  - [experiments/mesh-fulfillment/meshVerifiedTier.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshVerifiedTier.mjs)
  - [experiments/mesh-fulfillment/meshVerifiedTier.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshVerifiedTier.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-verified-collection.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-verified-collection.json)
  - [experiments/mesh-fulfillment/mesh-actor-keys.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-actor-keys.json)
  - [experiments/acg-provenance/attest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attest.mjs)
  - [.github/workflows/mesh-run.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/mesh-run.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0058]] the opt-in verified tier (roadmap Phase 3): raises the mesh trust bar -- each returned actor receipt is SIGNED by the actor enrolled Ed25519 key, and a verified-receipt-collection@1 admits it only when the attestation verifies against the enrolled mesh-actor-keys.json allowlist. meshVerifiedTier.mjs REUSES the [[ADR-0016]] acg-provenance engine (signBundle/verifyWitnessAttestation) -- no new crypto: attestReturnedReceipt signs the exact receipt; validateVerifiedCollection requires the underlying [[LBA-REQ-076]] collection to validate + binds to it by digest + requires every collected receipt to carry a valid attestation from its declared enrolled actor. Fails closed on unsigned/forged-receipt/un-enrolled-actor/wrong-key/not-declared-actor/orphan-attestation/tampered-digest (selftest 7/7). Committed enrolled PUBLIC keys + verified collection re-verify offline (private keys never committed). .github/workflows/mesh-run.yml runs the opt-in verified-tier step between the fan-out + the fulfillment gate. Gate mesh-verified-tier-attested. Opt-in + additive: plain fan-out still works; enrolling an actor is publishing its public key.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
