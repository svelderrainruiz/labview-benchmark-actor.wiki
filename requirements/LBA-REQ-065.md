# LBA-REQ-065: Flip the coordination default to net + graceful no-op when unconfigured

## Governed requirement

- **Requirement:** The system shall default the coordination-bus transport to the live-only `lbabus net` TCP bus (GitHub Discussion becomes a legacy opt-out) AND degrade gracefully when net is unconfigured -- `net poll` with no receive-log and `net send --skip-if-no-peer` with no peer both exit 0 with a hint (no error, no dead loopback) -- so a fresh install coordinates over TCP once a peer/log is set and does nothing quietly until then, proven by a gate.
- **Rationale:** Steps 1-5 ([[ADR-0040]]..0044) made net available everywhere but kept Discussion the default (opt-in net) during the transition; with the net loop proven live ([[ADR-0039]]) the last thing pinning Discussion is inertia. Flipping naively would error/hang an unconfigured install, so the flip is paired with a graceful no-op.
- **Fit criterion:** busTransport defaults to net across the extension/MCP/post-verdict; `net poll` no-log softened from fail-closed to graceful (exit 0); the send side passes --skip-if-no-peer so `net send` with no peer exits 0; Discussion is `busTransport: discussion` / COLLAB_TRANSPORT=discussion.
- **Verification:** npm test (extension + MCP default flip) + the net-coordination-log receipt (graceful poll); gated by `net-default-graceful` (Net.cs graceful branches + net default in package.json/extension) + `bus-transport-select` (default === 'net').

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0045]] -- flip the coordination default to net, off GitHub Discussions step 6)
- Statement: The system shall default the coordination-bus transport to the live-only `lbabus net` TCP bus
  (GitHub Discussion becomes a legacy opt-out) AND degrade gracefully when net is unconfigured -- `net poll`
  with no receive-log and `net send --skip-if-no-peer` with no peer both exit 0 with a hint (no error, no dead
  loopback) -- so a fresh install coordinates over TCP once a peer/log is set and does nothing quietly until then.
- Rationale: off-Discussions steps 1-5 ([[ADR-0040]]..0044) made `net` available in the extension, the MCP surface,
  and post-verdict.mjs, and dropped the release-CI Discussion announce -- but each kept Discussion the DEFAULT
  (opt-in net) during the transition. With the net loop proven live ([[ADR-0039]]) + no CI Discussion use, the only
  thing pinning Discussion as the default is inertia. Flipping naively would error/hang an unconfigured install
  (net poll no-log was fail-closed; net send no-peer sat in a dead loopback), so the flip is paired with a
  graceful no-op.
- Acceptance Criteria:
  - `labviewBenchmarkActor.busTransport` defaults to `net`; the extension, the MCP provider + stdio server, and
    post-verdict.mjs all default to `net`; Discussion is the legacy opt-out (`busTransport: "discussion"` /
    `COLLAB_TRANSPORT=discussion`).
  - `net poll` with no receive-log exits 0 with a hint (softened from fail-closed); `net send --skip-if-no-peer`
    with no peer exits 0 with a hint; the extension/MCP/post-verdict callers pass `--skip-if-no-peer` when no
    host is configured -- an unconfigured net-default install is a silent no-op.
  - `npm test` proves the extension + MCP default flip; the net-coordination-log receipt proves the graceful
    poll (`pollWithoutLogGraceful`).
- Change Guidance: the flip is in package.json + src/extension.ts + src/mcp/* + reviewer-workstation/post-verdict.mjs;
  the graceful branches are in tools/collab-cli/Net.cs. Gates `net-default-graceful` + `bus-transport-select`
  (default === 'net'). Updates the [[ADR-0041]]/0042/0043 defaults + softens the [[ADR-0040]] poll fail-closed. The FINAL
  step -- deprecating + removing the Discussion transport (Program.cs + GraphQL) + the CI mock GraphQL harness --
  is deferred ([[ADR-0045]] Consequences). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0045]]
- **Tests:** [[T-065]]
- **RTM statement:** The system shall default the coordination-bus transport to the live-only lbabus net TCP bus (GitHub Discussion becomes a legacy opt-out) AND degrade gracefully when net is unconfigured -- net poll with no receive-log and net send --skip-if-no-peer with no peer both exit 0 with a hint (no error, no dead loopback) -- so a fresh install coordinates over TCP once a peer/log is set and does nothing quietly until then.
- **Code references:**
  - [tools/collab-cli/Net.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Net.cs)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [src/mcp/benchmarkActorMcpServerProvider.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/benchmarkActorMcpServerProvider.ts)
  - [src/mcp/runBenchmarkActorMcpServer.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/mcp/runBenchmarkActorMcpServer.ts)
  - [reviewer-workstation/post-verdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/post-verdict.mjs)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0045]] flip the coordination default to net: busTransport defaults to net across the extension/MCP provider+stdio/post-verdict (Discussion is the legacy opt-out busTransport=discussion / COLLAB_TRANSPORT=discussion); net poll with no receive-log softened from fail-closed to a graceful exit 0 (hint), and the send side passes --skip-if-no-peer so net send with no peer exits 0 (no dead loopback) -- an unconfigured net-default install is a silent no-op until a peer (busNetHosts/COLLAB_NET_HOSTS) and/or receive-log (busNetLog/COLLAB_NET_LOG) is set. Updates the [[ADR-0041]]/0042/0043 defaults + softens the [[ADR-0040]] poll fail-closed. npm test covers the extension+MCP default flip; the net-coordination-log receipt covers the graceful poll. Gates net-default-graceful (Net.cs graceful branches + net default) + bus-transport-select (default === net). Off-Discussions step 6; Discussion-transport removal deferred (final).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
