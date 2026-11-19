# LBA-REQ-078: Transparency-log the mesh-actor attestations (public auditability)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0059]] -- transparency-log the mesh-actor attestations, roadmap Phase 3)

## Statement

The system shall admit a verified mesh-actor attestation only when it carries an inclusion proof
against a transparency-log tree head signed by the enrolled log key -- so a fail-closed gate proves the mesh
receipts are enrolled-signed AND publicly auditable (append-only, tamper-evident).

## Rationale

the verified tier ([[LBA-REQ-077]]) binds each returned receipt to its enrolled actor, but the SET of
attestations is not publicly auditable -- a compromised actor key could sign a receipt, and nothing records the
attestations in an append-only, tamper-evident log a third party can audit. Release provenance already solved
this with the [[ADR-0022]] acg-transparency signed Merkle log (record attestations + admit only with an inclusion
proof against the signed tree head); the mesh reuses it.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + committed logged collection + log key live under
`experiments/mesh-fulfillment/` (`meshTransparency.mjs` / `.selftest.mjs` / `mesh-run-logged-collection.json` /
`mesh-log-key.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
`mesh-attestations-transparency-logged` in `verify-local-gates`. A consistency proof between successive tree
heads (the engine already provides it) extends this to an append-only history. Authored under the
singular-requirement directive (one `shall`).

## TestID

[[T-078]]

## CodeRef

experiments/mesh-fulfillment/meshTransparency.mjs; experiments/mesh-fulfillment/meshTransparency.selftest.mjs; experiments/mesh-fulfillment/mesh-run-logged-collection.json; experiments/mesh-fulfillment/mesh-log-key.json; experiments/acg-transparency/transparency-log.mjs; .github/workflows/mesh-run.yml; experiments/verify-local-gates.mjs

## RTM Status

Proven
