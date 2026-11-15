# LBA-REQ-024: Corroboration quorum + graded confidence

## Governed requirement

- **Requirement:** The system shall pass the release corroboration quorum only when a majority of participating witnesses agree on their applicable OS-independent anchors and the graded anchor-agreement fraction meets the configured threshold.
- **Rationale:** A single witness is an unwitnessed point of trust; grading agreement across a majority of heterogeneous witnesses tolerates one outage while still requiring genuine cross-environment corroboration ([[ADR-0015]]).
- **Fit criterion:** The quorum verdict is the fraction `matched / applicable` anchor dimensions under the tiered model; it passes on a >=2-of-3 majority meeting the threshold, and a sub-majority or below-threshold result blocks the release and opens a divergence issue naming the dissenting witness and anchor.
- **Verification:** Run `node experiments/acg-quorum/compare-witnesses.selftest.mjs` (7/7) and `node experiments/acg-quorum/assemble-witness.selftest.mjs` (9/9); the tiered-anchor graded-majority compare and the fail-closed witness-bundle assembler that feeds it are gated by `acg-quorum-compare-witnesses` and `acg-quorum-assemble-witness` in `verify-local-gates`; a real codespace+host grid corroborates in committed evidence, re-derived by `acg-quorum-live-corroboration`.

## Specification

- Status: Proven
- Area: Assurance / release corroboration ([[ADR-0015]])
- Statement: The system shall pass the release corroboration quorum only when a majority
  of participating witnesses agree on their applicable OS-independent anchors and the
  graded anchor-agreement fraction meets the configured threshold.
- Rationale: A single witness is an unwitnessed point of trust. Grading agreement across a
  majority of heterogeneous witnesses tolerates one outage while still requiring genuine
  cross-environment corroboration.
- Acceptance Criteria:
  - The verdict is the fraction `matched / applicable` anchor dimensions under the tiered
    model (OS-independent anchors across all witnesses; Linux-only across the Linux subset).
  - It passes on a >=2-of-3 majority meeting the threshold.
  - A sub-majority or below-threshold result blocks the release and opens a divergence
    issue naming the dissenting witness and anchor.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0015]]). DELIVERED as
  `experiments/acg-quorum/compare-witnesses.mjs` (self-test 7/7), gated by
  `acg-quorum-compare-witnesses`, with the fail-closed witness-bundle assembler
  `experiments/acg-quorum/assemble-witness.mjs` (self-test 9/9, gated by
  `acg-quorum-assemble-witness`) composing each witness's gate/render/capability
  receipts into the bundle the quorum ingests. LIVE-corroborated by a real {CODESPACE (noble),
  LINUX host} grid whose committed bundles + `corroboration-receipt.json` are re-derived tamper-
  evidently by `acg-quorum-live-corroboration` (verdict pass; the Ubuntu-codename divergence is
  graded, not fatal). Authored under the `repo-standards-review`
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0015]]
- **Tests:** [[T-024]]
- **RTM statement:** The system shall pass the release corroboration quorum only when a majority of participating witnesses agree on their applicable OS-independent anchors and the graded anchor-agreement fraction meets the configured threshold.
- **Code references:**
  - [experiments/acg-quorum/compare-witnesses.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/compare-witnesses.mjs)
  - [experiments/acg-quorum/compare-witnesses.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/compare-witnesses.selftest.mjs)
  - [experiments/acg-quorum/assemble-witness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/assemble-witness.mjs)
  - [experiments/acg-quorum/assemble-witness.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/assemble-witness.selftest.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [experiments/acg-quorum/witnesses/codespace.bundle.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/witnesses/codespace.bundle.json)
  - [experiments/acg-quorum/witnesses/host-linux.bundle.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/witnesses/host-linux.bundle.json)
  - [experiments/acg-quorum/corroboration-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/corroboration-receipt.json)
  - [playwright/screenshot-receipt-CODESPACE.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/playwright/screenshot-receipt-CODESPACE.json)
  - [[ADR-0015]]

### RTM notes

Corroboration quorum ([[ADR-0015]]): compare-witnesses.mjs ingests N heterogeneous witness bundles + emits a graded-majority verdict over the tiered anchor model (OS-independent anchors across all witnesses; Linux-only across the Linux subset); PASSES on a >=majority concurrence over the OS-independent anchors with distinct enrolled environments ([[ADR-0017]]) + a consensus gate verdict of pass + confidence>=threshold; FAILS CLOSED otherwise, naming each dissenting witness+anchor. Self-test 7/7 (full agreement; WIN not penalized for Linux-only anchors; one pngSha256 divergence tolerated by majority; two OS-independent divergences fail; N-of-a-kind rejected; non-pass verdict rejected; single-witness error); gated by acg-quorum-compare-witnesses in verify-local-gates. A fail-closed witness-bundle assembler (assemble-witness.mjs, self-test 9/9, gated by acg-quorum-assemble-witness) composes each witness's gate/render/capability receipts into the canonical bundle the quorum ingests and corroborates end to end. LIVE PROOF: a real noble GitHub codespace and the resolute host each built lbabus 0.13.0 from the same commit and produced byte-identical renders (seriesHash+pngSha256); their committed witness bundles corroborate (verdict=pass, confidence 0.917 -- the only graded divergence is the Ubuntu codename), re-derived tamper-evidently by acg-quorum-live-corroboration.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
