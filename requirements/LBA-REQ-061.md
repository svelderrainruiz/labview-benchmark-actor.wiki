# LBA-REQ-061: Bus transport selection in the extension -- Discussion default, net opt-in

## Governed requirement

- **Requirement:** The system shall let the extension select the coordination-bus transport -- GitHub Discussion (default) or the live-only `lbabus net` TCP bus (opt-in via busTransport/busNetHosts/busNetLog) -- so postNote/pollBus/the reviewer-verdict announcement ride `net send`/`net poll` when configured, and a fail-closed gate proves the switch + the Discussion-safe default.
- **Rationale:** [[ADR-0040]] gave net a live-only model; the extension still shelled the GitHub-Discussion post/poll. Step 2 lets it select the transport WITHOUT breaking existing users (Discussion stays default).
- **Fit criterion:** `busConfig` reads the settings; `busSendArgs` builds the net send argv; postNote->net send, pollBus->net poll, the verdict->net send --message-file under net; Discussion default keeps busPostArgs/post + poll.
- **Verification:** Extension tests (busSendArgs + activation) in test/extension-activation.mjs; gated by `bus-transport-select` (source + package.json config assertion; Discussion default).

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0041]] -- bus transport selection, off GitHub Discussions step 2)
- Statement: The system shall let the extension select the coordination-bus transport -- GitHub Discussion
  (default) or the live-only `lbabus net` TCP bus (opt-in via `busTransport`/`busNetHosts`/`busNetLog`) -- so
  `postNote`/`pollBus`/the reviewer-verdict announcement ride `net send`/`net poll` when configured, and a
  fail-closed gate proves the switch + the Discussion-safe default.
- Rationale: [[ADR-0040]] gave `net` a live-only coordination model; the extension still shelled the
  GitHub-Discussion `post`/`poll` for `pollBus`/`postNote`/the verdict announcement. Step 2 of the
  off-Discussions migration lets the extension select the transport WITHOUT breaking existing users -- the
  Discussion stays the default; `net` is opt-in during the transition.
- Acceptance Criteria:
  - Config `labviewBenchmarkActor.busTransport` (`discussion` default | `net`) + `busNetHosts` (CSV peer
    host(s)) + `busNetLog` (local receive-log path).
  - Under `net`: `postNote` -> `net send --hosts <hosts> --type NOTE`; `pollBus` -> `net poll --log <log>`;
    the verdict announcement -> `busSendArgs` (`net send --type <RESOLVED/...> --task <release-task>
    --message-file <verdict>`), reusing the semantic net types ([[ADR-0039]]).
  - The Discussion default is unchanged (no user-facing change; the remediation-on-ENOENT + `busPostArgs`
    tests still hold); the verdict announcement stays best-effort.
- Change Guidance: `busConfig` + `busSendArgs` + the transport branches live in `src/extension.ts`; the config
  is in `package.json`; `busSendArgs` + the branches are unit-covered in `test/extension-activation.mjs`; gate
  `bus-transport-select`. The MCP tools + `post-verdict.mjs` + the release CI are the NEXT increments ([[ADR-0041]]
  Consequences). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0041]]
- **Tests:** [[T-061]]
- **RTM statement:** The system shall let the extension select the coordination-bus transport -- GitHub Discussion (default) or the live-only lbabus net TCP bus (opt-in via busTransport/busNetHosts/busNetLog) -- so postNote/pollBus/the reviewer-verdict announcement ride net send/net poll when configured, and a fail-closed gate proves the switch + the Discussion-safe default.
- **Code references:**
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0041]] bus transport selection: busConfig reads busTransport/busNetHosts/busNetLog; busSendArgs builds the lbabus net send argv (type/task/--message-file); postNote->net send, pollBus->net poll --log, the reviewer-verdict announcement->busSendArgs under net, reusing the semantic net types ([[ADR-0039]]); Discussion stays the default (busPostArgs/post + poll unchanged -- no user-facing change, best-effort verdict announce preserved). Extension tests (busSendArgs + 24-command activation) in test/extension-activation.mjs; gate bus-transport-select (src/extension.ts + package.json source assertion, Discussion default). Off-Discussions step 2; MCP + post-verdict.mjs + release CI deferred.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
