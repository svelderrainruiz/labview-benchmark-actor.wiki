# LBA-REQ-024: Corroboration quorum + graded confidence

## Status

Proven

## Area

Assurance / release corroboration ([[ADR-0015]])

## Statement

The system shall pass the release corroboration quorum only when a majority
of participating witnesses agree on their applicable OS-independent anchors and the
graded anchor-agreement fraction meets the configured threshold.

## Rationale

A single witness is an unwitnessed point of trust. Grading agreement across a
majority of heterogeneous witnesses tolerates one outage while still requiring genuine
cross-environment corroboration.

## Acceptance Criteria

- The verdict is the fraction `matched / applicable` anchor dimensions under the tiered
  model (OS-independent anchors across all witnesses; Linux-only across the Linux subset).
- It passes on a >=2-of-3 majority meeting the threshold.
- A sub-majority or below-threshold result blocks the release and opens a divergence
  issue naming the dissenting witness and anchor.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0015]]). DELIVERED as
`experiments/acg-quorum/compare-witnesses.mjs` (self-test 7/7), gated by
`acg-quorum-compare-witnesses`, with the fail-closed witness-bundle assembler
`experiments/acg-quorum/assemble-witness.mjs` (self-test 9/9, gated by
`acg-quorum-assemble-witness`) composing each witness's gate/render/capability
receipts into the bundle the quorum ingests. LIVE-corroborated by a real {CODESPACE (noble),
LINUX host} grid whose committed bundles + `corroboration-receipt.json` are re-derived tamper-
evidently by `acg-quorum-live-corroboration` (verdict pass; the Ubuntu-codename divergence is
graded, not fatal). Authored under the `repo-standards-review`
singular-requirement directive (one `shall`).

## TestID

[[T-024]]

## CodeRef

experiments/acg-quorum/compare-witnesses.mjs; experiments/acg-quorum/compare-witnesses.selftest.mjs; experiments/acg-quorum/assemble-witness.mjs; experiments/acg-quorum/assemble-witness.selftest.mjs; experiments/verify-local-gates.mjs; experiments/acg-quorum/witnesses/codespace.bundle.json; experiments/acg-quorum/witnesses/host-linux.bundle.json; experiments/acg-quorum/corroboration-receipt.json; playwright/screenshot-receipt-CODESPACE.json; docs/architecture/adr/ADR-0015-corroboration-quorum-confidence.md

## RTM Status

Proven
