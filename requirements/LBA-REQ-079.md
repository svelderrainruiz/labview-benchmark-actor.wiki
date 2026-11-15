# LBA-REQ-079: The append-only consistency proof (the mesh transparency log only grows)

## Governed requirement

- **Requirement:** The system shall admit the mesh transparency log's current tree head only when a consistency proof proves it contains an earlier signed tree head unchanged -- so a fail-closed gate proves the log is APPEND-ONLY (no logged attestation removed or rewritten as it grew).
- **Rationale:** [[ADR-0059]] records + proves INCLUSION of each attestation and calls the log append-only, but inclusion alone does not prove the log only GROWS -- a log operator could publish a head that silently drops an earlier entry. The RFC-6962 consistency proof (already in the acg-transparency engine) closes that.
- **Fit criterion:** `meshLogHistory.mjs` REUSES `consistencyProof`/`verifyConsistency` ([[ADR-0022]]): a `logged-collection-history@1` binds an earlier + the current signed tree head + a consistency proof, admitted only when the later tree provably contains the earlier unchanged + the current head matches the committed [[LBA-REQ-078]] log root.
- **Verification:** `node experiments/mesh-fulfillment/meshLogHistory.selftest.mjs` (7/7) + the committed history (via the CLI) + the strict growth + the consistency proof + the 078-log binding + the mesh-run.yml wiring; gated by `mesh-log-append-only`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0060]] -- the append-only consistency proof, roadmap Phase 3)
- Statement: The system shall admit the mesh transparency log's current tree head only when a consistency proof
  proves it contains an earlier signed tree head unchanged -- so a fail-closed gate proves the log is APPEND-ONLY
  (no logged attestation removed or rewritten as it grew).
- Rationale: [[ADR-0059]] records the attestations into a signed Merkle log and proves each is INCLUDED, and calls the
  log append-only -- but inclusion alone does not prove the log only GROWS: a malicious or buggy log operator could
  publish a new tree head that silently drops or rewrites an earlier entry, and each inclusion proof against that
  head would still verify. The RFC-6962 consistency proof (already in the [[ADR-0022]] acg-transparency engine) proves
  a later tree head extends an earlier one with no entry removed or altered.
- Acceptance Criteria:
  - `meshLogHistory.mjs` builds a `logged-collection-history@1` binding an EARLIER signed tree head (the log at
    `firstSize`) + the CURRENT signed tree head (the full log) + the RFC-6962 consistency proof between them, over
    the real attestation entry leaves, by REUSING the [[ADR-0022]] `signTreeHead` / `consistencyProof`.
  - `validateHistory` requires both tree heads to verify against the enrolled log key + share the log identity, the
    log to have STRICTLY GROWN (`firstSize < secondSize`), the consistency proof to prove append-only extension
    (`verifyConsistency`), and the current tree head to be the real attestation set AND to match the committed
    [[LBA-REQ-078]] log by Merkle root + size. It fails closed on an unsigned/wrong-key tree head, a non-growing or
    shrinking log, a consistency proof that does not verify (a rewritten/forked log), a current head that does not
    match the committed log, or a tampered digest.
  - The gate `mesh-log-append-only` proves offline: the selftest (7/7); the committed history re-verifies (both
    signed tree heads + the consistency proof); the log strictly grew; the current tree head is the committed
    [[LBA-REQ-078]] log (same Merkle root + size); and `mesh-run.yml` runs the append-only step. The enrolled log PUBLIC
    key is committed; the private key is not.
- Change Guidance: the verifier + selftest + committed history + log-history key live under
  `experiments/mesh-fulfillment/` (`meshLogHistory.mjs` / `.selftest.mjs` / `mesh-run-log-history.json` /
  `mesh-log-history-key.json`); the workflow step is in `.github/workflows/mesh-run.yml`; gate
  `mesh-log-append-only` in `verify-local-gates`. Inclusion ([[LBA-REQ-078]]) + consistency (here) are the full RFC-6962
  transparency guarantee for the mesh. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0060]]
- **Tests:** [[T-079]]
- **RTM statement:** The system shall admit the mesh transparency log's current tree head only when a consistency proof proves it contains an earlier signed tree head unchanged -- so a fail-closed gate proves the log is APPEND-ONLY (no logged attestation removed or rewritten as it grew).
- **Code references:**
  - [experiments/mesh-fulfillment/meshLogHistory.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshLogHistory.mjs)
  - [experiments/mesh-fulfillment/meshLogHistory.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshLogHistory.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-run-log-history.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-log-history.json)
  - [experiments/mesh-fulfillment/mesh-log-history-key.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-log-history-key.json)
  - [experiments/acg-transparency/transparency-log.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/transparency-log.mjs)
  - [.github/workflows/mesh-run.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/mesh-run.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0060]] the append-only consistency proof (roadmap Phase 3): closes the append-only claim of [[LBA-REQ-078]] -- inclusion proves an attestation IS in the log, consistency proves the log only GROWS. meshLogHistory.mjs REUSES the [[ADR-0022]] acg-transparency engine (signTreeHead/consistencyProof/verifyConsistency, RFC-6962) -- no new crypto: a logged-collection-history@1 binds an earlier + the current signed tree head + a consistency proof over the real attestation leaves. validateHistory requires both heads to verify against the enrolled log key + the log to have strictly grown + the consistency proof to prove append-only extension + the current head to match the committed [[LBA-REQ-078]] log by Merkle root + size. Fails closed on unsigned/wrong-key-head/non-growing-or-shrinking/bad-consistency-proof/wrong-current-root/tampered-digest (selftest 7/7). Committed enrolled log PUBLIC key + history re-verify offline (private key never committed). .github/workflows/mesh-run.yml runs the append-only step. Gate mesh-log-append-only. Inclusion (078) + consistency (079) = the full RFC-6962 transparency guarantee for the mesh.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
