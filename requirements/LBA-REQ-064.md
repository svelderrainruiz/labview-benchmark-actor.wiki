# LBA-REQ-064: Drop the release-CI GitHub-Discussion verdict announce

## Governed requirement

- **Requirement:** The system shall NOT announce the reviewer verdict to a GitHub Discussion from the release publish workflow -- the durable record of the human PASS is the committed signed verdict (release-agreement visualReview, keyless counter-signed); under the live-only net model CI has no bus peer -- so a fail-closed gate proves the publish workflow carries no GitHub-Discussion announce.
- **Rationale:** [[ADR-0038]] had the release CI announce the verdict to a GitHub Discussion; under live-only ([[ADR-0040]]) CI has no net peer + the committed verdict is already durable, so the CI announce is dropped.
- **Fit criterion:** The Set up .NET + Announce steps are removed from extension-release.yml; the committed verdict (staged + keyless counter-signed) is the durable record; off-CI live announce stays via post-verdict.mjs/extension over net.
- **Verification:** Gated by `release-no-discussion-announce` (the workflow carries no dotnet-run-LbaBus / announce step + keeps the keyless counter-sign).

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0044]] -- drop the release-CI Discussion announce, off GitHub Discussions step 5)
- Statement: The system shall NOT announce the reviewer verdict to a GitHub Discussion from the release publish
  workflow -- the durable record of the human PASS is the committed signed verdict (release-agreement
  `visualReview`, keyless counter-signed); under the live-only net model CI has no bus peer -- so a fail-closed
  gate proves the publish workflow carries no GitHub-Discussion announce.
- Rationale: [[ADR-0038]] had the release CI announce the signed verdict to the `lbabus` GitHub-Discussion bus. The
  off-Discussions migration ([[ADR-0040]]..0043) moved coordination onto the live-only `net` bus, but CI runs in
  ephemeral Actions with no persistent `net` peer -- a net announce there has no listener. The human PASS is
  already durably recorded as the committed signed verdict (gated by verify-visual-review + keyless
  counter-signed), so the CI announce is redundant + is dropped.
- Acceptance Criteria:
  - The `Set up .NET` + `Announce the reviewer verdict on the coordination bus` steps are removed from
    `.github/workflows/extension-release.yml`; the publish pipeline touches no GitHub Discussion.
  - The committed signed verdict (staged for keyless counter-sign + committed in the release-agreement) remains
    the durable record; `verify-visual-review` still gates the release.
  - Off-CI, the live announce stays available via `post-verdict.mjs`/the extension over `net` ([[ADR-0041]]/0043).
- Change Guidance: the removal is in `.github/workflows/extension-release.yml`; gate
  `release-no-discussion-announce`. Supersedes the CI-announce portion of [[ADR-0038]]/LBA-REQ-058. The FINAL step
  -- deprecating + removing the Discussion transport (Program.cs + GraphQL) + the CI mock GraphQL harness -- is
  deferred ([[ADR-0044]] Consequences). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0044]]
- **Tests:** [[T-064]]
- **RTM statement:** The system shall NOT announce the reviewer verdict to a GitHub Discussion from the release publish workflow -- the durable record of the human PASS is the committed signed verdict (release-agreement visualReview, keyless counter-signed); under the live-only net model CI has no bus peer -- so a fail-closed gate proves the publish workflow carries no GitHub-Discussion announce.
- **Code references:**
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [[ADR-0044]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0044]] drop the release-CI Discussion announce: the Set up .NET + Announce-the-reviewer-verdict steps are removed from extension-release.yml (no dotnet run LbaBus, no lbabus post to a GitHub Discussion in the publish pipeline); the committed signed verdict (release-agreement visualReview, staged for keyless counter-sign + Fulcio/rekor) is the durable record + verify-visual-review still gates the release; off-CI the live announce stays via post-verdict.mjs/extension over net ([[ADR-0041]]/0043). Supersedes the CI-announce portion of [[ADR-0038]]/LBA-REQ-058. Gate release-no-discussion-announce. Off-Discussions step 5; Discussion-transport removal deferred.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
