# LBA-REQ-095: System-level SemVer, task chronology, and canonical distribution

## Governed requirement

- **Requirement:** The system shall bind extension, AGENTS, `lbabus`, and human-task SemVer to one release definition, emit deterministic noninteractive task receipts, and admit a stable Marketplace release only after its bytes match the canonical GitHub Release, so review chronology and released system identity cannot drift.
- **Rationale:** Signed 1.4.1 review rejected unindexed task output, ambiguous clocks, independent internal versions, and Marketplace-first publication.
- **Fit criterion:** `release-components.json` is checked by a repository precommit hook and local gate; tasks use dedicated terminals and indexed UTC/monotonic receipt events; the publish workflow requires and hashes the existing GitHub Release VSIX before stable `vsce publish`.
- **Verification:** `test/human-task-runner.mjs`, `test/release-components.mjs`, and the `release-component-versioning` local gate prove clock/index receipts, drift rejection, final staged metadata, target-main release cutting, and GitHub-first stable publication.

## Specification

- Status: Proven
- Area: Configuration management / operation / release ([[ADR-0078]])
- Statement: The system shall bind extension, AGENTS, `lbabus`, and human-task SemVer to one release definition,
  emit deterministic noninteractive task receipts, and admit a stable Marketplace release only after its bytes match
  the canonical GitHub Release, so review chronology and released system identity cannot drift.
- Rationale: Signed 1.4.1 review rejected confusing task capture/reuse interaction, output without an event index or
  named clock, internal component versions that did not force an extension-version change, and Marketplace-first
  publication.
- Acceptance Criteria:
  - `release-components.json` binds the extension, AGENTS, `lbabus`, and human-task SemVer values.
  - The same definition pins the exact `repo-standards-review` source commit and workbench image digest.
  - A repository precommit hook rejects a governed component edit unless that component and the extension versions
   advance and final staged package metadata plus CHANGELOG agree.
  - Human tasks ignore stdin, use dedicated terminals without reuse prompts, and retain indexed JSON events carrying
   UTC wall time, monotonic nanoseconds, and the `process.hrtime.bigint` clock-source name.
  - Extension commands, MCP, and human tasks resolve the stable reviewer `lbabus` installation even when the running
   VS Code/Explorer process inherited PATH before staging.
  - Reviewer staging provisions the pinned Git/ripgrep/GitHub CLI/GitLab CLI/.NET toolchain and requires a green
   `lbabus selfcheck` before presenting the candidate.
  - Windows human tasks invoke the npm command shim, and signing readiness accepts only a key valid for the requested
   release version and quorum purpose.
  - Reviewer verdict validation and the visual gate require a 40-hex source commit and 64-hex VSIX SHA-256.
  - `release-cut-github` explicitly targets `main`.
  - Marketplace publication is opt-in after the canonical GitHub Release exists, verifies the release VSIX hash
   equals the staged VSIX hash, runs from the release tag, and uses stable `vsce publish` on the downloaded release
   asset.
  - Deterministic tests and a local gate reject version, task-receipt, release-target, and publication-order drift.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0078]]
- **Tests:** [[T-095]]
- **RTM statement:** The system shall bind extension, AGENTS, lbabus, and human-task SemVer to one release definition, emit deterministic noninteractive task receipts, and admit a stable Marketplace release only after its bytes match the canonical GitHub Release, so review chronology and released system identity cannot drift.
- **Code references:**
  - [release-components.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/release-components.json)
  - [scripts/release-components.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/release-components.mjs)
  - [scripts/install-git-hooks.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/install-git-hooks.mjs)
  - [.githooks/pre-commit](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.githooks/pre-commit)
  - [src/lbabusPath.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/lbabusPath.ts)
  - [src/humanTasks.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/humanTasks.ts)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [src/mcp/benchmarkActorMcpServerProvider.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServerProvider.ts)
  - [src/mcp/runBenchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/runBenchmarkActorMcpServer.ts)
  - [extension-tasks/process-command.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/process-command.mjs)
  - [extension-tasks/human-task-runner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/extension-tasks/human-task-runner.mjs)
  - [reviewer-workstation/Vagrantfile](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/Vagrantfile)
  - [reviewer-workstation/bin/guest-install-reviewer-toolchain.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/bin/guest-install-reviewer-toolchain.ps1)
  - [reviewer-workstation/stage-local-vsix.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/stage-local-vsix.ps1)
  - [tools/collab-cli/Dependencies.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Dependencies.cs)
  - [test/process-command.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/process-command.mjs)
  - [test/lbabus-path.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/lbabus-path.mjs)
  - [test/human-task-runner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/human-task-runner.mjs)
  - [test/local-kpi-core.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/local-kpi-core.mjs)
  - [test/release-components.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/release-components.mjs)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [scripts/lba.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/lba.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0078]]

### RTM notes

[[ADR-0078]]: one release-components authority binds the extension and independently versioned components. Precommit rejects governed drift. Tasks retain indexed dual-clock receipts and launch Windows npm.cmd through cmd.exe without shell interpolation. Reviewer staging installs Git/rg/gh/glab/.NET and requires lbabus selfcheck PASS. Signing readiness binds the configured public identity to the requested version/quorum purpose, while visual verdicts require exact commit/hash shape. Full KPI receipts bind the clean commit and VSIX with explicit counters. GitHub Release remains canonical; stable Marketplace publication consumes its byte-identical asset.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
