# LBA-REQ-019: MCP server agent tool surface

## Governed requirement

- **Requirement:** The system shall expose the benchmark actor's tools to a coding agent through a Model Context Protocol server.
- **Rationale:** Coding agents consume tooling through MCP, and the actor already holds value an agent wants (host capabilities, the deterministic mprr benchmark series, and the `lbabus` coordination bus), so a standard MCP surface lets an agent discover and call them directly rather than through bespoke VS Code commands.
- **Fit criterion:** The compiled JSON-RPC 2.0 handler answers `initialize` / `tools/list` / `tools/call` over newline-delimited stdio, publishes exactly four tools (`get_host_capabilities`, `get_benchmark_series`, `poll_coordination_bus`, `post_coordination_note`), returns `-32601` / `-32602` for an unknown method / tool, and degrades a missing `lbabus` to a soft `isError` rather than a transport crash; the definition provider registers under the same id the manifest contributes; and `docs/mcp-tools.md` matches the published registry.
- **Verification:** Run `npm test` (compiles, then runs `test/mcp-server.mjs` -- pure-core, activation, and stdio legs -- and `scripts/mcpToolDoc.mjs --check docs/mcp-tools.md`).

## Specification

- Status: Proven
- Area: Agentic infra (Model Context Protocol tool surface; [[ADR-0012]])
- Statement: The system shall expose the benchmark actor's tools to a coding
  agent through a Model Context Protocol server.
- Rationale: Coding agents consume tooling through MCP. The actor already holds
  value an agent wants — host capabilities, the deterministic mprr benchmark
  series, and the `lbabus` coordination bus — so a standard MCP surface lets an
  agent discover and call those tools directly rather than through bespoke VS
  Code commands.
- Acceptance Criteria:
  - The pure JSON-RPC 2.0 handler (`benchmarkActorMcpServer.ts`) answers
    `initialize`, `tools/list`, and `tools/call` over newline-delimited stdio,
    publishing exactly four core tools — `get_host_capabilities`,
    `get_benchmark_series`, `poll_coordination_bus`, `post_coordination_note` —
    and returns `-32601` / `-32602` for an unknown method / tool.
  - A missing `lbabus` degrades to a soft `isError` tool result, not a transport
    crash, so the agent can act on the message.
  - The definition provider (`benchmarkActorMcpServerProvider.ts`) registers with
    VS Code under the same id the manifest contributes, launching the bundled
    dependency-free stdio entry (`runBenchmarkActorMcpServer.ts`).
  - The bundled tool-doc check keeps `docs/mcp-tools.md` in sync with the
    published registry.
  - Gated: `test/mcp-server.mjs` (pure-core, activation, and stdio legs) and
    `scripts/mcpToolDoc.mjs --check` run under `npm test`, all deterministic and
    host-free (no real VS Code, no display, no live `lbabus`).
- Change Guidance: Keep the protocol logic a pure handler with injected deps and
  the stdio entry dependency-free (Node built-ins only) so no new runtime
  dependency enters the packaged `.vsix`. Decision recorded in [[ADR-0012]]. Authored
  under the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.7 Agentic-infrastructure in [[Architecture-Packet]]
- **Decisions:** [[ADR-0012]]
- **Tests:** [[T-019]]
- **RTM statement:** The system shall expose the benchmark actor's tools to a coding agent through a Model Context Protocol server.
- **Code references:**
  - [src/mcp/benchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServer.ts)
  - [src/mcp/runBenchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/runBenchmarkActorMcpServer.ts)
  - [src/mcp/benchmarkActorMcpServerProvider.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServerProvider.ts)
  - [test/mcp-server.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/mcp-server.mjs)
  - [scripts/mcpToolDoc.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/mcpToolDoc.mjs)
  - [[MCP-Tools]]
  - [[ADR-0012]]

### RTM notes

MCP agent tool surface: a pure JSON-RPC 2.0 handler publishes exactly four tools (get_host_capabilities, get_benchmark_series, poll_coordination_bus, post_coordination_note) over newline-delimited stdio with -32601/-32602 errors and a soft isError when lbabus is absent; the definition provider registers under the same id the manifest contributes; the dependency-free stdio entry keeps the packaged .vsix dependency allowlist clean. Proven host-free across three legs (pure-core, activation, spawned stdio) by test/mcp-server.mjs plus the scripts/mcpToolDoc.mjs --check doc-sync, run under npm test. [[ADR-0012]]. Authored 2026-08-01 (test->requirement mapping directive).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
