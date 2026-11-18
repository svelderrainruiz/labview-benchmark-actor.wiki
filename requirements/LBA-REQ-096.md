# LBA-REQ-096: Standards scorecard release-risk overlay

## Governed requirement

- **Requirement:** The generated agent contract shall preserve the exact standards-workbench score and conservatively overlay every `-` Missing Proof cell with evidence-counted candidate risk and artifact-dependent forward actions, so a static PASS cannot be mistaken for release readiness.
- **Rationale:** repo-standards-review correctly found the repository artifacts mature, but its six `-` cells did not represent human, hosted, cross-plane, immutable-release, Marketplace, or experiment-lifecycle proof.
- **Fit criterion:** `standards-score-baseline.json` and `release-risk-baseline.json` retain both score layers; a pure evaluator derives 12/28 BLOCKED, requires committed artifacts for present proof, and fails on drift; Governance Review and AGENTS expose all six risks/actions.
- **Verification:** `test/release-risk.mjs` plus `standards-release-risk-baseline` prove score derivation, artifact resolution, gate completeness, exact workbench identity, AGENTS awareness, and receipt wiring.

## Specification

- Status: Proven
- Area: Assurance / operation / release ([[ADR-0079]])
- Statement: The generated agent contract shall preserve the exact standards-workbench score and conservatively
  overlay every `-` Missing Proof cell with evidence-counted candidate risk and artifact-dependent forward actions,
  so a static PASS cannot be mistaken for release readiness.
- Rationale: The pinned repo-standards-review workbench (v0.10.0; re-certified under [[ADR-0087]]) correctly reports static repository maturity as 25/25
  with six PASS gates, but it does not model the exact candidate's human, hosted, cross-plane, canonical-release, and
  Marketplace-closeout proofs.
- Acceptance Criteria:
  - The raw workbench version, commit, image digest, score schema, five maturity values, six statuses/confidences, and
    `-` Missing Proof values remain identifiable.
  - A separate baseline covers coverage, CM, requirements, architecture, documentation, and DoD with explicit present
    and missing proof items, residual risk, and a detailed next action.
  - Completion is derived as present/all proof items with no hidden weights; every present proof resolves to committed
    artifacts and invalid, incomplete, or success-shaped missing rows fail closed.
  - Governance Review prints the release score and all six action rows into the indexed receipt.
  - Generated AGENTS explains the static-score boundary and requires exact-version artifacts before closing a risk.
  - Release Candidate Check returns nonzero while the overlay status is BLOCKED.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0079]], [[ADR-0087]]
- **Tests:** [[T-096]]
- **RTM statement:** The generated agent contract shall preserve the exact standards-workbench score and conservatively overlay every dash Missing Proof cell with evidence-counted candidate risk and artifact-dependent forward actions, so a static PASS cannot be mistaken for release readiness.
- **Code references:**
  - [standards-score-baseline.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/standards-score-baseline.json)
  - [release-risk-baseline.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/release-risk-baseline.json)
  - [release-components.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/release-components.json)
  - [extension-tasks/release-risk.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/release-risk.mjs)
  - [extension-tasks/human-task-runner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/human-task-runner.mjs)
  - [extension-agents/AGENTS.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-agents/AGENTS.md)
  - [test/release-risk.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/release-risk.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0079]]

### RTM notes

[[ADR-0079]] preserves the pinned repo-standards-review commit/image (v0.10.0; re-certified under [[ADR-0087]]), score schema 1.3.0, five 5/5 maturity areas, all six PASS status/confidence values, and the raw dash Missing Proof cells. A separate no-hidden-weight overlay counts 12/28 artifact-resolved release proofs (42.9%, BLOCKED), supplies residual risk and exact next action for coverage/CM/REQ/ARCH/DOC/DoD, fails closed on status/artifact/static-score/source drift, prints through the indexed Governance Review receipt, and directs the generated AGENT to close proof only from exact-version artifacts.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
