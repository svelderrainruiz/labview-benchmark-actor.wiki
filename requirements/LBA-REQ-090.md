# LBA-REQ-090: Genuine cross-plane composite release decision (the fuller 1.0.0 re-seal)

## Governed requirement

- **Requirement:** The system shall re-seal the 1.0.0 composite release decision over the genuine cross-plane quorum -- binding the crossPlane machine corroboration ([[LBA-REQ-089]]) to a signed human visual PASS of the byte-reproducible candidate over one net-staged candidate -- so a fail-closed gate blocks the composite unless its machine quorum is genuinely cross-plane, both gates carry verified enrolled sign-offs, and all bind to one candidate.
- **Rationale:** [[LBA-REQ-089]] re-sealed the MACHINE corroboration, but the shipped 1.0.0 COMPOSITE decision ([[ADR-0051]], the capstone binding the machine gate to the human visual gate over one net-staged candidate) still stood on the single-plane quorum. The extension runtime (src/out/media) is byte-identical from the originally-reviewed 1.0.0 (1054b07) through the quorum commit (2a0352c), so the reviewer's original genuine review re-binds to the byte-reproducible, cross-plane candidate.
- **Fit criterion:** `reviewer-workstation/sign-visual-verdict.mjs` (deterministic offline visual-verdict signer). The genuine composite `reviewer-workstation/composite-release-decision-receipt.json` (collapsed to the crossPlane re-seal, [[ADR-0073]]) is assembled via the REUSED composite verifier from the crossPlane quorum ([[LBA-REQ-088]]) + the enrolled machine sign-off ([[LBA-REQ-089]]) + a signed WINDOWS_VM visual PASS (vsix 2ec7bd31 @ 2a0352c) + the genuine WIN staging -- all 5 bindings hold, quorum crossPlane, both gates signed by reviewer@vi-tech.nl. verify-composite-release now REQUIRES crossPlane.
- **Verification:** `node reviewer-workstation/crossplane-composite-reseal.selftest.mjs` (the committed crossPlane composite validates as proven + its quorum is crossPlane; verify-composite-release clears it + rejects a single-plane variant) gated by `acg-crossplane-composite-reseal`.

## Specification

- Status: Proven
- Area: Assurance / corroboration grid ([[ADR-0072]] -- the fuller 1.0.0 re-seal: the composite decision now cross-plane)
- Statement: The system shall re-seal the 1.0.0 composite release decision over the genuine cross-plane quorum --
  binding the crossPlane machine corroboration ([[LBA-REQ-089]]) to a signed human visual PASS of the byte-reproducible
  candidate over one net-staged candidate -- so a fail-closed gate blocks the composite unless its machine quorum is
  genuinely cross-plane, both gates carry verified enrolled sign-offs, and all bind to one candidate.
- Rationale: [[LBA-REQ-089]] re-sealed the MACHINE corroboration (crossPlane quorum + enrolled sign-off), but the
  shipped 1.0.0 COMPOSITE release decision ([[ADR-0051]] -- the capstone binding the machine gate to the human visual
  gate over one net-staged candidate) still stood on the single-plane quorum. The extension runtime (src/out/media +
  every contributed command/activation) is byte-identical from the originally-reviewed 1.0.0 (1054b07) through the
  crossPlane quorum commit (2a0352c); only the byte-repro build tooling + governance changed. So the reviewer's
  original genuine visual review (run-1785842247349) re-binds to the byte-reproducible ([[ADR-0067]]), cross-plane
  corroborated candidate -- a genuine re-bind of the same reviewed runtime, not a different extension.
- Acceptance Criteria:
  - `reviewer-workstation/sign-visual-verdict.mjs` lets the reviewer sign a reviewer-verdict@1 over a staged
    candidate target with their LOCAL Ed25519 key (deterministic, offline; replaces the net-drive ceremony).
  - `reviewer-workstation/composite-release-decision-receipt.json` (collapsed to the crossPlane re-seal, [[ADR-0073]])
    is assembled via the REUSED composite verifier from the MACHINE gate (crossPlane quorum + enrolled machine
    sign-off), the HUMAN gate (a signed WINDOWS_VM visual PASS of vsix `2ec7bd31` @ `2a0352c`), and the genuine WIN
    net-staged frame -- all five bindings hold, the quorum is crossPlane, both gates signed by enrolled reviewer@vi-tech.nl.
  - `crossplane-composite-reseal.selftest.mjs` proves the committed crossPlane composite validates as a proven
    composite decision AND its quorum is crossPlane, while the shipped single-plane composite is the defect it
    corrects (gate `acg-crossplane-composite-reseal`).
- Change Guidance: the genuine composite lives at `reviewer-workstation/composite-release-decision-receipt.json`
  (collapsed to the crossPlane re-seal, [[ADR-0073]]) with the signer at `reviewer-workstation/sign-visual-verdict.mjs`
  and the selftest at `crossplane-composite-reseal.selftest.mjs`; the gate is `acg-crossplane-composite-reseal`. The
  crossPlane composite REPLACED the shipped single-plane composite (the old seal is in git history), and
  `verify-composite-release` now REQUIRES crossPlane -- a single-plane composite (the 1.0.0 defect) is rejected
  fail-closed. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0072]]
- **Tests:** [[T-090]]
- **RTM statement:** The system shall re-seal the 1.0.0 composite release decision over the genuine cross-plane quorum -- binding the crossPlane machine corroboration ([[LBA-REQ-089]]) to a signed human visual PASS of the byte-reproducible candidate over one net-staged candidate -- so a fail-closed gate blocks the composite unless its machine quorum is genuinely cross-plane, both gates carry verified enrolled sign-offs, and all bind to one candidate.
- **Code references:**
  - [reviewer-workstation/sign-visual-verdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/sign-visual-verdict.mjs)
  - [reviewer-workstation/composite-release-decision-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision-receipt.json)
  - [reviewer-workstation/crossplane-composite-reseal.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/crossplane-composite-reseal.selftest.mjs)
  - [reviewer-workstation/composite-release-decision.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision.mjs)
  - [tools/release-governance/verify-composite-release.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/verify-composite-release.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0072]] genuine cross-plane composite release decision = the fuller 1.0.0 re-seal. [[LBA-REQ-089]] re-sealed the MACHINE corroboration but the shipped 1.0.0 COMPOSITE decision ([[ADR-0051]] capstone: machine gate + human visual gate over one net-staged candidate) still stood on the single-plane quorum. The extension runtime (src/out/media + contributed commands/activation) is BYTE-IDENTICAL from the originally-reviewed 1.0.0 (1054b07) through the crossPlane quorum commit (2a0352c) -- only byte-repro build tooling + governance changed -- so the reviewer's original genuine visual review (run-1785842247349) re-binds to the byte-reproducible ([[ADR-0067]]) cross-plane candidate. sign-visual-verdict.mjs = deterministic offline visual-verdict signer (reviewer signs a reviewer-verdict@1 with their LOCAL key). composite-release-decision-crossplane-receipt.json assembled via the REUSED composite verifier from the crossPlane quorum ([[LBA-REQ-088]]) + the enrolled machine sign-off ([[LBA-REQ-089]]) + a signed WINDOWS_VM visual PASS (vsix 2ec7bd31f7f6 @ 2a0352c) + the genuine WIN net-staged frame -- all 5 bindings hold (machinePublish/visualPublish/stagedOverNet/visualTargetBound/machineConsensusBound), quorum crossPlane, both gates signed by enrolled reviewer@vi-tech.nl (operator-authorized 'sign it'). crossplane-composite-reseal.selftest.mjs 5/5 proves the committed crossPlane composite validates as proven + its quorum is crossPlane + verify-composite-release clears it while rejecting a single-plane variant; gate acg-crossplane-composite-reseal. COLLAPSED ([[ADR-0073]]): the crossPlane composite REPLACED composite-release-decision-receipt.json (old single-plane seal in git history) + verify-composite-release now REQUIRES crossPlane, so a single-plane composite (the 1.0.0 defect) is rejected fail-closed.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
