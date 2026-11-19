# LBA-REQ-096: Standards scorecard release-risk overlay

## Status

Proven

## Area

Assurance / operation / release ([[ADR-0079]])

## Statement

The generated agent contract shall preserve the exact standards-workbench score and conservatively
overlay every `-` Missing Proof cell with evidence-counted candidate risk and artifact-dependent forward actions,
so a static PASS cannot be mistaken for release readiness.

## Rationale

The pinned repo-standards-review workbench (v0.12.0; re-certified under [[ADR-0087]]) correctly reports static repository maturity as 25/25
with six PASS gates, but it does not model the exact candidate's human, hosted, cross-plane, canonical-release, and
Marketplace-closeout proofs.

## Acceptance Criteria

- The raw workbench version, commit, image digest, score schema, five maturity values, six statuses/confidences, and
  `-` Missing Proof values remain identifiable.
- A separate baseline covers coverage, CM, requirements, architecture, documentation, and DoD with explicit present
  and missing proof items, residual risk, and a detailed next action.
- Completion is derived as present/all proof items with no hidden weights; every present proof resolves to committed
  artifacts and invalid, incomplete, or success-shaped missing rows fail closed.
- Governance Review prints the release score and all six action rows into the indexed receipt.
- Generated AGENTS explains the static-score boundary and requires exact-version artifacts before closing a risk.
- Release Candidate Check returns nonzero while the overlay status is BLOCKED.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-096]]

## CodeRef

standards-score-baseline.json; release-risk-baseline.json; release-components.json; extension-tasks/release-risk.mjs; extension-tasks/human-task-runner.mjs; extension-agents/AGENTS.md; test/release-risk.mjs; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0079-standards-release-risk-overlay.md

## RTM Status

Proven
