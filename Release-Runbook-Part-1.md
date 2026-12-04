# Release runbook — labview-benchmark-actor (concrete, agent-executable) (part 1 of 2)

> The **step-by-step, copy-pasteable** end-to-end sequence for a governed Marketplace
> release, captured verbatim from the 1.1.1 publish. The companion
> `docs/release/release-procedure.md` is the ISO/IEC/IEEE 15289 *procedure* (the
> normative "what + why"); this runbook is the concrete *how* — the exact commands,
> artifact locations, and ordering an operator or future agent runs. Every repo path
> named below in backticks resolves on disk (fail-closed via the
> `release-runbook-references-resolve` gate); the ephemeral staging artifacts live in
> `~/lba-vm-share/` on the operator host, **not** in the repo.
>
> The `lba release` orchestrator (issue #409) will eventually execute this runbook
> resumably, preflighting each gate; until then this file is the manual source of truth.


## 0. Prereqs

- **Build/review on the pinned node.** The published `.vsix` is byte-reproducible only
  within an exact node version, so the whole release path is pinned by the repo-root
  `.nvmrc` (issue #408). Run `nvm use` (or install that exact version) before packaging;
  the release-path workflows source it via `node-version-file: .nvmrc`.
- **Reviewer VM up.** The `actor` reviewer VM is running with the enrolled reviewer key
  present in the VM (issue #414), and the guest-side scripts under `reviewer-workstation/`
  are reachable.
- **Host credentials + share.** `~/.config/lba/vm-pass` holds the VM password; the shared
  drop folder `~/lba-vm-share` exists (staging artifacts land here).


## 1. Cut the candidate

1. Cut `release/X.Y.Z` from `develop` (GitFlow; only release/hotfix heads may target
   `main`).
2. Bump changed component versions and the extension in `release-components.json`, synchronize
   package/component sources, and stamp `## [X.Y.Z]` in `CHANGELOG.md`. The repository precommit
   hook requires these release metadata files to be staged in their final state.
   **From 1.6.7:** the release operator checks the full reviewer infrastructure receipt against the
   selected baseline in private, before signing. Hash the exact retained receipt bytes with SHA-256.
   Put only the [three-field record](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/release/reviewer-infrastructure.schema.json) in `release-components.json`
   before building: `schema` is `reviewer-infrastructure@1`, `baseline` is the baseline version (e.g.
   `v0.1.0`), and `receiptSha256` is the 64-character lowercase hex digest. Keep the receipt private.
3. On the pinned node, build the normalized artifact: `npm run package`, from a clean
   `git worktree` of the candidate commit so no ignored local file is packaged (#55). Capture
   the candidate `commit` and the packaged `vsixSha256`. Packaging fails closed unless every
   Marketplace link in the packaged manifest names the canonical repository
   (`scripts/verify-vsix-links.mjs`, #56).
4. **Re-`npm run package` after every later seal/back-merge commit and assert the sha is
   unchanged** — the packaged file set must not move once reviewed (normalization is
   proven by `scripts/normalize-vsix.mjs`).


## 2. Machine half — cross-plane corroboration

1. Dispatch the corroboration grid on the candidate branch:
   `.github/workflows/acg-cross-plane-corroboration.yml` (`workflow_dispatch`,
   `--ref release/X.Y.Z`, the branch whose head is the candidate commit). Accept the run only if its
   `headSha` equals the candidate commit. This runs genuine ubuntu + windows runners as the two OS
   planes.
2. Download the witnesses of that run and build + validate the attestation from them, dropping it at
   `~/lba-vm-share/attestation-X.Y.Z.json`. The byte-reproducibility of the `.vsix`
   across planes is separately guarded by `.github/workflows/vsix-cross-plane-repro.yml`.


## 3. WIN plane validation

Run `reviewer-workstation/win-plane-validate.sh` for `release/X.Y.Z` (drives
`reviewer-workstation/win-plane-validate.ps1` in the VM): `npm ci` + compile + the test
suites + masked activation + the packaging gate, landing on `winPlaneReady:true`. The
candidate `.vsix` is staged in the VM (sha verified) via
`reviewer-workstation/stage-local-vsix.ps1`. Save the resulting WIN-plane net `DONE` frame
as `~/lba-vm-share/staged-frame-WIN-X.Y.Z.json`; this is the independent, version-bound
completion evidence for release phase 7 (neither a quorum sign-off nor a visual verdict
can substitute for it).

Stage, capture, and bind in one command (#73). With the reviewer VM running and the per-version reviewer keys
enrolled:

```
npm run lba -- release-stage-win X.Y.Z --vm <reviewer-vm> --commit <candidate-commit> \
   --vsix <candidate.vsix> --attestation ~/lba-vm-share/attestation-X.Y.Z.json
```

It copies the candidate into the VM and fails unless the VM holds the exact bytes. It then installs the extension
and confirms the listed `id@version`, and points the reviewer key setting at the `X.Y.Z` visual key. Next, it listens
for the correlated `DONE` while the in-VM sender reports the staged identity, and writes
`~/lba-vm-share/staged-frame-WIN-X.Y.Z.json`. Finally, it runs `render-verdict.sh set-target` with the evidence taken
from the attestation (`cross-plane-run`, `attestation-sha256`) plus the `windows-stage` task. The VM password comes from
`LBA_VM_PASS` or `~/.config/lba/vm-pass` and reaches VBoxManage only as a private `--passwordfile`. `--dry-run`
prints the plan, and the command refuses to overwrite an existing staged frame without `--force`.

When the infrastructure record is present, the stage command adds its digest to those evidence entries.
If setting the target manually, preserve the stage evidence and add exactly one
`--evidence "reviewer-infrastructure-receipt-sha256:<receiptSha256>"` to the same `set-target` command.
Before signing, the reviewer confirms the target carries the digest of the privately checked receipt.

### Hyper-V reviewer guest (#124)

On a Windows host that runs the reviewer guest under Hyper-V, use the scripts in `reviewer-workstation/hyperv/`
(see its README for prerequisites and every parameter). Run them elevated, with `-CandidateRepo` pointing at the
candidate checkout and `-Credential` holding the guest account. Same artifacts and gate fields as above:

```
.\reviewer-workstation\hyperv\win-plane-validate.ps1 -VMName <vm> -Credential $c -CandidateRepo <candidate> -Branch release/X.Y.Z
.\reviewer-workstation\hyperv\release-stage-win.ps1 -VMName <vm> -Credential $c -Version X.Y.Z -Commit <sha> -Vsix <vsix> `
   -Attestation <attestation.json> -CandidateRepo <candidate> -VisualKey <visual.pem> -SwitchName <switch> -LbabusExe <lbabus.exe>
.\reviewer-workstation\hyperv\render-verdict.ps1 collect -VMName <vm> -Credential $c -Version X.Y.Z -Out <verdict.json>
.\reviewer-workstation\hyperv\render-quorum.ps1 all -VMName <vm> -Credential $c -Version X.Y.Z -Attestation <attestation.json> -CandidateRepo <candidate>
```

Add `-WhatIf` to any of them to print the ordered plan without running it.

### Windows Sandbox review station ([[ADR-0096]])

On a Windows 11 host with Windows Sandbox and no reviewer VM, use the scripts in
`reviewer-workstation/windows-sandbox/` (see `reviewer-workstation/windows-sandbox/README.md` for the kit, every
parameter and the exit codes). Each run starts a fresh Sandbox with networking disabled (`-Network` is refused with
exit 2), takes the host-wide mutex `Local\ecosystem-wsb-test` so it queues behind other Sandbox work, and stops the
Sandbox when it ends. All repository code runs inside the Sandbox; the host only hashes files, writes the `.wsb`,
calls `wsb` and copies files through the mapped folders. Print the ordered plan first with `-WhatIf`:

```
.\reviewer-workstation\windows-sandbox\win-plane-validate.ps1 -CandidateRepo <candidate> -Branch release/X.Y.Z -ExpectCommit <sha> -Kit <kit> -NpmCache <cache> -Out <run>\validate -WhatIf
.\reviewer-workstation\windows-sandbox\release-stage-win.ps1 -Version X.Y.Z -Commit <sha> -Vsix <vsix> -Attestation <attestation.json> `
   -CandidateRepo <candidate> -Kit <kit> -Out <run>\stage -WhatIf
.\reviewer-workstation\windows-sandbox\generate-keys.ps1 -Version X.Y.Z -CandidateRepo <candidate> -KeyDir <keys> -Kit <kit> -Out <run>\keys -WhatIf
.\reviewer-workstation\windows-sandbox\sign-release.ps1 -Version X.Y.Z -Commit <sha> -Vsix <vsix> -Attestation <attestation.json> `
   -CandidateRepo <candidate> -KeyDir <keys> -Kit <kit> -Allowlist <allowlist.json> -Out <run>\sign -WhatIf
```

| Sandbox path | Host source | Mode |
| --- | --- | --- |
| `C:\src` | the candidate checkout | read-only |
| `C:\lba-kit` | the kit (node, Git for Windows, PowerShell 7, Python, lbabus and its source bundle, VS Code zip) | read-only |
| `C:\in` | the explicit inputs (VSIX, attestation, allowlist) | read-only |
| `C:\keys` | the exact-version key folder | read-write in `generate-keys.ps1` only; read-only in `sign-release.ps1` |
| `C:\results` | the new results folder (`-Out`) | read-write |

The WIN closed loop runs inside the one Sandbox: the stage sender (sender `WIN`) and
`reviewer-workstation/await-agent-reply.mjs` talk over 127.0.0.1, and `reviewer-workstation/record-release-stage.mjs`
writes `staged-frame-WIN-X.Y.Z.json` into the results with the frame, payload and correlation rules above unchanged.
Loopback proves that the WIN station staged the exact bytes; cross-plane agreement still comes from step 2. Copy the
frame to `~/lba-vm-share/staged-frame-WIN-X.Y.Z.json`. The station reports `WINDOWS_VM`, and reviewer-infrastructure
baseline `v0.1.1` describes it.

Key custody: `generate-keys.ps1` creates the exact-version keys in a host folder outside every repository with an
owner-only ACL, maps it read-write for that run only, and writes only the public allowlist entries to the results. The
signing run maps it read-only, and no other run maps it. Every run scans its results for private-key material and
exits 5 on a hit.

Verdict decision: `sign-release.ps1` (and `render-verdict.ps1 render`) checks on the host that the signed decision is
the requested `-Verdict`, and exits 5 if it is not. A UI record of another decision is deleted and that attempt fails,
so the CLI fallback signs the requested decision. With `-Verdict changes` or `-Verdict fail` the run stops after the
signed verdict with exit 5 (`VERDICT_CHANGES` / `VERDICT_FAIL` on the `LBA_FAIL=` line) and signs no quorum; only a
verified pass exits 0. Exit 4 is reserved for a step that failed inside the Sandbox.

The steps it composes, for diagnosis: after the WIN reviewer agent reports its stage task, await its correlated
`DONE` frame and then build the composite-ready artifact:

```
node reviewer-workstation/await-agent-reply.mjs \
   --task <stage-task-id> --type DONE \
   --out ~/lba-vm-share/stage-readback-X.Y.Z.json
node reviewer-workstation/record-release-stage.mjs \
   --component extension --version X.Y.Z --commit <candidate-commit> \
   --vsix256 <candidate-vsix-sha256> \
   --readback ~/lba-vm-share/stage-readback-X.Y.Z.json \
   --out ~/lba-vm-share/staged-frame-WIN-X.Y.Z.json
```

The awaiter ignores unrelated traffic and stops only when the correlated `DONE` arrives or its wrapper-enforced
timeout expires. The WIN `DONE` payload must be this structured identity, emitted by the stage operation rather
than copied from the host command:

```json
{"schema":"labview-benchmark-actor/release-stage@1","candidate":{"component":"extension","version":"X.Y.Z","commit":"<candidate-commit>","vsixSha256":"<candidate-vsix-sha256>"}}
```

`record-release-stage.mjs` rejects prose-only, partial, non-terminal, mismatched, or uncorrelated readbacks. It
derives the staged candidate from that WIN frame and verifies all four fields before writing the artifact.


## 4. Signing (the two human sign-offs, in the VM)

The enrolled reviewer key lives in the VM (issue #414), so signing happens guest-side. On the Windows Sandbox
station ([[ADR-0096]]) the key lives on the reviewer host in an owner-only folder and is mapped read-only into the signing
Sandbox: `reviewer-workstation/windows-sandbox/sign-release.ps1` renders and signs the visual verdict and signs the
quorum in one Sandbox lifetime, after re-proving reviewed == shipped, and the steps below apply unchanged.
First **discover where your key is + the exact station-bound sign commands** with
`scripts/lba.mjs signing-status` (set `LBA_VM_PASS` so it can read the VM's
`labviewBenchmarkActor.reviewerKeyPath`; it reports the key path + existence, never the
key material). Then:

> VS Code's extension page shows the Issues and Repository links only from the Marketplace
> listing. Before publishing it shows the previous release's links, or none when offline, so the
> reviewer cannot judge them there. The packaged links are gated at step 1.3, and the live
> listing's links at close-out (#56).

1. **Visual verdict.** Stage the candidate (`stage-local-vsix.ps1`), then point the renderer
   at the target with `reviewer-workstation/render-verdict.sh` (`set-target`, then `collect`
   after the in-VM "Render Reviewer Verdict"). `set-target` runs the **reviewed==shipped sha
   guard** (issue #411): it refuses to bind the target unless the .vsix staged in the VM matches
   `--vsix-sha256` (run it standalone with `render-verdict.sh guard --vsix-sha256 <sha>`). The
   reviewer's PASS is Ed25519-signed by `reviewer-workstation/sign-visual-verdict.mjs` → a
   `visual-verdict-X.Y.Z.json` record in `~/lba-vm-share/`.
2. **Machine quorum sign-off.** Use the host wrapper
   `reviewer-workstation/render-quorum.sh` (issue #415), which mirrors `render-verdict.sh`:
   `LBA_VM_PASS=… render-quorum.sh all --version X.Y.Z --attestation ~/lba-vm-share/attestation-X.Y.Z.json`
   stages the attestation into the VM, runs `sign-release-quorum.mjs` **in the VM** against the
   VM-resident enrolled key (the key never leaves the VM; it wraps the guestcontrol `cmd /c`
   node-invocation gotcha), collects the signed `quorum-signoff-X.Y.Z.json` to `~/lba-vm-share/`,
   and verifies it (`verify-quorum-signoff.mjs`: enrolled key + passing cross-plane quorum, fail-closed).
3. Verify both locally before sealing: `tools/release-governance/verify-visual-review.mjs` and
   the composite verifier `tools/release-governance/verify-composite-release.mjs`.

---

Generated from [docs/release/release-runbook.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/release/release-runbook.md) on `develop`. Edit the source in the repository, not this page.

