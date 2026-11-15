# LBA-REQ-088: Durable genuine cross-plane corroboration attestation (capture the live two-plane proof as a committed receipt)

## Governed requirement

- **Requirement:** The system shall capture the genuine cross-plane corroboration -- a real linux-plane witness and a real windows-plane witness produced in CI ([[LBA-REQ-087]]) -- as a committed, tamper-evident attestation that re-derives its os-plane quorum offline, so a fail-closed gate blocks any durable claim of two-plane corroboration unless both planes genuinely agree and a single-plane witness set (the 1.0.0 defect) fails closed.
- **Rationale:** [[ADR-0069]] proves genuine cross-plane corroboration LIVE, but that proof is ephemeral (only inside a workflow run) -- nothing committed consumed a genuine windows-plane witness, so the ACG's committed evidence still had only the honest single-plane negative ([[ADR-0068]]) and the shipped 1.0.0 quorum (a LINUX witness + a VMware-Ubuntu witness -- both the linux plane) stayed a flagged defect. The [[ADR-0069]] workflow (push: develop) produced a real os:linux + os:windows witness at one develop commit -- capturable durably.
- **Fit criterion:** `experiments/acg-quorum/cross-plane-attestation.mjs` (schema cross-plane-corroboration-attestation@1) embeds the two GENUINE CI witnesses + their run provenance, re-derives the os-plane quorum (compare-witnesses.mjs), and is corroborated only when it PASSES + spans both os-planes (crossPlane); a canonical digest makes it tamper-evident. The committed receipt captures ubuntu-latest + windows-latest at 2a0352c (run 30923501292). The HUMAN sign-off is deliberately not synthesized (the reviewer's local key).
- **Verification:** `node experiments/acg-quorum/cross-plane-attestation.selftest.mjs` (the committed attestation validates; a single-plane set -- the 1.0.0 defect -- + a non-pass + a tampered witness/verdict/digest all fail closed) gated by `acg-cross-plane-attestation`.

## Specification

- Status: Proven
- Area: Assurance / corroboration grid ([[ADR-0070]] -- durable cross-plane corroboration attestation)
- Statement: The system shall capture the genuine cross-plane corroboration -- a real linux-plane witness and a
  real windows-plane witness produced in CI ([[LBA-REQ-087]]) -- as a committed, tamper-evident attestation that
  re-derives its os-plane quorum offline, so a fail-closed gate blocks any durable claim of two-plane corroboration
  unless both planes genuinely agree and a single-plane witness set (the 1.0.0 defect) fails closed.
- Rationale: [[ADR-0069]] proves genuine cross-plane corroboration LIVE, but that proof is ephemeral -- it exists only
  inside a workflow run. Nothing committed consumed a genuine windows-plane witness, so the ACG's committed evidence
  still carried only the honest single-plane negative ([[ADR-0068]]), and the shipped 1.0.0 quorum (a LINUX witness +
  a VMware-Ubuntu witness -- both the linux plane) stayed a flagged defect. The [[ADR-0069]] workflow, on its
  push:[develop] trigger, produced a real os:linux witness (ubuntu-latest) and a real os:windows witness
  (windows-latest) at one develop commit -- capturable durably.
- Acceptance Criteria:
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
- Change Guidance: the attestation lives at `experiments/acg-quorum/cross-plane-attestation.mjs` (+
  `cross-plane-attestation-receipt.json` + `cross-plane-attestation.selftest.mjs`); the gate is
  `acg-cross-plane-attestation`. To refresh it, re-run the acg-cross-plane-corroboration workflow on the target
  commit, download the witness-ubuntu-latest + witness-windows-latest artifacts, and rebuild the receipt. Completing
  the composite release decision over this quorum (the human sign-off) remains the reviewer's local-key act.
  Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0070]]
- **Tests:** [[T-088]]
- **RTM statement:** The system shall capture the genuine cross-plane corroboration -- a real linux-plane witness and a real windows-plane witness produced in CI -- as a committed, tamper-evident attestation that re-derives its os-plane quorum offline, so a fail-closed gate blocks any durable claim of two-plane corroboration unless both planes genuinely agree and a single-plane set fails closed.
- **Code references:**
  - [experiments/acg-quorum/cross-plane-attestation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/cross-plane-attestation.mjs)
  - [experiments/acg-quorum/cross-plane-attestation.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/cross-plane-attestation.selftest.mjs)
  - [experiments/acg-quorum/cross-plane-attestation-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/cross-plane-attestation-receipt.json)
  - [experiments/acg-quorum/compare-witnesses.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/compare-witnesses.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0070]] durable cross-plane attestation: [[ADR-0069]] proves genuine cross-plane corroboration LIVE but the proof is ephemeral (only inside a workflow run) -- nothing committed consumed a genuine windows-plane witness, so the ACG committed evidence had only the honest single-plane negative ([[ADR-0068]]) + the shipped 1.0.0 quorum (LINUX + VMware-Ubuntu = both linux) stayed a flagged defect. The [[ADR-0069]] workflow (push: develop) produced a real os:linux (ubuntu-latest) + os:windows (windows-latest) witness at one develop commit. cross-plane-attestation.mjs (schema cross-plane-corroboration-attestation@1) embeds the two GENUINE CI witnesses + their run provenance (workflow, runId 30923501292, commit 2a0352c), re-derives the os-plane quorum (compare-witnesses.mjs), and is CROSS-PLANE CORROBORATED only when the quorum PASSES + spans both os-planes (crossPlane); a recursive canonical digest makes it tamper-evident. cross-plane-attestation.selftest.mjs (7/7) proves the committed attestation validates while a single-plane set (the 1.0.0 defect: two linux witnesses), a non-pass verdict, a tampered witness, a forged verdict, + a tampered digest all fail closed; gate acg-cross-plane-attestation. The HUMAN half (an enrolled Ed25519 sign-off over the quorum + a signed visual verdict, [[LBA-REQ-070]]) is deliberately NOT synthesized -- it stays the reviewer's local-key act; the shipped witnesses-1.0.0/* + composite-release-decision-receipt.json are left frozen (operator-gated).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
