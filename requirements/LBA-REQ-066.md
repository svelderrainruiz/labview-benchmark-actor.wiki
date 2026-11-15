# LBA-REQ-066: Collapse the coordination product surface to net-only

## Governed requirement

- **Requirement:** The system shall coordinate over the live-only `lbabus net` TCP bus ONLY across its product surface (the extension commands + the MCP coordination tools + the reviewer verdict announcer) -- the GitHub-Discussion transport opt-out is removed (no `busTransport` selection, no consumer builds a Discussion `post`/`poll` argv) -- so a fail-closed gate proves the product surface is net-only.
- **Rationale:** Steps 1-6 ([[ADR-0040]]..0045) made net the default with Discussion a legacy opt-out, but the product still carried the Discussion arms (busPostArgs, the busTransport selection, COLLAB_TRANSPORT, the post/--priority branch). With net proven + default, the opt-out is dead weight on the surface users + agents touch.
- **Fit criterion:** Removed the busTransport setting; busConfig returns {netHosts,netLog}; pollBus->net poll, postNote/verdict->net send unconditionally; busEnvFromConfig maps only NET_HOSTS/NET_LOG; post-verdict.mjs is net send only. The graceful no-op (--skip-if-no-peer / net poll exit 0) is preserved.
- **Verification:** npm test (extension + MCP net-only) + gates `bus-transport-select`/`mcp-net-transport`/`post-verdict-net-transport` (now net-only) + `net-default-graceful`.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0046]] -- collapse the product surface to net-only, off GitHub Discussions step 7)
- Statement: The system shall coordinate over the live-only `lbabus net` TCP bus ONLY across its product surface
  (the extension commands + the MCP coordination tools + the reviewer verdict announcer) -- the GitHub-Discussion
  transport opt-out is removed (no `busTransport` selection, no consumer builds a Discussion `post`/`poll` argv)
  -- so a fail-closed gate proves the product surface is net-only.
- Rationale: off-Discussions steps 1-6 ([[ADR-0040]]..0045) made `net` the default with Discussion a legacy opt-out,
  but the product surface still carried the Discussion arms (the extension's busPostArgs + busTransport
  selection, the MCP tools' COLLAB_TRANSPORT selection, post-verdict.mjs's post --priority/--ref branch).
  With net proven live ([[ADR-0039]]) + the default ([[ADR-0045]]), the opt-out is dead weight on the surface users +
  agents actually touch. Removing it is the first half of the final teardown, split from the CLI transport
  removal (step 8) because the CLI's Discussion commands share GitHubGraphQL.cs with selfcheck/defect + the ci
  mock harness.
- Acceptance Criteria:
  - The `labviewBenchmarkActor.busTransport` setting is removed; `busNetHosts`/`busNetLog` remain.
  - The extension (`busConfig` -> {netHosts, netLog}; pollBus -> `net poll`, postNote + verdict -> `net send`;
    no `busPostArgs`), the MCP provider + stdio server (`busEnvFromConfig` maps only NET_HOSTS/NET_LOG;
    `pollBusArgs`/`postNoteArgs` net-only; no `COLLAB_TRANSPORT`), and `post-verdict.mjs` (`net send` only,
    no `--priority`/`--ref`) build only the net argv.
  - The graceful no-op ([[ADR-0045]]) is preserved (`--skip-if-no-peer`; `net poll` no-log exits 0).
- Change Guidance: the collapse is in package.json + src/extension.ts + src/mcp/* + reviewer-workstation/post-verdict.mjs;
  gates `bus-transport-select` + `mcp-net-transport` + `post-verdict-net-transport` (now net-only) +
  `net-default-graceful`, unit-covered by test/extension-activation.mjs + test/mcp-server.mjs. Supersedes the
  transport-selection portion of [[ADR-0041]]/0042/0043. The FINAL step -- removing the Discussion transport from
  the CLI (Program.cs post/poll/wait/init/delta + GitHubGraphQL Discussion methods) + the ci mock GraphQL
  harness + collab-cli docs -- is deferred ([[ADR-0046]] Consequences, step 8). Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0046]]
- **Tests:** [[T-066]]
- **RTM statement:** The system shall coordinate over the live-only lbabus net TCP bus ONLY across its product surface (the extension commands + the MCP coordination tools + the reviewer verdict announcer) -- the GitHub-Discussion transport opt-out is removed (no busTransport selection, no consumer builds a Discussion post/poll argv) -- so a fail-closed gate proves the product surface is net-only.
- **Code references:**
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [src/mcp/benchmarkActorMcpServerProvider.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServerProvider.ts)
  - [src/mcp/runBenchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/runBenchmarkActorMcpServer.ts)
  - [reviewer-workstation/post-verdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/post-verdict.mjs)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [test/mcp-server.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/mcp-server.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0046]] collapse the product surface to net-only: the labviewBenchmarkActor.busTransport setting is removed (busNetHosts/busNetLog remain); the extension (busConfig -> {netHosts,netLog}; pollBus->net poll, postNote+verdict->net send; no busPostArgs), the MCP provider+stdio (busEnvFromConfig maps only NET_HOSTS/NET_LOG; pollBusArgs/postNoteArgs net-only; no COLLAB_TRANSPORT), and post-verdict.mjs (net send only, no --priority/--ref) build only the net argv. The graceful no-op ([[ADR-0045]]: --skip-if-no-peer / net poll exit 0) is preserved. Supersedes the transport-selection of [[ADR-0041]]/0042/0043. npm test covers the net-only extension+MCP; gates bus-transport-select/mcp-net-transport/post-verdict-net-transport (now net-only) + net-default-graceful. Off-Discussions step 7; the CLI Discussion-transport removal is the deferred step 8.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
