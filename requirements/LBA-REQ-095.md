# LBA-REQ-095: System-level SemVer, task chronology, and canonical distribution

## Status

Proven

## Area

Configuration management / operation / release ([[ADR-0078]])

## Statement

The system shall bind extension, AGENTS, `lbabus`, and human-task SemVer to one release definition,
emit deterministic noninteractive task receipts, and admit a stable Marketplace release only after its bytes match
the canonical GitHub Release, so review chronology and released system identity cannot drift.

## Rationale

Signed 1.4.1 review rejected confusing task capture/reuse interaction, output without an event index or
named clock, internal component versions that did not force an extension-version change, and Marketplace-first
publication.

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-095]]

## CodeRef

release-components.json; scripts/release-components.mjs; scripts/install-git-hooks.mjs; .githooks/pre-commit; src/lbabusPath.ts; src/humanTasks.ts; src/extension.ts; src/mcp/benchmarkActorMcpServerProvider.ts; src/mcp/runBenchmarkActorMcpServer.ts; extension-tasks/process-command.mjs; extension-tasks/human-task-runner.mjs; reviewer-workstation/Vagrantfile; reviewer-workstation/bin/guest-install-reviewer-toolchain.ps1; reviewer-workstation/stage-local-vsix.ps1; test/process-command.mjs; test/lbabus-path.mjs; test/human-task-runner.mjs; test/local-kpi-core.mjs; test/release-components.mjs; .github/workflows/extension-release.yml; scripts/lba.mjs; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0078-system-semver-and-canonical-release.md; scripts/lbabus-pin.mjs; scripts/fetch-lbabus.mjs; test/lbabus-pin.mjs

## RTM Status

Proven
