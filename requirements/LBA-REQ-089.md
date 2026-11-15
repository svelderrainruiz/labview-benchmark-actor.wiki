# LBA-REQ-089: Signed cross-plane corroboration (the enrolled human sign-off over the genuine crossPlane quorum)

## Governed requirement

- **Requirement:** The system shall bind an enrolled human sign-off to the genuine cross-plane quorum -- the reviewer signs the crossPlane quorum digest with their local Ed25519 key -- so a fail-closed gate blocks any signed corroboration unless the quorum is genuinely cross-plane, passes, names the candidate, and carries a verified enrolled approval.
- **Rationale:** [[LBA-REQ-088]] captured a genuine crossPlane machine quorum, but a quorum alone is not the machine corroboration GATE: [[ADR-0018]] (gateReleasePublish) is the quorum PLUS a recorded enrolled human sign-off over that exact quorum. The shipped 1.0.0 had a sign-off but over the SINGLE-PLANE quorum; an honest re-seal needs the enrolled reviewer to sign over the genuine crossPlane quorum. The sign-off is signed with the reviewer's local Ed25519 key (never committed); the agent must not synthesize it.
- **Fit criterion:** `reviewer-workstation/sign-release-quorum.mjs` is a deterministic, offline signing helper (the reviewer signs the committed quorum's bundleDigest locally; the private key never leaves the reviewer). `experiments/acg-quorum/signed-cross-plane-corroboration.mjs` (schema signed-cross-plane-corroboration@1) REUSES gateReleasePublish + requires crossPlane + the consensus names the candidate; the committed receipt records extension 1.0.0 @ 2a0352c + the enrolled reviewer@vi-tech.nl sign-off, verified against the committed allowlist.
- **Verification:** `node experiments/acg-quorum/signed-cross-plane-corroboration.selftest.mjs` (7/7: a signed crossPlane quorum validates; a single-plane, non-pass, un-enrolled, forged, unnamed, or tampered receipt fails closed) + the committed-receipt check, gated by `acg-signed-cross-plane-corroboration`.

## Specification

- Status: Proven
- Area: Assurance / corroboration grid ([[ADR-0071]] -- the genuine two-plane re-seal of the machine corroboration)
- Statement: The system shall bind an enrolled human sign-off to the genuine cross-plane quorum -- the reviewer
  signs the crossPlane quorum digest with their local Ed25519 key -- so a fail-closed gate blocks any signed
  corroboration unless the quorum is genuinely cross-plane, passes, names the candidate, and carries a verified
  enrolled approval.
- Rationale: [[LBA-REQ-088]] captured a genuine crossPlane machine quorum, but a quorum alone is not the machine
  corroboration GATE. [[ADR-0018]] (gateReleasePublish) is the quorum PLUS a recorded, signed sign-off by an enrolled
  reviewer over that exact quorum (the sign-off never substitutes for the quorum). The shipped 1.0.0 had such a
  sign-off, but over the SINGLE-PLANE quorum; an honest re-seal needs the enrolled reviewer to sign over the genuine
  crossPlane quorum. That sign-off is signed with the reviewer's local key (never committed); the agent must not
  synthesize it.
- Acceptance Criteria:
  - `reviewer-workstation/sign-release-quorum.mjs` is a DETERMINISTIC, offline signing helper: the reviewer signs
    the committed crossPlane quorum's bundleDigest with their local Ed25519 key and emits an acg-human-signoff-v1
    (PUBLIC); the private key never leaves the reviewer. It replaces the net-drive ceremony (which timed out).
  - `experiments/acg-quorum/signed-cross-plane-corroboration.mjs` (schema `signed-cross-plane-corroboration@1`)
    REUSES gateReleasePublish ([[ADR-0018]]) and additionally requires the quorum be crossPlane (pass + both os-planes)
    and its consensus name the candidate; it never synthesizes a signature.
  - The committed `signed-cross-plane-corroboration-receipt.json` records extension `1.0.0` @ `2a0352c`, the
    [[LBA-REQ-088]] crossPlane quorum, and the enrolled `reviewer@vi-tech.nl` sign-off over it, verified against the
    committed allowlist.
  - `signed-cross-plane-corroboration.selftest.mjs` (7/7, throwaway key) proves a signed crossPlane quorum validates
    while a single-plane, non-pass, un-enrolled, forged, unnamed, or tampered receipt all fail closed (gate
    `acg-signed-cross-plane-corroboration`).
- Change Guidance: the re-seal lives at `experiments/acg-quorum/signed-cross-plane-corroboration.mjs` (+
  `-receipt.json` + `-selftest.mjs`) with the signing helper at `reviewer-workstation/sign-release-quorum.mjs`; the
  gate is `acg-signed-cross-plane-corroboration`. To re-sign a new commit's quorum, refresh the [[LBA-REQ-088]]
  attestation, then the reviewer re-runs the signing helper over the new quorum. Tightening `verify-composite-release`
  to REQUIRE crossPlane (which rejects the shipped single-plane composite) is operator-gated. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0071]]
- **Tests:** [[T-089]]
- **RTM statement:** The system shall bind an enrolled human sign-off to the genuine cross-plane quorum -- the reviewer signs the crossPlane quorum digest with their local Ed25519 key -- so a fail-closed gate blocks any signed corroboration unless the quorum is genuinely cross-plane, passes, names the candidate, and carries a verified enrolled approval.
- **Code references:**
  - [reviewer-workstation/sign-release-quorum.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/sign-release-quorum.mjs)
  - [reviewer-workstation/render-quorum.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/render-quorum.sh)
  - [reviewer-workstation/verify-quorum-signoff.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/verify-quorum-signoff.mjs)
  - [reviewer-workstation/verify-quorum-signoff.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/verify-quorum-signoff.selftest.mjs)
  - [experiments/acg-quorum/signed-cross-plane-corroboration.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/signed-cross-plane-corroboration.mjs)
  - [experiments/acg-quorum/signed-cross-plane-corroboration.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/signed-cross-plane-corroboration.selftest.mjs)
  - [experiments/acg-quorum/signed-cross-plane-corroboration-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/signed-cross-plane-corroboration-receipt.json)
  - [experiments/acg-reviewer/sign-off.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/sign-off.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0071]] signed cross-plane corroboration = the genuine two-plane RE-SEAL of the machine corroboration. [[LBA-REQ-088]] captured a genuine crossPlane quorum but a quorum alone is not the corroboration GATE: [[ADR-0018]] gateReleasePublish = quorum + a recorded enrolled human sign-off over that exact quorum. The shipped 1.0.0 sign-off was over the SINGLE-PLANE quorum (the defect). reviewer-workstation/sign-release-quorum.mjs = a deterministic offline helper: the reviewer signs the committed crossPlane quorum bundleDigest (2e313a6a...) with their LOCAL Ed25519 key -> acg-human-signoff-v1 (public). signed-cross-plane-corroboration.mjs (schema signed-cross-plane-corroboration@1) REUSES gateReleasePublish + requires crossPlane (pass + both os-planes) + the consensus names the candidate; it never synthesizes a signature. The committed signed-cross-plane-corroboration-receipt.json records ext 1.0.0 @ 2a0352c + the enrolled reviewer@vi-tech.nl sign-off (operator-authorized 'sign it'), verified vs the committed allowlist. selftest 7/7 (throwaway key) proves a single-plane/non-pass/un-enrolled/forged/unnamed/tampered receipt all fail closed; gate acg-signed-cross-plane-corroboration. Tightening verify-composite-release to REQUIRE crossPlane (rejecting the shipped single-plane composite) is operator-gated.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
