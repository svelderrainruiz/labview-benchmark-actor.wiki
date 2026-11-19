# LBA-REQ-097: Experiment lifecycle and local continuous KPI

## Status

Proven

## Area

Configuration management / assurance / operation ([[ADR-0080]])

## Statement

The system shall classify every experiment lifecycle and continuously verify before verdict that
prohibited experiments do not reach production and the local CHANGELOG/system-version/test/gate/correspondence/
package KPI is current, so prototypes cannot silently become active implementations.

## Rationale

Experiments can remain after an implementation supersedes them. Explicit lifecycle, production boundary,
and continuous local checks prevent stale prototypes from becoming release dependencies.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-097]]

## CodeRef

experiments/governance-overrides.json; experiments/experiment-governance.mjs; test/experiment-governance.mjs; test/branch-coverage.mjs; coverage-thresholds.json; scripts/coverage.mjs; scripts/local-kpi-core.mjs; scripts/local-continuous-kpi.mjs; test/local-kpi-core.mjs; package.json; .gitignore; extension-agents/AGENTS.md; extension-tasks/human-task-runner.mjs; release-risk-baseline.json; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0080-experiment-lifecycle-local-kpi.md

## RTM Status

Proven
