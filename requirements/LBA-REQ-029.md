# LBA-REQ-029: MCP orchestration surface

## Governed requirement

- **Requirement:** The system shall expose the corroboration grid's operations to agents through the Model Context Protocol tool surface.
- **Rationale:** Agents already consume actor tools through the MCP server ([[ADR-0012]]), so exposing the grid's operations on the same surface lets an agent orchestrate corroboration directly rather than through bespoke commands ([[ADR-0020]]).
- **Fit criterion:** The [[ADR-0012]] MCP surface gains grid tools (`spin_up_witness`, `run_quorum`, `get_confidence`, `verify_attestation`, `teardown`); the surface is designed now and implemented in a later phase.
- **Verification:** The ACG MCP surface (`experiments/acg-mcp/grid-tools.mjs` + `server.mjs`) exposes the grid tools over the same dependency-free JSON-RPC 2.0 contract as the [[ADR-0012]] server; run_quorum/get_confidence/verify_attestation/check_independence/assemble_witness compose the engines, `verify_inclusion`/`verify_before_install` verify transparency-log inclusion ([[ADR-0022]]), and spin_up_witness/teardown return provisioning plans. Self-test 13/13 incl. a spawned stdio round-trip (initialize/tools/list/tools/call), gated by `acg-mcp-grid-surface`.

## Specification

- Status: Proven
- Area: Agentic infrastructure ([[ADR-0020]], extends [[ADR-0012]])
- Statement: The system shall expose the corroboration grid's operations to agents through
  the Model Context Protocol tool surface.
- Rationale: Agents already consume actor tools through the MCP server ([[ADR-0012]]); exposing
  the grid's operations on the same surface lets an agent orchestrate corroboration directly
  rather than through bespoke commands.
- Acceptance Criteria:
  - The [[ADR-0012]] MCP surface gains grid tools: `spin_up_witness`, `run_quorum`,
    `get_confidence`, `verify_attestation`, `teardown`.
  - The surface is designed now and implemented in a later phase.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0020]]). DELIVERED as
  `experiments/acg-mcp/grid-tools.mjs` + `server.mjs` -- the grid tools (`spin_up_witness`,
  `run_quorum`, `get_confidence`, `verify_attestation`, `teardown`, plus `check_independence`
  + `assemble_witness`, and the transparency verify tools `verify_inclusion` + `verify_before_install`,
  [[ADR-0022]]) over the same dependency-free JSON-RPC 2.0 MCP contract as the [[ADR-0012]]
  server, composing the engines; self-test 13/13 incl. a spawned stdio round-trip, gated by
  `acg-mcp-grid-surface`. spin_up_witness/teardown return provisioning plans (live execution is
  the operator step). The surface is now FOLDED into the single extension MCP server binary:
  `scripts/stage-acg-mcp.mjs` bundles the grid-tools closure into `out/acg-mcp-bundle/` (shipped in the
  `.vsix`), and `src/mcp/runBenchmarkActorMcpServer.ts` dynamically imports it so the one shipped server's
  `tools/list` publishes all 13 tools (4 core + 9 grid); the folded stdio surface is asserted by the
  `mcp-server` test and `docs/mcp-tools.md` is gated to 13 tools. Authored under the `repo-standards-review`
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0020]]
- **Tests:** [[T-029]]
- **RTM statement:** The system shall expose the corroboration grid's operations to agents through the Model Context Protocol tool surface.
- **Code references:**
  - [experiments/acg-mcp/grid-tools.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mcp/grid-tools.mjs)
  - [experiments/acg-mcp/grid-tools.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mcp/grid-tools.selftest.mjs)
  - [experiments/acg-mcp/server.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mcp/server.mjs)
  - [experiments/acg-transparency/transparency-log.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/transparency-log.mjs)
  - [experiments/acg-transparency/verify-release-inclusion.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/verify-release-inclusion.mjs)
  - [src/mcp/benchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServer.ts)
  - [src/mcp/runBenchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/runBenchmarkActorMcpServer.ts)
  - [scripts/stage-acg-mcp.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/stage-acg-mcp.mjs)
  - [[MCP-Tools]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0020]]

### RTM notes

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0020]], extends [[ADR-0012]]): MCP surface gains spin_up_witness/run_quorum/get_confidence/verify_attestation/teardown. DELIVERED: experiments/acg-mcp/grid-tools.mjs + server.mjs expose the grid tools over the SAME dependency-free JSON-RPC 2.0 MCP contract as the [[ADR-0012]] server; run_quorum/get_confidence/verify_attestation/check_independence/assemble_witness compose the engines, verify_inclusion/verify_before_install verify transparency-log inclusion ([[ADR-0022]]), spin_up_witness/teardown return provisioning plans (live execution = operator step). Self-test 13/13 incl. a spawned stdio round-trip (initialize/tools/list/tools/call), gated by acg-mcp-grid-surface. FOLDED into the single extension MCP server binary: scripts/stage-acg-mcp.mjs bundles the 7-file grid-tools closure into out/acg-mcp-bundle/ (shipped in the .vsix; experiments/** is .vscodeignore'd), and src/mcp/runBenchmarkActorMcpServer.ts dynamically imports it so the ONE shipped MCP server publishes all 13 tools (4 core + 9 grid); the mcp-server test asserts the folded stdio surface + mcp-tool-doc gates docs/mcp-tools.md to 13 tools.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
