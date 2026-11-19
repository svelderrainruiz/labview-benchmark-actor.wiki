# LBA-REQ-089: Signed cross-plane corroboration (the enrolled human sign-off over the genuine crossPlane quorum)

## Status

Proven

## Area

Assurance / corroboration grid ([[ADR-0071]] -- the genuine two-plane re-seal of the machine corroboration)

## Statement

The system shall bind an enrolled human sign-off to the genuine cross-plane quorum -- the reviewer
signs the crossPlane quorum digest with their local Ed25519 key -- so a fail-closed gate blocks any signed
corroboration unless the quorum is genuinely cross-plane, passes, names the candidate, and carries a verified
enrolled approval.

## Rationale

[[LBA-REQ-088]] captured a genuine crossPlane machine quorum, but a quorum alone is not the machine
corroboration GATE. [[ADR-0018]] (gateReleasePublish) is the quorum PLUS a recorded, signed sign-off by an enrolled
reviewer over that exact quorum (the sign-off never substitutes for the quorum). The shipped 1.0.0 had such a
sign-off, but over the SINGLE-PLANE quorum; an honest re-seal needs the enrolled reviewer to sign over the genuine
crossPlane quorum. That sign-off is signed with the reviewer's local key (never committed); the agent must not
synthesize it.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the re-seal lives at `experiments/acg-quorum/signed-cross-plane-corroboration.mjs` (+
`-receipt.json` + `-selftest.mjs`) with the signing helper at `reviewer-workstation/sign-release-quorum.mjs`; the
gate is `acg-signed-cross-plane-corroboration`. To re-sign a new commit's quorum, refresh the [[LBA-REQ-088]]
attestation, then the reviewer re-runs the signing helper over the new quorum. Tightening `verify-composite-release`
to REQUIRE crossPlane (which rejects the shipped single-plane composite) is operator-gated. Authored under the
singular-requirement directive (one `shall`).

## TestID

[[T-089]]

## CodeRef

reviewer-workstation/sign-release-quorum.mjs; reviewer-workstation/render-quorum.sh; reviewer-workstation/verify-quorum-signoff.mjs; reviewer-workstation/verify-quorum-signoff.selftest.mjs; experiments/acg-quorum/signed-cross-plane-corroboration.mjs; experiments/acg-quorum/signed-cross-plane-corroboration.selftest.mjs; experiments/acg-quorum/signed-cross-plane-corroboration-receipt.json; experiments/acg-reviewer/sign-off.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
