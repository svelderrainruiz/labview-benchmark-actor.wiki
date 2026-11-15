# LBA-REQ-030: Pull requests target develop

## Governed requirement

- **Requirement:** The system shall require every non-release pull request to target the develop integration branch.
- **Rationale:** GitFlow makes develop the integration branch ([[ADR-0010]]), but stale main-based pull requests (#211 / #215 / #217) dumped integration content onto the release branch because no rule stated where feature work targets; codifying the base-branch rule prevents that class of error ([[ADR-0021]]).
- **Fit criterion:** Every non-release pull request targets develop; main receives only release/hotfix merges via a no-fast-forward merge; a pull request found on the wrong base is re-targeted or closed rather than merged.
- **Verification:** The base-branch guard (`experiments/acg-governance/pr-base-branch-guard.mjs`, self-test 11/11) blocks any non-release head targeting main (develop and feature/authoring included), and the `.github/workflows/pr-base-branch-guard.yml` workflow enforces it on PRs targeting main; gated by `acg-governance-pr-base-branch` and `acg-governance-pr-base-branch-workflow-wired`.

## Specification

- Status: Proven
- Area: Configuration management / branch governance ([[ADR-0021]], refines [[ADR-0010]])
- Statement: The system shall require every non-release pull request to target the develop
  integration branch.
- Rationale: GitFlow makes develop the integration branch ([[ADR-0010]]), but stale main-based
  pull requests (#211 / #215 / #217) dumped integration content onto the release branch
  because no rule stated where feature work targets.
- Acceptance Criteria:
  - Every non-release pull request targets develop.
  - Main receives only release/hotfix merges via a no-fast-forward merge.
  - A pull request found on the wrong base is re-targeted or closed rather than merged.
- Change Guidance: Refines [[ADR-0010]] ([[ADR-0021]]). DELIVERED as the base-branch guard
  `experiments/acg-governance/pr-base-branch-guard.mjs` (blocks any non-release head targeting
  main -- develop and feature/authoring included; only release/* and hotfix/* target main;
  self-test 11/11) enforced on pull requests by `.github/workflows/pr-base-branch-guard.yml`,
  gated by `acg-governance-pr-base-branch` + `acg-governance-pr-base-branch-workflow-wired`.
  Authored under the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0021]]
- **Tests:** [[T-030]]
- **RTM statement:** The system shall require every non-release pull request to target the develop integration branch.
- **Code references:**
  - [experiments/acg-governance/pr-base-branch-guard.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-governance/pr-base-branch-guard.mjs)
  - [experiments/acg-governance/pr-base-branch-guard.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-governance/pr-base-branch-guard.selftest.mjs)
  - [.github/workflows/pr-base-branch-guard.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/pr-base-branch-guard.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0021]]

### RTM notes

Refines [[ADR-0010]] ([[ADR-0021]]): every non-release PR targets develop; main takes only release/* and hotfix/* via --no-ff (never develop directly); wrong-base PR re-targeted or closed. Codifies the #211/#215/#217 stale-PR fix. DELIVERED: pr-base-branch-guard.mjs evaluateBasePolicy(base,head) blocks any non-release head targeting main (develop and feature/authoring included); .github/workflows/pr-base-branch-guard.yml runs it on PRs targeting main (fail-closed red check). Self-test 11/11 gated by acg-governance-pr-base-branch; workflow wiring gated by acg-governance-pr-base-branch-workflow-wired.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
