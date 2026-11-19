# LBA-REQ-071: Enforce the composite release decision in the extension release workflow

## Governed requirement

- **Requirement:** The extension release workflow shall block publishing a `.vsix` unless a committed composite release-decision proves BOTH gates pass for the tagged candidate version -- the `agreement` job runs `verify-composite-release.mjs` (fail-closed) and the publish `release` job depends on `agreement` -- so no extension release publishes without the bound composite decision ([[LBA-REQ-070]]).
- **Rationale:** [[LBA-REQ-070]]/ADR-0051 GOVERNED the composite decision as a committed receipt + a CI gate, but that only proved the pattern in the local-gate suite; nothing BLOCKED a real publish. extension-release.yml already enforces the plane agreement + the human visual verdict in its agreement job (release needs agreement); the composite decision was not yet in that chain.
- **Fit criterion:** `verify-composite-release.mjs` REUSES the gated composite `validateReceipt` to require the committed receipt to name the tagged candidate + be proven (exit 0 clear / 1 fail-closed); the extension-release.yml agreement job runs it after verify-visual-review; the release job `needs: [build, agreement]`.
- **Verification:** The gate `composite-release-enforced` asserts (offline) the CLI clears ext 0.5.0 + fails closed for a version with no decision, and that extension-release.yml wires the CLI in the publish-gating agreement job.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0052]] -- enforce the composite release decision, off GitHub Discussions -- productized)
- Statement: The extension release workflow shall block publishing a `.vsix` unless a committed composite
  release-decision proves BOTH gates pass for the tagged candidate version -- the `agreement` job runs
  `verify-composite-release.mjs` (fail-closed) and the publish `release` job depends on `agreement` -- so no
  extension release publishes without the bound composite decision ([[LBA-REQ-070]]).
- Rationale: [[LBA-REQ-070]] ([[ADR-0051]]) GOVERNED the composite decision (machine + human gates, bound to one
  net-staged candidate) as a committed receipt + a CI gate, but that only proves the PATTERN in the local-gate
  suite; nothing BLOCKED a real publish. `extension-release.yml` already enforces the WIN<->LINUX plane agreement
  (`verify-release-agreement.mjs`) + the human visual verdict (`verify-visual-review.mjs`) in its `agreement`
  job, with `release` `needs: [build, agreement]`; the composite decision was not yet in that publish-gating chain.
- Acceptance Criteria:
  - `tools/release-governance/verify-composite-release.mjs --component <name> <version>` REUSES the gated composite
    `validateReceipt` and requires the committed composite receipt to NAME the tagged candidate AND be a proven
    composite decision; it exits 0 (cleared to publish) or 1 (fail-closed) -- e.g. a version with no matching
    proven decision is blocked.
  - `extension-release.yml`'s `agreement` job runs `verify-composite-release.mjs --component extension <version>`
    (after `verify-visual-review`), and the `release` (publish) job `needs: [build, agreement]`, so the composite
    decision gates the publish.
  - The gate `composite-release-enforced` proves both DETERMINISTICALLY (no network): the CLI clears the
    committed ext 0.5.0 candidate + fails closed for a version with no decision, and the workflow wires the CLI in
    the publish-gating agreement job.
- Change Guidance: the enforcement CLI is `tools/release-governance/verify-composite-release.mjs` (REUSES
  `reviewer-workstation/composite-release-decision.mjs`); the workflow step is in
  `.github/workflows/extension-release.yml`; gate `composite-release-enforced` in `verify-local-gates`. A future
  release adds its own committed composite receipt before it can publish. Authored under the singular-requirement
  directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0052]], [[ADR-0073]]
- **Tests:** [[T-071]]
- **RTM statement:** The extension release workflow shall block publishing a .vsix unless a committed composite release-decision proves BOTH gates pass for the tagged candidate version -- the agreement job runs verify-composite-release.mjs (fail-closed) and the publish release job depends on agreement -- so no extension release publishes without the bound composite decision ([[LBA-REQ-070]]).
- **Code references:**
  - [tools/release-governance/verify-composite-release.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/release-governance/verify-composite-release.mjs)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [reviewer-workstation/composite-release-decision.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0052]] enforce the composite release decision: verify-composite-release.mjs REUSES the gated composite validateReceipt ([[LBA-REQ-070]]) to require the committed composite receipt to name the tagged <component,version> + be proven (exit 0 clear / 1 fail-closed); extension-release.yml's agreement job runs it after verify-visual-review, and the release (publish) job needs [build, agreement], so the composite decision GATES the publish. The gate composite-release-enforced proves (offline, deterministic) the CLI clears ext 0.5.0 + fails closed for a version with no proven decision, and that extension-release.yml wires the CLI in the publish-gating agreement job. Completes the release-gate arc: machine quorum (027) + human visual (057) + net stage (068) + stage-sign-announce binding (069) + machine+human composite (070) + the enforced publish gate (071). Only runs on ext-v* tags / workflow_dispatch (not PR CI); a future release adds its own composite receipt.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
