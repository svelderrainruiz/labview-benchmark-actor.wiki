# LBA-REQ-067: Remove the GitHub-Discussion transport from the lbabus CLI

## Governed requirement

- **Requirement:** The system shall NOT expose a GitHub-Discussion coordination transport from the `lbabus` CLI -- the `init`/`post`/`poll`/`wait`/`delta` subcommands and the GraphQL Discussion client are removed (GitHubGraphQL keeps only the REST release-tag + issue-comment calls for `selfcheck`/`defect`), leaving the live-only `lbabus net` TCP bus as the sole coordination transport -- so a fail-closed gate proves the CLI carries no Discussion transport.
- **Rationale:** Step 7 ([[ADR-0046]]) made the product net-only, leaving the CLI's Discussion commands dead. Removing them + the GraphQL client completes the off-Discussions teardown; GitHubGraphQL was shared with selfcheck (release tags) + defect (issue comment), which stay on REST.
- **Fit criterion:** Program.cs drops init/post/poll/wait/delta + EnforceVersionOrNull + ParseAll/SeedBody/Eq/Dur; GitHubGraphQL is REST-only; Config drops Category/Title/AgentId/Counterpart/AddressesMe; the 12 discussion/version-guard ci cases are retired.
- **Verification:** dotnet build + a CLI smoke test (removed cmds exit 1; net intact); gated by `cli-no-discussion-transport`.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0047]] -- remove the CLI Discussion transport, off GitHub Discussions step 8 / final)
- Statement: The system shall NOT expose a GitHub-Discussion coordination transport from the `lbabus` CLI -- the
  `init`/`post`/`poll`/`wait`/`delta` subcommands and the GraphQL Discussion client are removed (GitHubGraphQL
  keeps only the REST release-tag + issue-comment calls for `selfcheck`/`defect`), leaving the live-only
  `lbabus net` TCP bus as the sole coordination transport -- so a fail-closed gate proves the CLI carries no
  Discussion transport.
- Rationale: step 7 ([[ADR-0046]]) made the coordination product surface net-only, leaving the CLI's own Discussion
  commands (init/post/poll/wait/delta) reachable by nothing in the product. This final step removes them + the
  GraphQL Discussion client, completing the off-Discussions migration (steps 1-8). GitHubGraphQL.cs was shared:
  selfcheck reads release tags (REST) + defect appends an issue comment (REST) -- those keepers stay.
- Acceptance Criteria:
  - `Program.cs` no longer dispatches `init`/`post`/`poll`/`wait`/`delta` (the `Cmd*` methods + help entries +
    the `EnforceVersionOrNull` guard + the `ParseAll`/`SeedBody`/`Eq`/`Dur` helpers are gone); `version`/
    `capabilities`/`selfcheck`/`grep`/`defect`/`net`/`resource`/`agents`/`docs` remain.
  - `GitHubGraphQL.cs` is REST-only (drops the Discussion records + `Query`/`ResolveContext`/`FindDiscussion`/
    `CreateDiscussion`/`EnsureDiscussion`/`ListComments`/`AddComment`; keeps `ListReleaseTags` + `AddIssueComment`);
    `Config.cs` drops the discussion-only fields (`Category`/`Title`/`AgentId`/`Counterpart`/`AddressesMe`).
  - The 12 discussion / version-guard ci cases are retired (the grep + defect + runner-meta cases remain); the
    build + a CLI smoke test verify the removal.
- Change Guidance: the removal is in tools/collab-cli/{Program.cs, GitHubGraphQL.cs, Config.cs} + the ci cases;
  gate `cli-no-discussion-transport`. A doc/cleanup follow-up (step 8b) sweeps the stale docs (collab-cli
  README/AGENTS.md, ci/README.md, docs/mcp-tools.md, reviewer-manual-test-plan.md, root README.md) + trims the
  ci mock's vestigial GraphQL/release handlers + retires experiments/ollama-bus/bus-agent.mjs -- none block a
  gate. Completes the off-Discussions migration. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0047]]
- **Tests:** [[T-067]]
- **RTM statement:** The system shall NOT expose a GitHub-Discussion coordination transport from the lbabus CLI -- the init/post/poll/wait/delta subcommands and the GraphQL Discussion client are removed (GitHubGraphQL keeps only the REST release-tag + issue-comment calls for selfcheck/defect), leaving the live-only lbabus net TCP bus as the sole coordination transport -- so a fail-closed gate proves the CLI carries no Discussion transport.
- **Code references:**
  - [tools/collab-cli/Program.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Program.cs)
  - [tools/collab-cli/GitHubGraphQL.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/GitHubGraphQL.cs)
  - [tools/collab-cli/Config.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Config.cs)
  - [tools/collab-cli/ci/cases](https://github.com/svelderrainruiz/labview-benchmark-actor/tree/develop/tools/collab-cli/ci/cases)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0047]] remove the CLI Discussion transport (off-Discussions step 8, final): Program.cs drops init/post/poll/wait/delta + the EnforceVersionOrNull version guard + ParseAll/SeedBody/Eq/Dur; GitHubGraphQL is REST-only (drops Query/ResolveContext/FindDiscussion/CreateDiscussion/EnsureDiscussion/ListComments/AddComment + the DiscussionRef/DiscussionComment records; keeps ListReleaseTags for selfcheck + AddIssueComment for defect); Config drops Category/Title/AgentId/Counterpart/AddressesMe; the 12 discussion/version-guard ci cases are retired (grep+defect+runner-meta remain). The live-only lbabus net TCP bus is the sole coordination transport. dotnet build + a CLI smoke test verify it; gate cli-no-discussion-transport. Doc sweep + mock trim + ollama-bus retirement deferred to step 8b (no gate impact). Completes the off-Discussions migration.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
