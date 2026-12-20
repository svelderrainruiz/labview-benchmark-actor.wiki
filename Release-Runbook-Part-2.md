# Release runbook — labview-benchmark-actor (concrete, agent-executable) (part 2 of 2)

## 5. Seal — receipt + agreement

1. **Composite receipt.** Assemble the composite release-decision receipt with the actual
   assembler, writing `reviewer-workstation/composite-release-decision-receipt.json`:

   ```
   node reviewer-workstation/assemble-composite.mjs \
     --component extension --version X.Y.Z --commit <candidate-commit> \
     --vsix256 <candidate-vsix-sha256> \
     --attestation ~/lba-vm-share/attestation-X.Y.Z.json \
     --quorum-signoff ~/lba-vm-share/quorum-signoff-X.Y.Z.json \
     --visual-verdict ~/lba-vm-share/visual-verdict-X.Y.Z.json \
     --staged-frame ~/lba-vm-share/staged-frame-WIN-X.Y.Z.json \
     --out reviewer-workstation/composite-release-decision-receipt.json
   ```

   The committed `candidate.version == X.Y.Z` is the **single source of truth** for the
   enforced version (issue #416) — no gate file hardcodes a version, so the bump touches
   only this receipt (+ `package.json` + `CHANGELOG.md`).
2. **Record the agreement.** Instead of hand-editing JSON, run the recorder (issue #419):

   ```
   node tools/release-governance/record-release-agreement.mjs \
     --component extension --version X.Y.Z --commit <sha> \
     --linux-note "Cross-plane corroboration run <run-id> and attestation <attestation-digest> passed; repro run <repro-run-id> reproduced <vsix-sha256>" \
     --win-note "..." \
     --visual-verdict ~/lba-vm-share/visual-verdict-X.Y.Z.json
   ```

   It inserts the `components.extension.releases.<version>` entry (both planes
   `agreed:true` + the embedded signed `visualReview`) as a minimal structured edit into
   `tools/release-governance/release-agreement.json`, refuses to clobber an existing version, and
   fails closed unless `tools/release-governance/verify-release-agreement.mjs` +
   `tools/release-governance/verify-visual-review.mjs` both pass for that version.

   **Which attestation digest to cite.** `<attestation-digest>` is the attestation's own `digest` field. That is
   the value the stage command put into the signed verdict's `attestation-sha256` evidence. Do not cite the
   SHA-256 of the attestation file's bytes, which is a different value for the same attestation. The recorder
   refuses, and writes nothing, when either note cites a 64-hex value that the signed verdict does not bind: an
   evidence `ref` or `target.vsixSha256` (#238). The 3.1.0 LINUX note cites the file hash (`718a0c72…`); it stays
   as recorded.
   These two generated sealing receipts are release evidence, not product-component source;
   the precommit version classifier therefore permits their post-signing update without
   forcing a new extension or `lbabus` identity.
3. **Preflight.** `npm run lba -- release-preflight X.Y.Z` must be all green: it asserts
   the local node equals `.nvmrc`, `package.json` + `CHANGELOG.md` are at `X.Y.Z`, the
   composite receipt `candidate.version == X.Y.Z`, and the live publish gates clear. Both preflight and
   the workflow's `agreement` job run `scripts/verify-reviewer-infrastructure.mjs` against the sealed
   candidate. A pass proves the signed verdict commits to the public digest, not that the infrastructure
   matches the receipt. Published releases are not re-checked.
   The visual key must have `validFrom` and `validThrough` both equal to `X.Y.Z` and the `visual`
   purpose. Ranges are insufficient for this gate. Supply stable versions without leading zeros;
   pre-release versions and duplicate JSON member names are rejected.


## 6. Reconcile + merge to main

1. Merge `origin/main` into the release branch to absorb any divergence (issue #417),
   resolving the sealing files (`reviewer-workstation/composite-release-decision-receipt.json`,
   `tools/release-governance/release-agreement.json`) with `--ours`; verify no main-unique commit
   is lost.
2. Open the PR to `main` and merge with `--no-ff` (never squash a release), so
   `main` ↔ `develop` never diverge (`docs/cm/cm-plan.md`).
3. After the back-merge to `develop`, verify shared lineage:
   `node experiments/release/verify-release-lineage.mjs --check` (fails closed if any `ext-v*`
   tag is not an ancestor of BOTH `main` and `develop`, issue #417). If a prior release diverged
   and `develop` already carries its content, reconcile with `git merge -s ours origin/main`
   into `develop` (records shared ancestry without changing develop's tree).


## 7. Publish

1. Dispatch `.github/workflows/extension-release.yml` (`workflow_dispatch`,
   `-f version=X.Y.Z -f publish_marketplace=false`, `--ref main`). The `agreement` job runs
   `tools/release-governance/verify-composite-release.mjs --component extension X.Y.Z` and blocks
   the publish unless the committed composite decision proves both gates for the tagged
   candidate. This first dispatch stages signed assets and does not publish to Marketplace.
2. Confirm reviewed == shipped: `scripts/verify-published-vsix.mjs` asserts the CI-built
   `.vsix` sha256 equals the reviewed `vsixSha256`.
3. Cut the canonical immutable GitHub Release from the signed artifact: push the SSH-signed tag
   `ext-vX.Y.Z`, download the `ext-vsix-signed-X.Y.Z` build artifact, then
   `npm run lba -- release-cut-github X.Y.Z --dir <artifact dir> --approval <comment id> --create`. The cut creates
   the release as a **draft** with every asset, the attestation (`~/lba-vm-share/attestation-X.Y.Z.json`, or
   `--attestation <path>`) among them, checks the draft's assets against the local files and publishes the draft
   last: a published release of this repository is immutable on GitHub, so no asset can be added afterwards, and
   the tag of a deleted immutable release never carries a release again (a version whose tag name is lost is
   released as the next patch version; 3.2.0 was so replaced by 3.2.1). A local model approves this tag cut, as the
   section "Approval of every deployment" below states. `--approval <comment id>` names the comment on the release
   pull request that holds the approval of this cut; the cut reads it back before it creates anything and writes the
   approval section of the release notes itself, after the notes of `--notes-file <path>` when they are given. It
   refuses a comment whose `VERDICT: APPROVE` line does not name the approved commit (the tag's commit or an
   ancestor of it), the sha256 of the package among the assets and the destination `GitHub release ext-vX.Y.Z`.
   The push of the tag starts `extension-release.yml`, which
   re-validates the tagged commit and creates no release: it must not race the cut (a draft is invisible to
   `gh release view <tag>`, and the fallback create of that run published 3.2.1 beside the draft, without its
   attestation; 3.2.1 is so replaced by 3.2.2). The cut refuses a tag that already
   carries a published release, creates no second asset of one name, and reads the tag back after the publish:
   the release that resolves the tag must be the checked draft, with every local asset.
4. Dispatch the workflow again with
   `-f version=X.Y.Z -f publish_marketplace=true --ref ext-vX.Y.Z`. Its `publish` job waits for the
   `marketplace` environment deployment to be approved (a protection rule of the operator's GitHub account that
   keeps its required reviewer; the approval is given, in his name and without his hand, by
   `tools/lba_marketplace_approve.py` of ecosystem-ops with the local model's verdict line for that candidate and
   the Marketplace destination, as the section "Approval of every deployment" below states), downloads the
   canonical release VSIX,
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
| `ext-v*` tag push | a local model's approval (it approves every LBA deployment, the tag cut included; the `marketplace` environment's protection rule is the operator's, and its pending deployment is approved by `tools/lba_marketplace_approve.py` of ecosystem-ops with that approval's verdict line) |
| Reviewer keys (Sandbox) | `%USERPROFILE%\lba-reviewer\secret\X.Y.Z\` (owner-only ACL; read-only map) |
| Sandbox results | `D:\lba-release\X.Y.Z\results\` |


## Approval of every deployment

Decided by the operator on 20 December 2026: **a local model approves every LBA deployment, the tag cut included.**
No person's approval is asked for or waited for at a gate of this runbook, the Marketplace publication included
(the operator's word of the same day: the Marketplace approval is fully autonomous).

- **A local model** is a model that runs on the operator's own machines (the laptop or the workstation, through the
  local Ollama), never a hosted or a paid one. In the ecosystem it is the local judge of the ecosystem-ops repository,
  which reviews a change from measured facts and prints one verdict line.
- **What it approves:** the exact candidate, named by its commit and by the sha256 of its package, and the exact
  destination. One approval covers one candidate and one destination; it is never carried over to another commit,
  another package or another destination.
- **When:** before the tag cut of step 7, before the GitHub release is published, before the Marketplace publication
  of step 7, and before every install, the lab included.
- **How it is recorded:** the verdict line, with the commit, the sha256 of the package and the destination it names,
  is posted as a comment on the release pull request before the tag is cut. The notes of a release an agent cut say
  that a local model approved the deployment, the agent signed, the local judge judged, and no person reviewed the
  panels: the cut writes that section of the notes itself from the approval comment (`--approval`), so the notes
  never depend on the agent's memory.
- **What stops the release:** a verdict that is not an approval, a local model that cannot be reached, or a candidate
  whose facts the model was not given. Nothing is cut, published or installed until the same candidate is approved
  by a reachable local model.
- **What enforces it:** this procedure, and for the cut the tool. `scripts/lba.mjs release-cut-github` reads the
  approval comment back before it creates anything and refuses the cut when the comment does not approve this
  candidate and this destination (step 7.3). `extension-release.yml` still does not read the verdict: the workflow
  has no input for it, and the driver's phases 12 (`cut-gh-release`) and 13 (`publish-backmerge`) keep their plan
  kind. An input that refuses a dispatch without the verdict line is a follow-up, not part of this revision.
- **What stays the operator's:** the `marketplace` environment of the repository is a protection rule of his GitHub
  account, and it keeps its required reviewer as the enforcement point of the Marketplace publication. Its
  pending deployment is approved or rejected, in his name and without his hand, by
  `tools/lba_marketplace_approve.py` of ecosystem-ops (grant G44 of that repository): the tool measures nine
  checks of the run, the tag, the pending deployment, the release, the package digest, the reviewer verdict,
  the commit rule, the attestation and the local model's verdict line for that candidate and the Marketplace
  destination, and applies that line as the first line of the approval's comment; a failed check, or a
  report without a line, sends nothing. No person reviews it. The lead records each decision in the handoff
  of ecosystem-ops and informs the operator over ntfy; he may revert.

---

Generated from [docs/release/release-runbook.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/release/release-runbook.md) on `develop`. Edit the source in the repository, not this page.

