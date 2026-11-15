# LBA-REQ-097: Experiment lifecycle and local continuous KPI

## Governed requirement

- **Requirement:** The system shall classify every experiment lifecycle and continuously verify before verdict that prohibited experiments do not reach production and the local CHANGELOG/system-version/test/gate/correspondence/package KPI is current, so prototypes cannot silently become active implementations.
- **Rationale:** Historical and exploratory directories outlive their learning; without lifecycle and production boundaries they can be reused accidentally, while end-loaded release checks allow incremental documentation drift.
- **Fit criterion:** RTM paths govern active experiments; an override manifest classifies the remainder; a pure verifier rejects gaps/references; quick/full local KPI scripts retain machine receipts and AGENTS states numeric targets.
- **Verification:** `test/experiment-governance.mjs` plus `experiment-lifecycle-local-kpi` prove full inventory, prohibited-reference rejection, superseded replacement, KPI wiring, and agent guidance.

## Specification

- Status: Proven
- Area: Configuration management / assurance / operation ([[ADR-0080]])
- Statement: The system shall classify every experiment lifecycle and continuously verify before verdict that
  prohibited experiments do not reach production and the local CHANGELOG/system-version/test/gate/correspondence/
  package KPI is current, so prototypes cannot silently become active implementations.
- Rationale: Experiments can remain after an implementation supersedes them. Explicit lifecycle, production boundary,
  and continuous local checks prevent stale prototypes from becoming release dependencies.
- Acceptance Criteria:
  - Every immediate experiment directory is directly referenced by the RTM or has an explicit lifecycle override.
  - Overrides name an owner and requirements; prototypes/non-active experiments prohibit production use; superseded
    entries name an existing replacement.
  - Production source, workflows, scripts, reviewer tooling, task tooling, and package metadata do not reference a
    prohibited or evidence-only experiment.
  - Quick local CI checks CHANGELOG/system version, experiment lifecycle, release-risk, traceability, and report
    currency during incremental work.
  - Full local CI requires a clean worktree, runs tests/gates/correspondence, packages twice byte-identically, and
    retains a KPI receipt before verdict. That receipt binds the exact source commit and VSIX hash/size and carries
    explicit coverage, gate, and correspondence counters.
  - Generated AGENTS states numeric targets and distinguishes local KPI PASS from release readiness.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0080]]
- **Tests:** [[T-097]]
- **RTM statement:** The system shall classify every experiment lifecycle and continuously verify before verdict that prohibited experiments do not reach production and the local CHANGELOG/system-version/test/gate/correspondence/package KPI is current, so prototypes cannot silently become active implementations.
- **Code references:**
  - [experiments/governance-overrides.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/governance-overrides.json)
  - [experiments/experiment-governance.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/experiment-governance.mjs)
  - [test/experiment-governance.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/experiment-governance.mjs)
  - [test/branch-coverage.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/branch-coverage.mjs)
  - [coverage-thresholds.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/coverage-thresholds.json)
  - [scripts/coverage.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/coverage.mjs)
  - [scripts/local-kpi-core.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/local-kpi-core.mjs)
  - [scripts/local-continuous-kpi.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/local-continuous-kpi.mjs)
  - [test/local-kpi-core.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/local-kpi-core.mjs)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [.gitignore](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.gitignore)
  - [extension-agents/AGENTS.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-agents/AGENTS.md)
  - [extension-tasks/human-task-runner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/human-task-runner.mjs)
  - [release-risk-baseline.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/release-risk-baseline.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0080]]

### RTM notes

[[ADR-0080]]: every immediate experiments directory is RTM-governed or explicitly classified with owner/requirement/production boundary. Prototype/superseded/retired/evidence-only production references fail; superseded entries require a resolvable replacement. npm run ci:local:quick continuously checks version+CHANGELOG/lifecycle/risk/traceability/report currency. Clean-worktree npm run ci:local binds the exact commit and VSIX hash/size, adds >=95% line/statement/branch and >=96% function coverage, 203 gates, 178 correspondences, and two identical VSIX builds, retaining .lba/local-ci/latest.json. AGENTS distinguishes a candidate-scoped human visual PASS from later release authorization.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
