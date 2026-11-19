# LBA-REQ-066: Collapse the coordination product surface to net-only

## Status

Proven

## Area

Deployment / agentic ([[ADR-0046]] -- collapse the product surface to net-only, off GitHub Discussions step 7)

## Statement

The system shall coordinate over the live-only `lbabus net` TCP bus ONLY across its product surface
(the extension commands + the MCP coordination tools + the reviewer verdict announcer) -- the GitHub-Discussion
transport opt-out is removed (no `busTransport` selection, no consumer builds a Discussion `post`/`poll` argv)
-- so a fail-closed gate proves the product surface is net-only.

## Rationale

off-Discussions steps 1-6 ([[ADR-0040]]..0045) made `net` the default with Discussion a legacy opt-out,
but the product surface still carried the Discussion arms (the extension's busPostArgs + busTransport
selection, the MCP tools' COLLAB_TRANSPORT selection, post-verdict.mjs's post --priority/--ref branch).
With net proven live ([[ADR-0039]]) + the default ([[ADR-0045]]), the opt-out is dead weight on the surface users +
agents actually touch. Removing it is the first half of the final teardown, split from the CLI transport
removal (step 8) because the CLI's Discussion commands share GitHubGraphQL.cs with selfcheck/defect + the ci
mock harness.

## Acceptance Criteria

- The `labviewBenchmarkActor.busTransport` setting is removed; `busNetHosts`/`busNetLog` remain.
- The extension (`busConfig` -> {netHosts, netLog}; pollBus -> `net poll`, postNote + verdict -> `net send`;
  no `busPostArgs`), the MCP provider + stdio server (`busEnvFromConfig` maps only NET_HOSTS/NET_LOG;
  `pollBusArgs`/`postNoteArgs` net-only; no `COLLAB_TRANSPORT`), and `post-verdict.mjs` (`net send` only,
  no `--priority`/`--ref`) build only the net argv.
- The graceful no-op ([[ADR-0045]]) is preserved (`--skip-if-no-peer`; `net poll` no-log exits 0).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the collapse is in package.json + src/extension.ts + src/mcp/* + reviewer-workstation/post-verdict.mjs;
gates `bus-transport-select` + `mcp-net-transport` + `post-verdict-net-transport` (now net-only) +
`net-default-graceful`, unit-covered by test/extension-activation.mjs + test/mcp-server.mjs. Supersedes the
transport-selection portion of [[ADR-0041]]/0042/0043. The FINAL step -- removing the Discussion transport from
the CLI (Program.cs post/poll/wait/init/delta + GitHubGraphQL Discussion methods) + the ci mock GraphQL
harness + collab-cli docs -- is deferred ([[ADR-0046]] Consequences, step 8). Authored under the
singular-requirement directive (one `shall`).

## TestID

[[T-066]]

## CodeRef

src/extension.ts; src/mcp/benchmarkActorMcpServerProvider.ts; src/mcp/runBenchmarkActorMcpServer.ts; reviewer-workstation/post-verdict.mjs; package.json; test/extension-activation.mjs; test/mcp-server.mjs; experiments/verify-local-gates.mjs

## RTM Status

Proven
