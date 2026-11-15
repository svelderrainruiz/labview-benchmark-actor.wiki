# LBA-REQ-093: The Node-version-pinned reproducible package (reviewed Node equals shipped Node)

## Governed requirement

- **Requirement:** The system shall pin the exact Node.js version that packages the `.vsix` in a repo-root `.nvmrc` sourced by every release-path workflow, so a fail-closed gate proves the reviewed build and the CI publish build use the identical Node version and cannot drift across a Node minor.
- **Rationale:** [[LBA-REQ-085]]/086 make the `.vsix` byte-reproducible within a Node major, but the packaged bytes are reproducible only within an EXACT Node version -- a Node minor can perturb them -- and every release-path workflow pinned `node-version: '24'`, which floats to the latest 24.x in the runner cache, so a future minor could silently drift CI's sha from the reviewed sha and re-break the reviewed==shipped gate at publish, the most expensive place to find it.
- **Fit criterion:** A repo-root `.nvmrc` pins the exact version (`24.19.0`); `extension-release.yml`, `vsix-cross-plane-repro.yml`, and `acg-cross-plane-corroboration.yml` source it via `node-version-file: .nvmrc` (no floating literal); `lba release-preflight` asserts the local Node equals `.nvmrc`.
- **Verification:** The gate `release-path-node-pinned` proves `.nvmrc` pins an exact version and every release-path workflow sources it (pinning no floating literal), and the `scripts/lba.mjs` selftest proves the exact-version preflight (an equal Node clears, a later 24.x fails).

## Specification

- Status: Proven
- Area: Packaging / boundary ([[ADR-0076]] -- the Node-version-pinned reproducible `.vsix`, issue #408)
- Statement: The system shall pin the exact Node.js version that packages the `.vsix` in a repo-root `.nvmrc`
  sourced by every release-path workflow, so a fail-closed gate proves the reviewed build and the CI publish
  build use the identical Node version and cannot drift across a Node minor.
- Rationale: [[LBA-REQ-085]] (timestamp pin) and [[LBA-REQ-086]] (cross-plane metadata + LF) make the `.vsix`
  byte-reproducible, but only WITHIN an exact Node version: the packaged bytes are a function of the toolchain, and
  a Node minor can perturb them. Every release-path workflow used `actions/setup-node@v5` with `node-version: '24'`,
  which resolves to whatever latest 24.x is in the runner tool cache at run time. The reviewed sha is built locally
  on a fixed 24.x; if CI later floats to a different 24.x whose bytes differ, the reviewed==shipped gate
  (`reviewed-vsix-matches-shipped`, [[LBA-REQ-085]]) fails at publish -- the most expensive place to discover it. The
  1.1.0 lesson (a node-22 review vs a node-24 publish producing different shas) is folded into
  `lba release-preflight`, but the residual minor-drift risk needed a committed pin.
- Acceptance Criteria:
  - A repo-root `.nvmrc` pins the EXACT release Node version (e.g. `24.19.0`), not a major.
  - `.github/workflows/extension-release.yml`, `.github/workflows/vsix-cross-plane-repro.yml`, and
    `.github/workflows/acg-cross-plane-corroboration.yml` each source Node via `node-version-file: .nvmrc` and pin
    no floating `node-version:` literal, so the local reviewed build and the CI publish build resolve the same Node.
  - `lba release-preflight X.Y.Z` fails closed when the local Node version does not equal `.nvmrc` (an exact-version
    check that supersedes the node-major check when `.nvmrc` is present).
  - The gate `release-path-node-pinned` (`verify-local-gates`) proves offline that `.nvmrc` pins an exact version
    and every release-path workflow sources it from `.nvmrc` with no floating literal; the `scripts/lba.mjs`
    selftest proves the exact-version preflight (an equal Node clears, a later 24.x minor fails).
- Change Guidance: to bump the pinned Node, edit `.nvmrc` to the new exact `X.Y.Z`, re-run `npm run package` to
  confirm the reviewed sha still matches CI, and re-run the cross-plane byte-repro grid; no workflow edits are
  needed (the pin is the single source). The pin + bump procedure is documented in
  `docs/release/release-procedure.md` + `docs/release/release-runbook.md`. Filed as issue #408 while driving the
  1.1.1 Marketplace publish; authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.1 Packaging / boundary in [[Architecture-Packet]]
- **Decisions:** [[ADR-0076]]
- **Tests:** [[T-093]]
- **RTM statement:** The system shall pin the exact Node.js version that packages the `.vsix` in a repo-root `.nvmrc` sourced by every release-path workflow, so a fail-closed gate proves the reviewed build and the CI publish build use the identical Node version and cannot drift across a Node minor.
- **Code references:**
  - [.nvmrc](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.nvmrc)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [.github/workflows/vsix-cross-plane-repro.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/vsix-cross-plane-repro.yml)
  - [.github/workflows/acg-cross-plane-corroboration.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/acg-cross-plane-corroboration.yml)
  - [scripts/lba.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/lba.mjs)
  - [[Release-Procedure]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0076]] (issue #408) the Node-version pin (third leg of reproducibility after [[LBA-REQ-085]] timestamp pin + [[LBA-REQ-086]] cross-plane metadata/LF): the .vsix is byte-reproducible only within an EXACT Node version -- a Node minor can perturb the packaged bytes -- and every release-path workflow pinned node-version:'24', which floats to the latest 24.x in the runner cache, so a future minor could silently drift CI's sha from the locally-reviewed sha and re-break reviewed==shipped (reviewed-vsix-matches-shipped, [[LBA-REQ-085]]) at publish. A repo-root .nvmrc pins the exact version (24.19.0); extension-release.yml, vsix-cross-plane-repro.yml, and acg-cross-plane-corroboration.yml each source Node via node-version-file: .nvmrc with no floating literal; lba release-preflight upgrades its node-major check to an exact-version check that asserts the local Node equals .nvmrc when present. Gate release-path-node-pinned proves (offline) .nvmrc pins an exact version + every release-path workflow sources it (no floating literal); scripts/lba.mjs selftest proves the exact-version preflight (an equal Node clears, a later 24.x minor fails). The pin + bump procedure is documented in docs/release/release-procedure.md + docs/release/release-runbook.md. Filed while driving the 1.1.1 Marketplace publish; singular-requirement directive (one shall).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
