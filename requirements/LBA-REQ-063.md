# LBA-REQ-063: post-verdict.mjs transport selection -- Discussion default, net opt-in

## Governed requirement

- **Requirement:** The system shall let the reviewer-workstation verdict announcer (post-verdict.mjs) select the transport -- GitHub Discussion (default) or the live-only lbabus net TCP bus (opt-in via COLLAB_TRANSPORT/NET_HOSTS) -- so a signed verdict announces via `net send` with the same semantic type when configured, and a fail-closed gate proves the argv under both transports.
- **Rationale:** [[ADR-0041]]/0042 migrated the extension + MCP; post-verdict.mjs (used by the release CI + by hand) still built only the Discussion post argv.
- **Fit criterion:** post-verdict.mjs reads COLLAB_TRANSPORT/NET_HOSTS: net -> `net send --hosts --type --task --message-file`, else `post` (unchanged); --print-args honors it so the release CI is unchanged at the default.
- **Verification:** Gated by `post-verdict-net-transport` (runs --print-args under both transports + asserts the argv).

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0043]] -- post-verdict transport selection, off GitHub Discussions step 4)
- Statement: The system shall let the reviewer-workstation verdict announcer (`post-verdict.mjs`) select the
  transport -- GitHub Discussion (default) or the live-only `lbabus net` TCP bus (opt-in via
  `COLLAB_TRANSPORT`/`COLLAB_NET_HOSTS`) -- so a signed verdict announces via `net send` with the same
  semantic type when configured, and a fail-closed gate proves the argv under both transports.
- Rationale: [[ADR-0041]]/0042 migrated the extension's own commands + its MCP tools; the reviewer verdict is also
  announced via `post-verdict.mjs` (the release CI calls it `--print-args`; a reviewer can run it by hand),
  which still built only the Discussion `post` argv. Step 4 makes it transport-selectable too.
- Acceptance Criteria:
  - Under `COLLAB_TRANSPORT=net`, `post-verdict.mjs` emits `net send [--hosts <peers>] --type <RESOLVED/...>
    --task <release-task> --message-file <verdict>` (the net envelope carries no priority/ref -- they live in
    the signed verdict JSON); else the Discussion `post` argv (with `--priority`/`--ref`).
  - `--print-args` / `--dry-run` / the default post all honor the transport.
  - The Discussion default is unchanged, so the release CI (which runs `--print-args`) is unchanged.
- Change Guidance: the transport branch is in `reviewer-workstation/post-verdict.mjs`; gate
  `post-verdict-net-transport`. The release-CI announce under live-only (no net peer in CI; the committed signed
  verdict is the durable record) + deprecating/removing the Discussion transport are the NEXT increments
  ([[ADR-0043]] Consequences). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0043]]
- **Tests:** [[T-063]]
- **RTM statement:** The system shall let the reviewer-workstation verdict announcer (post-verdict.mjs) select the transport -- GitHub Discussion (default) or the live-only lbabus net TCP bus (opt-in via COLLAB_TRANSPORT/NET_HOSTS) -- so a signed verdict announces via net send with the same semantic type when configured, and a fail-closed gate proves the argv under both transports.
- **Code references:**
  - [reviewer-workstation/post-verdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/post-verdict.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0043]] post-verdict transport selection: post-verdict.mjs reads COLLAB_TRANSPORT/NET_HOSTS -> net emits net send --hosts --type <RESOLVED/...> --task <component>-release-<version> --message-file <verdict> (net envelope has no priority/ref -- in the verdict JSON), else the Discussion post argv (with priority/ref); --print-args/--dry-run/post honor it. Discussion stays the default so the release CI (which calls --print-args) is unchanged. Gate post-verdict-net-transport runs --print-args under both transports + asserts the argv. Off-Discussions step 4; release-CI announce decision + Discussion removal deferred.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
