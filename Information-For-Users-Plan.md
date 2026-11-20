# Information Management Plan

> How the project's information for users is planned, produced, validated, and
> maintained. Aligns to **ISO/IEC/IEEE 26514:2022 §5** (planning) and
> **ISO/IEC/IEEE 15289** (information items). Governed under `LBA-REQ-034`.

## Scope

- **Product:** the `labview-benchmark-actor` VS Code extension + its benchmark
  actors.
- **Claim:** the bounded information-product set in the
  Conformance Boundary ([[Conformance-Boundary]]).
- **Baseline:** `repo-standards-review` v0.12.0.

## Audiences and tasks

Defined in the Audience and Task Model ([[Audience-And-Task-Model]]): LabVIEW
community members, autonomous AI agents, maintainers, and reviewers, with their
task profiles. That model drives which items exist and what each contains.

## Information items

| Item | Path | Purpose |
| --- | --- | --- |
| Navigation hub | [[Navigation-And-Search]] | Index + findability for the set |
| Getting started | [[Getting-Started]] | Task-first onboarding |
| User guide | [[User-Guide]] | In-depth workflow |
| Command reference | [[Command-Reference]] | Every command |
| Glossary | [[Glossary]] | Domain terms |
| Fork and wiki guide | [[Fork-And-Wiki-Guide]] | Fork bootstrap and wiki publishing |
| FAQ | [[FAQ]] | Recurring answers |
| Audience + task model | [[Audience-And-Task-Model]] | Who + what tasks |
| Delivery profile | [[Delivery-Profile]] | How information is delivered |
| Conformance boundary | [[Conformance-Boundary]] | The 26514 claim scope |
| This plan | `plan.md` | Planning + maintenance |

All are registered in the Information Item Map ([[Information-Item-Map]])
(15289).

## Production and validation

- Authored in repo-relative Markdown; deep behavior lives in the governed route
  docs (`docs/`), not duplicated here.
- **Validation is fail-closed:** the `information-for-users-26514` gate in
  `experiments/verify-local-gates.mjs` (requirement `LBA-REQ-034`, test `T-034`)
  fails the build if a required item is missing/empty, if the command reference
  omits a contributed command, if the conformance boundary is unstated, or if the
  navigation hub does not index the set. A **lychee** docs link-check runs in CI.

## Review and maintenance

- **Triggers:** a new command, audience, task, delivery surface, or information
  item; a UI or install-route change.
- **Owner:** maintainers.
- **Cadence:** reviewed whenever a trigger fires; the gate prevents silent drift
  between the product and this set.

---

Generated from [docs/information-for-users/plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/information-for-users/plan.md) on `develop`. Edit the source in the repository, not this page.

