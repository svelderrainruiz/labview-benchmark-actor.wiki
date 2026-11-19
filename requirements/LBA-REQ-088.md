# LBA-REQ-088: Durable genuine cross-plane corroboration attestation (capture the live two-plane proof as a committed receipt)

## Status

Proven

## Area

Assurance / corroboration grid ([[ADR-0070]] -- durable cross-plane corroboration attestation)

## Statement

The system shall capture the genuine cross-plane corroboration -- a real linux-plane witness and a
real windows-plane witness produced in CI ([[LBA-REQ-087]]) -- as a committed, tamper-evident attestation that
re-derives its os-plane quorum offline, so a fail-closed gate blocks any durable claim of two-plane corroboration
unless both planes genuinely agree and a single-plane witness set (the 1.0.0 defect) fails closed.

## Rationale

[[ADR-0069]] proves genuine cross-plane corroboration LIVE, but that proof is ephemeral -- it exists only
inside a workflow run. Nothing committed consumed a genuine windows-plane witness, so the ACG's committed evidence
still carried only the honest single-plane negative ([[ADR-0068]]), and the shipped 1.0.0 quorum (a LINUX witness +
a VMware-Ubuntu witness -- both the linux plane) stayed a flagged defect. The [[ADR-0069]] workflow, on its
push:[develop] trigger, produced a real os:linux witness (ubuntu-latest) and a real os:windows witness
(windows-latest) at one develop commit -- capturable durably.

## Acceptance Criteria

- `experiments/acg-quorum/cross-plane-attestation.mjs` (schema `cross-plane-corroboration-attestation@1`) embeds
  the two GENUINE CI witnesses, records their provenance (workflow, run id + url, commit), re-derives the
  os-plane quorum (`compare-witnesses.mjs`), and is CROSS-PLANE CORROBORATED only when the quorum PASSES AND
  spans both os-planes (`crossPlane`); a recursive canonical digest makes it tamper-evident.
- The committed `cross-plane-attestation-receipt.json` captures the ubuntu-latest (linux) + windows-latest
  (windows) witnesses at develop `2a0352c` from run `30923501292` -- verdict pass, confidence 1, crossPlane.
- `cross-plane-attestation.selftest.mjs` proves the committed attestation validates while a single-plane set
  (the 1.0.0 defect: two linux witnesses), a non-pass verdict, a tampered witness, a forged verdict, and a
  tampered digest all fail closed (gate `acg-cross-plane-attestation`).
- The HUMAN half -- an enrolled Ed25519 sign-off over the quorum + a signed visual verdict ([[LBA-REQ-070]]) -- is
  deliberately NOT synthesized; it stays the reviewer's local-key act.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the attestation lives at `experiments/acg-quorum/cross-plane-attestation.mjs` (+
`cross-plane-attestation-receipt.json` + `cross-plane-attestation.selftest.mjs`); the gate is
`acg-cross-plane-attestation`. To refresh it, re-run the acg-cross-plane-corroboration workflow on the target
commit, download the witness-ubuntu-latest + witness-windows-latest artifacts, and rebuild the receipt. Completing
the composite release decision over this quorum (the human sign-off) remains the reviewer's local-key act.
Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-088]]

## CodeRef

experiments/acg-quorum/cross-plane-attestation.mjs; experiments/acg-quorum/cross-plane-attestation.selftest.mjs; experiments/acg-quorum/cross-plane-attestation-receipt.json; experiments/acg-quorum/compare-witnesses.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
