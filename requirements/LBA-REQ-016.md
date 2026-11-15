# LBA-REQ-016: GitFlow branch governance

## Specification

- Status: Proven
- Area: Configuration Management (extends [[LBA-REQ-008]]; [[ADR-0010]])
- Statement: The repository shall adopt **GitFlow** as its branch-governance
  doctrine — `main` as the protected production branch and `develop` as the
  integration branch, with feature/release/hotfix branch rules — so its
  configuration management passes the authoritative `repo-standards-review` CM
  gate (ISO 10007 §5, ISO/IEC/IEEE 12207) without weakening the CI-owned,
  protected-`main` release-tag publish authority.
- Acceptance Criteria:
  - The CM plan (`docs/cm/cm-plan.md`) states the GitFlow rules: feature
    branches from and back into `develop`; release branches from `develop`,
    merged to `main` and `develop`, then deleted; hotfix branches from `main`,
    merged to `main` and `develop`; SemVer tags on `main`; coverage retained on
    the tagged release path.
  - The decision is recorded in
    `docs/architecture/adr/ADR-0010-gitflow-branch-governance.md`.
  - A `develop` integration branch exists off `main`; features target `develop`
    and `main` advances only through a release (or hotfix) merge, so the
    protected-`main` + CI-owned-tag publish model is unchanged.
  - `repo-standards-review --profile release-gate` reports the `cm` gate PASS
    with no `release-workflow-no-gitflow` contradiction.
- Change Guidance: The CM plan is the canonical governance record; keep the
  GitFlow rules and the SemVer / coverage-on-release lines intact so the CM gate
  stays green. Proven 2026-07-31: the `cm` gate flipped FAIL→PASS under
  `repo-standards-review` v0.2.19 once the governance was recorded (the
  `release-workflow-no-gitflow` contradiction cleared).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0010]]
- **Tests:** [[T-016]]
- **RTM statement:** The repository shall adopt GitFlow branch governance (main protected + develop integration; feature/release/hotfix rules; SemVer tags on main; coverage retained on the release path) so CM passes the authoritative repo-standards-review CM gate without weakening the CI-owned protected-main tag publish authority.
- **Code references:**
  - [[CM-Plan]]
  - [[ADR-0010]]
  - [experiments/release/verify-release-lineage.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/release/verify-release-lineage.mjs)
  - [experiments/release/verify-release-lineage.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/release/verify-release-lineage.selftest.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

GitFlow governance recorded in the CM plan + [[ADR-0010]]; a develop integration branch exists off main. PROVEN via repo-standards-review v0.2.19 release-gate audit: the cm gate flipped FAIL->PASS and the release-workflow-no-gitflow contradiction cleared once the 9 GitFlow signals + SemVer + coverage-on-release were documented. Local gate gitflow-branch-governance-documented asserts the CM plan states all three branch rules + [[ADR-0010]] exists (fails closed on regression).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
