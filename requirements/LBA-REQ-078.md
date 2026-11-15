# LBA-REQ-078: Transparency-log the mesh-actor attestations (public auditability)

## Governed requirement

- **Requirement:** The system shall admit a verified mesh-actor attestation only when it carries an inclusion proof against a transparency-log tree head signed by the enrolled log key -- so a fail-closed gate proves the mesh receipts are enrolled-signed AND publicly auditable (append-only, tamper-evident).
- **Rationale:** The verified tier ([[LBA-REQ-077]]) binds a receipt to its enrolled actor, but the set of attestations is not publicly auditable -- a compromised key could sign + nothing records the attestations in an append-only log. Release provenance already solved this (the [[ADR-0022]] signed Merkle transparency log); the mesh should reuse it.
- **Fit criterion:** `meshTransparency.mjs` REUSES the acg-transparency engine (`recordRelease`/`verifyReleaseInclusion`, RFC-6962): each verified-tier attestation is recorded into a signed Merkle tree, and a `logged-verified-collection@1` admits it only when its inclusion proof reconstructs the enrolled-key-signed tree head; the committed logged collection re-verifies offline.
- **Verification:** `node experiments/mesh-fulfillment/meshTransparency.selftest.mjs` (7/7) + the committed logged collection (via the CLI) + the signed tree head + every inclusion proof + the mesh-run.yml wiring; gated by `mesh-attestations-transparency-logged`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0059]] -- transparency-log the mesh-actor attestations, roadmap Phase 3)
- Statement: The system shall admit a verified mesh-actor attestation only when it carries an inclusion proof
  against a transparency-log tree head signed by the enrolled log key -- so a fail-closed gate proves the mesh
  receipts are enrolled-signed AND publicly auditable (append-only, tamper-evident).
- Rationale: the verified tier ([[LBA-REQ-077]]) binds each returned receipt to its enrolled actor, but the SET of
  attestations is not publicly auditable -- a compromised actor key could sign a receipt, and nothing records the
  attestations in an append-only, tamper-evident log a third party can audit. Release provenance already solved
  this with the [[ADR-0022]] acg-transparency signed Merkle log (record attestations + admit only with an inclusion
  proof against the signed tree head); the mesh reuses it.
- Acceptance Criteria:
  - `meshTransparency.mjs` records each verified-tier attestation into an RFC-6962 signed Merkle transparency log
    by REUSING the [[ADR-0022]] `recordRelease` (the Merkle tree over the attestation entry leaves + a tree head signed
    by the enrolled log key + a per-attestation inclusion proof).
  - A `logged-verified-collection@1` binds a validated [[LBA-REQ-077]] verified collection (by digest) to the signed
    tree head + one inclusion proof per attestation; `validateLoggedCollection` requires the verified tier to hold,
    the wrapper to bind to it, the signed tree head to verify against the enrolled log key, and -- for every
    attestation -- a valid inclusion proof against that signed root. It fails closed on an unsigned/wrong-key tree
    head, a missing or non-reconstructing inclusion proof, a tree-size mismatch, a binding mismatch, or a tampered
    digest.
  - The gate `mesh-attestations-transparency-logged` proves offline: the selftest (7/7); the committed logged
    collection re-verifies (signed tree head + every inclusion proof); the tree logs every attestation; and
    `mesh-run.yml` runs the transparency step. The enrolled log PUBLIC key is committed; the private key is not.
- Change Guidance: the verifier + selftest + committed logged collection + log key live under
  `experiments/mesh-fulfillment/` (`meshTransparency.mjs` / `.selftest.mjs` / `mesh-run-logged-collection.json` /
  `mesh-log-key.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
  `mesh-attestations-transparency-logged` in `verify-local-gates`. A consistency proof between successive tree
  heads (the engine already provides it) extends this to an append-only history. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0059]]
- **Tests:** [[T-078]]
- **RTM statement:** The system shall admit a verified mesh-actor attestation only when it carries an inclusion proof against a transparency-log tree head signed by the enrolled log key -- so a fail-closed gate proves the mesh receipts are enrolled-signed AND publicly auditable (append-only, tamper-evident).
- **Code references:**
  - [experiments/mesh-fulfillment/meshTransparency.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshTransparency.mjs)
  - [experiments/mesh-fulfillment/meshTransparency.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshTransparency.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-logged-collection.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-logged-collection.json)
  - [experiments/mesh-fulfillment/mesh-log-key.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-log-key.json)
  - [experiments/acg-transparency/transparency-log.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/transparency-log.mjs)
  - [.github/workflows/mesh-run.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/mesh-run.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0059]] transparency-log the mesh-actor attestations (roadmap Phase 3): completes the trust story -- enrolled-signed ([[LBA-REQ-077]]) AND publicly auditable. meshTransparency.mjs REUSES the [[ADR-0022]] acg-transparency engine (recordRelease/verifyReleaseInclusion/verifySignedTreeHead, RFC-6962 Merkle) -- no new log crypto: each verified-tier attestation is recorded into a signed Merkle tree; a logged-verified-collection@1 binds to the [[LBA-REQ-077]] verified collection by digest + requires the tree head to verify against the enrolled log key + every attestation to carry an inclusion proof against that signed root. Fails closed on unsigned/wrong-key-tree-head/missing-or-non-reconstructing-proof/tree-size-mismatch/binding-mismatch/tampered-digest (selftest 7/7). Committed enrolled log PUBLIC key + logged collection re-verify offline (private key never committed). .github/workflows/mesh-run.yml runs the transparency step after the verified tier + before the fulfillment gate. Gate mesh-attestations-transparency-logged. Verify-before-consume requires BOTH the actor witness signature + a transparency inclusion proof.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
