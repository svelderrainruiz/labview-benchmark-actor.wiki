# LBA-REQ-094: Extension-contributed compound human tasks

## Governed requirement

- **Requirement:** The extension shall contribute discoverable compound VS Code tasks for agent preflight, local standards governance, reviewer mesh readiness, and release-candidate verification, so human operators can execute the governed workflows without reconstructing command sequences.
- **Rationale:** Marketplace users do not receive repository `.vscode` tasks, and repeated manual command entry caused signed review failures. The release governance pass also depends on local access to `svelderrainruiz/repo-standards-review`, its published Linux-container workbench, and the local governed standards corpus.
- **Fit criterion:** A `labviewBenchmarkActor` TaskProvider launches a packaged runner with VS Code's Node runtime. The governance task requires a local standards checkout, the eight-PDF standards corpus, Docker Linux mode, and the published `assurance-workbench:main` release-gate profile; it mounts the corpus read-only and compound tasks stop on the first failure.
- **Verification:** `npm test` proves the provider exposes all four named tasks and uses `ELECTRON_RUN_AS_NODE`; `human-task-shortcuts` in `verify-local-gates` proves the runner's local-checkout, standards-corpus, Linux-engine, workbench-image, and fail-closed wiring.

## Specification

- Status: Proven
- Area: Operation / developer experience ([[ADR-0077]])
- Statement: The extension shall contribute discoverable compound VS Code tasks for agent preflight, local
  standards governance, reviewer mesh readiness, and release-candidate verification, so human operators can
  execute the governed workflows without reconstructing command sequences.
- Rationale: Marketplace users do not receive repository `.vscode/tasks.json`, while signed 1.4.1 reviews found
  that repeatedly typing the documented command sequences was error-prone. A genuine governance pass also requires
  local access to `svelderrainruiz/repo-standards-review` and its published Linux-container workbench.
- Acceptance Criteria:
  - The installed extension contributes **LBA: Agent Preflight**, **LBA: Governance Review**,
    **LBA: Reviewer Mesh Readiness (compound)**, and **LBA: Release Candidate Check (compound)**.
  - Tasks use VS Code's bundled runtime through `ELECTRON_RUN_AS_NODE=1`.
  - Governance fails closed unless the local standards checkout exists and Docker reports Linux-container mode.
  - Governance fails closed unless the eight governed standards PDFs exist under `STANDARDS_ROOT` or
    `C:\design\standards`, and mounts that corpus read-only without packaging it.
  - Governance invokes
    `registry.gitlab.com/svelderrainruiz/repo-standards-review/assurance-workbench:main` with the `release-gate`
    profile against the current workspace.
  - Generated AGENTS.md and contributed task details expose the compound task-bundle version.
  - The maintained collector retains hashed raw review data and a screenshot before a disposable VM is deleted.
  - Tests and local gates verify task labels, packaged-runner wiring, and the fail-closed governance prerequisites.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0077]]
- **Tests:** [[T-094]]
- **RTM statement:** The extension shall contribute discoverable compound VS Code tasks for agent preflight, local standards governance, reviewer mesh readiness, and release-candidate verification, so human operators can execute the governed workflows without reconstructing command sequences.
- **Code references:**
  - [src/humanTasks.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/humanTasks.ts)
  - [extension-tasks/human-task-runner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/human-task-runner.mjs)
  - [scripts/stage-media.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/stage-media.mjs)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0077]]

### RTM notes

[[ADR-0077]]: Marketplace users do not receive repository .vscode tasks, so the installed extension contributes four governed tasks. The packaged runner uses VS Code's Node runtime, requires local access to svelderrainruiz/repo-standards-review and the eight governed PDFs under STANDARDS_ROOT or C:\design\standards, mounts that corpus read-only, fails closed unless Docker reports Linux-container mode, and invokes the published assurance-workbench:main image with the release-gate profile. Extension activation tests prove labels and execution wiring; human-task-shortcuts proves local checkout, corpus, Linux-engine, published image/profile, and fail-closed wiring.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
