# LBA-REQ-090: Genuine cross-plane composite release decision (the fuller 1.0.0 re-seal)

## Status

Proven

## Area

Assurance / corroboration grid ([[ADR-0072]] -- the fuller 1.0.0 re-seal: the composite decision now cross-plane)

## Statement

The system shall re-seal the 1.0.0 composite release decision over the genuine cross-plane quorum --
binding the crossPlane machine corroboration ([[LBA-REQ-089]]) to a signed human visual PASS of the byte-reproducible
candidate over one net-staged candidate -- so a fail-closed gate blocks the composite unless its machine quorum is
genuinely cross-plane, both gates carry verified enrolled sign-offs, and all bind to one candidate.

## Rationale

[[LBA-REQ-089]] re-sealed the MACHINE corroboration (crossPlane quorum + enrolled sign-off), but the
shipped 1.0.0 COMPOSITE release decision ([[ADR-0051]] -- the capstone binding the machine gate to the human visual
gate over one net-staged candidate) still stood on the single-plane quorum. The extension runtime (src/out/media +
every contributed command/activation) is byte-identical from the originally-reviewed 1.0.0 (1054b07) through the
crossPlane quorum commit (2a0352c); only the byte-repro build tooling + governance changed. So the reviewer's
original genuine visual review (run-1785842247349) re-binds to the byte-reproducible ([[ADR-0067]]), cross-plane
corroborated candidate -- a genuine re-bind of the same reviewed runtime, not a different extension.

## Acceptance Criteria

- `reviewer-workstation/sign-visual-verdict.mjs` lets the reviewer sign a reviewer-verdict@1 over a staged
  candidate target with their LOCAL Ed25519 key (deterministic, offline; replaces the net-drive ceremony).
- `reviewer-workstation/composite-release-decision-receipt.json` (collapsed to the crossPlane re-seal, [[ADR-0073]])
  is assembled via the REUSED composite verifier from the MACHINE gate (crossPlane quorum + enrolled machine
  sign-off), the HUMAN gate (a signed WINDOWS_VM visual PASS of vsix `2ec7bd31` @ `2a0352c`), and the genuine WIN
  net-staged frame -- all five bindings hold, the quorum is crossPlane, both gates signed by the enrolled sign-off identity (maintainer role).
- `crossplane-composite-reseal.selftest.mjs` proves the committed crossPlane composite validates as a proven
  composite decision AND its quorum is crossPlane, while the shipped single-plane composite is the defect it
  corrects (gate `acg-crossplane-composite-reseal`).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the genuine composite lives at `reviewer-workstation/composite-release-decision-receipt.json`
(collapsed to the crossPlane re-seal, [[ADR-0073]]) with the signer at `reviewer-workstation/sign-visual-verdict.mjs`
and the selftest at `crossplane-composite-reseal.selftest.mjs`; the gate is `acg-crossplane-composite-reseal`. The
crossPlane composite REPLACED the shipped single-plane composite (the old seal is in git history), and
`verify-composite-release` now REQUIRES crossPlane -- a single-plane composite (the 1.0.0 defect) is rejected
fail-closed. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-090]]

## CodeRef

reviewer-workstation/sign-visual-verdict.mjs; reviewer-workstation/composite-release-decision-receipt.json; reviewer-workstation/crossplane-composite-reseal.selftest.mjs; reviewer-workstation/composite-release-decision.mjs; tools/release-governance/verify-composite-release.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
