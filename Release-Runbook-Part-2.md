# Release runbook — labview-benchmark-actor (concrete, agent-executable) (part 2 of 2)

## 7. Publish

1. Dispatch `.github/workflows/extension-release.yml` (`workflow_dispatch`,
   `-f version=X.Y.Z -f publish_marketplace=false`, `--ref main`). The `agreement` job runs
   `tools/release-governance/verify-composite-release.mjs --component extension X.Y.Z` and blocks
   the publish unless the committed composite decision proves both gates for the tagged
   candidate. This first dispatch stages signed assets and does not publish to Marketplace.
2. Confirm reviewed == shipped: `scripts/verify-published-vsix.mjs` asserts the CI-built
   `.vsix` sha256 equals the reviewed `vsixSha256`.
3. Cut the canonical immutable GitHub Release from the signed artifact: download the
   `ext-vsix-signed-X.Y.Z` build artifact, then
   `gh release create ext-vX.Y.Z <assets> --notes-file <changelog section> --target main`
   (an authorized bypass token is needed to push the protected `ext-v*` tag).
4. Dispatch the workflow again with
   `-f version=X.Y.Z -f publish_marketplace=true --ref ext-vX.Y.Z`. Its `publish` job waits for the
   operator to approve the `marketplace` environment deployment, downloads the canonical release VSIX,
   requires its SHA-256 to equal the staged VSIX, then publishes it with `vsce publish --oidc`
   (Trusted Publishing; no stored PAT). A tag cut before Trusted Publishing still carries the PAT
   workflow, so publish such a release with `--ref main`; the SHA-256 check still binds the upload to
   the canonical release asset.


## 8. Close out

1. Back-merge the release tip to `develop` with `--no-ff` (issue #417) so the version
   bump, receipt, and agreement return to integration.
2. Assert `git merge-base --is-ancestor <release-tip> main` **and** `… develop` — the
   release tip is an ancestor of both, so the planes stay in sync.
3. Re-check the Marketplace listing (the gallery API lags a few minutes) with
   `npm run lba -- release-verify-published X.Y.Z`. It also requires every listing link,
   Issues (`Links.Support`) included, to name the canonical repository (#56), and it downloads the VSIX the
   Marketplace serves and the `ext-vX.Y.Z` GitHub Release asset and requires both to equal the reviewed artifact
   (the signed visual-verdict target in `release-agreement.json`, #71). A successful query records
   `~/lba-vm-share/marketplace-verification-X.Y.Z.json` with the three hashes, allowing the resumable driver to
   recognize phase 13 only after the required release-tip back-merge to `develop` is also
   proven. Record the closeout in the regenerated `docs/testing/test-report.md` counts.


## Artifact + credential map

| Item | Location |
| --- | --- |
| Node pin | `.nvmrc` (sourced by every release-path workflow) |
| Cross-plane attestation | `~/lba-vm-share/attestation-X.Y.Z.json` (host) |
| WIN staging net frame | `~/lba-vm-share/staged-frame-WIN-X.Y.Z.json` (host) |
| Signed visual verdict | `~/lba-vm-share/visual-verdict-X.Y.Z.json` (host) |
| Marketplace verification | `~/lba-vm-share/marketplace-verification-X.Y.Z.json` (host) |
| Composite receipt (committed) | `reviewer-workstation/composite-release-decision-receipt.json` |
| Release agreement (committed) | `tools/release-governance/release-agreement.json` |
| Marketplace publish credential | none stored: Trusted Publishing policy on the `svelderrainruiz` publisher for `extension-release.yml` + environment `marketplace` |
| `ext-v*` tag push | an authorized bypass token (protected tag) |

---

Generated from [docs/release/release-runbook.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/release/release-runbook.md) on `develop`. Edit the source in the repository, not this page.

