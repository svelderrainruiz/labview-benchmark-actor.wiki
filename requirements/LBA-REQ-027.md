# LBA-REQ-027: Reviewer station + human sign-off

## Status

Proven

## Area

Assurance / human-in-the-loop ([[ADR-0018]])

## Statement

The system shall block a corroborated release from publishing until a recorded
human sign-off accompanies the machine quorum verdict.

## Rationale

Machine corroboration establishes reproducibility, but a human still judges
whether the result looks correct; requiring a recorded sign-off alongside the quorum keeps
that judgment explicit and un-skippable.

## Acceptance Criteria

- The human visual gate runs on either the Windows reviewer VM or a zero-install Linux
  browser codespace (reviewer's choice).
- A release publishes only when the machine quorum passes and the signed human sign-off is
  recorded; the sign-off does not substitute for the quorum.
- Single reviewer now; architected for a multi-reviewer human quorum later.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0018]]). DELIVERED as
`experiments/acg-reviewer/sign-off.mjs` -- an Ed25519 human sign-off (from either station) that
blocks publish until a recorded, enrolled, approving sign-off accompanies the exact passing
machine-quorum verdict (the sign-off never substitutes for the quorum; multi-reviewer-ready via
`minReviewers`); self-test 10/10, gated by `acg-reviewer-sign-off`. The real corroborated release
is shown BLOCKED pending sign-off (`acg-reviewer-release-decision`); recording a real sign-off is
the reviewer's judgement step. Authored under the `repo-standards-review` singular-requirement
directive (one `shall`).

## TestID

[[T-027]]

## CodeRef

experiments/acg-reviewer/sign-off.mjs; experiments/acg-reviewer/sign-off.selftest.mjs; experiments/acg-reviewer/release-decision-proof.mjs; experiments/acg-reviewer/release-decision-receipt.json; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0018-reviewer-station.md; experiments/windows-docker-container/reviewer-offline-gate-core.selftest.mjs; experiments/windows-docker-container/verify-reviewer-offline-gate.mjs

## RTM Status

Proven
