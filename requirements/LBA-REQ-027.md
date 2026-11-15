# LBA-REQ-027: Reviewer station + human sign-off

## Governed requirement

- **Requirement:** The system shall block a corroborated release from publishing until a recorded human sign-off accompanies the machine quorum verdict.
- **Rationale:** Machine corroboration establishes reproducibility, but a human still judges whether the result looks correct; requiring a recorded sign-off alongside the quorum keeps that judgment explicit and un-skippable ([[ADR-0018]]).
- **Fit criterion:** The human visual gate runs on either the Windows reviewer VM or a zero-install Linux browser codespace; a release publishes only when the machine quorum passes and the signed human sign-off is recorded, and the sign-off does not substitute for the quorum.
- **Verification:** The sign-off gate (`experiments/acg-reviewer/sign-off.mjs`, self-test 10/10) blocks publish until a recorded, enrolled, approving Ed25519 human sign-off (from either station) accompanies the exact passing machine-quorum verdict; gated by `acg-reviewer-sign-off`, with the real corroborated release shown BLOCKED pending sign-off (`acg-reviewer-release-decision`).

## Specification

- Status: Proven
- Area: Assurance / human-in-the-loop ([[ADR-0018]])
- Statement: The system shall block a corroborated release from publishing until a recorded
  human sign-off accompanies the machine quorum verdict.
- Rationale: Machine corroboration establishes reproducibility, but a human still judges
  whether the result looks correct; requiring a recorded sign-off alongside the quorum keeps
  that judgment explicit and un-skippable.
- Acceptance Criteria:
  - The human visual gate runs on either the Windows reviewer VM or a zero-install Linux
    browser codespace (reviewer's choice).
  - A release publishes only when the machine quorum passes and the signed human sign-off is
    recorded; the sign-off does not substitute for the quorum.
  - Single reviewer now; architected for a multi-reviewer human quorum later.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0018]]). DELIVERED as
  `experiments/acg-reviewer/sign-off.mjs` -- an Ed25519 human sign-off (from either station) that
  blocks publish until a recorded, enrolled, approving sign-off accompanies the exact passing
  machine-quorum verdict (the sign-off never substitutes for the quorum; multi-reviewer-ready via
  `minReviewers`); self-test 10/10, gated by `acg-reviewer-sign-off`. The real corroborated release
  is shown BLOCKED pending sign-off (`acg-reviewer-release-decision`); recording a real sign-off is
  the reviewer's judgement step. Authored under the `repo-standards-review` singular-requirement
  directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0018]]
- **Tests:** [[T-027]]
- **RTM statement:** The system shall block a corroborated release from publishing until a recorded human sign-off accompanies the machine quorum verdict.
- **Code references:**
  - [experiments/acg-reviewer/sign-off.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/sign-off.mjs)
  - [experiments/acg-reviewer/sign-off.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/sign-off.selftest.mjs)
  - [experiments/acg-reviewer/release-decision-proof.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/release-decision-proof.mjs)
  - [experiments/acg-reviewer/release-decision-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/release-decision-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0018]]
  - [experiments/windows-docker-container/reviewer-offline-gate-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/reviewer-offline-gate-core.selftest.mjs)
  - [experiments/windows-docker-container/verify-reviewer-offline-gate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-reviewer-offline-gate.mjs)

### RTM notes

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0018]]): dual reviewer station (Windows VM or Linux browser codespace); signed human sign-off is a separate gate on top of the machine quorum (both required); single reviewer now, multi-reviewer later. DELIVERED: sign-off.mjs = an Ed25519 human sign-off (either station) that gateReleasePublish requires -- publish ONLY when the machine quorum passes AND >= minReviewers distinct enrolled approving sign-offs accompany the exact verdict; blocks on missing/un-enrolled/reject/replayed/tampered sign-off or a failing quorum (sign-off never substitutes for the quorum). Self-test 10/10 gated by acg-reviewer-sign-off. LIVE: the real corroborated {codespace,host} release is BLOCKED pending human sign-off (publish:false, quorumPass:true; release-decision-receipt.json), re-derived by acg-reviewer-release-decision. A real sign-off is the reviewer's judgement step, not fabricated.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
