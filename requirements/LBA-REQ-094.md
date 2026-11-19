# LBA-REQ-094: Extension-contributed compound human tasks

## Status

Proven

## Area

Operation / developer experience ([[ADR-0077]])

## Statement

The extension shall contribute discoverable compound VS Code tasks for agent preflight, local
standards governance, reviewer mesh readiness, and release-candidate verification, so human operators can
execute the governed workflows without reconstructing command sequences.

## Rationale

Marketplace users do not receive repository `.vscode/tasks.json`, while signed 1.4.1 reviews found
that repeatedly typing the documented command sequences was error-prone. A genuine governance pass also requires
local access to `svelderrainruiz/repo-standards-review` and its published Linux-container workbench.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-094]]

## CodeRef

src/humanTasks.ts; extension-tasks/human-task-runner.mjs; scripts/stage-media.mjs; package.json; test/extension-activation.mjs; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0077-extension-human-task-shortcuts.md

## RTM Status

Proven
