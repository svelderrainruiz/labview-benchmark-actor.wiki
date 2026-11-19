# LBA-REQ-020: Bidirectional release sign-off

## Governed requirement

- **Requirement:** The system shall block a component release from publishing until both the WIN and LINUX planes have recorded an agreed sign-off for that exact component version.
- **Rationale:** A shared release (the `collab-cli` bus binary or the VS Code extension `.vsix`) is co-owned by both planes, so letting either plane publish unilaterally would ship an unreviewed change; each component's release workflow therefore fails closed until both planes commit an explicit `agreed:true` sign-off for the exact version.
- **Fit criterion:** `verify-release-agreement.mjs` reads `tools/release-governance/release-agreement.json` (`release-agreement@v2`) and exits 0 only when every required plane (WIN, LINUX) records `agreed:true` for the `<component, version>`, exits 1 fail-closed on a missing / withheld / unparseable sign-off, and exits 2 on a usage error; both `extension-release.yml` and `collab-cli-release.yml` run it before their publish job.
- **Verification:** Run `node tools/release-governance/verify-release-agreement.mjs <version>` (and `--component extension <version>`); each release workflow gates its publish job on the gate's exit 0.

## Specification

- Status: Proven
- Area: CM / release governance (bidirectional WIN<->LINUX plane sign-off)
- Statement: The system shall block a component release from publishing until
  both the WIN and LINUX planes have recorded an agreed sign-off for that exact
  component version.
- Rationale: A shared release — the `collab-cli` bus binary (`collab-cli-vX.Y.Z`)
  or the VS Code extension `.vsix` (`ext-vX.Y.Z`) — is co-owned by both planes.
  Letting either plane publish unilaterally would ship an unreviewed change, so
  each component's release workflow fails closed until both planes commit an
  explicit `agreed:true` sign-off for the exact version.
- Acceptance Criteria:
  - `verify-release-agreement.mjs` reads `tools/release-governance/release-agreement.json`
    (`release-agreement@v2`) and exits 0 only when every required plane (WIN and
    LINUX) records `agreed:true` for the `<component, version>` being published.
  - The gate fails closed: it exits 1 on a missing, withheld (`agreed:false`), or
    unparseable sign-off, and exits 2 on a usage error, so an absent ledger never
    reads as consent.
  - `<version>` accepts the bare SemVer or the tagged form (`collab-cli-vX.Y.Z` /
    `ext-vX.Y.Z`); the default component is `collab-cli` and `--component <name>`
    selects another (e.g. `extension`).
  - Gated in CI: both `.github/workflows/extension-release.yml` and
    `.github/workflows/collab-cli-release.yml` run the gate before their publish
    job, so neither plane can unilaterally ship a shared release.
- Change Guidance: Keep the gate fail-closed and keep both release workflows
  calling it before publish. New required planes extend `requiredPlanes`. Authored
  under the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-020]]
- **RTM statement:** The system shall block a component release from publishing until both the WIN and LINUX planes have recorded an agreed sign-off for that exact component version.
- **Code references:**
  - [tools/release-governance/verify-release-agreement.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/verify-release-agreement.mjs)
  - [tools/release-governance/record-release-agreement.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/record-release-agreement.mjs)
  - [tools/release-governance/record-release-agreement.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/record-release-agreement.selftest.mjs)
  - [tools/release-governance/release-agreement.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/release-agreement.json)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [.github/workflows/collab-cli-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/collab-cli-release.yml)

### RTM notes

Bidirectional WIN<->LINUX release sign-off (release-agreement@v2): a shared-component publish (collab-cli-vX.Y.Z bus CLI or ext-vX.Y.Z .vsix) is blocked until BOTH planes record agreed:true for the exact <component,version>; the gate fails closed (exit 1) on a missing/withheld/unparseable sign-off, exit 2 on usage, so an absent ledger never reads as consent. Wired before the publish job in both extension-release.yml + collab-cli-release.yml; the committed ledger already carries co-signed collab-cli releases (0.12.0/0.13.0). verifyReleaseAgreement is exported so the turnkey recorder record-release-agreement.mjs (issue #419) can insert a release entry as a minimal structured edit (refuses to clobber) and fail closed unless both agreement + visual gates pass, replacing hand-edited JSON; record-release-agreement.selftest.mjs proves the recorder. Authored 2026-08-01 (test->requirement mapping directive), homing tools/release-governance/verify-release-agreement.mjs.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
