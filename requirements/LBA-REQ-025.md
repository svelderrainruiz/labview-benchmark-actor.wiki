# LBA-REQ-025: Corroboration provenance + attestation

## Governed requirement

- **Requirement:** The system shall block consumption of a release artifact until its corroboration attestation chain verifies.
- **Rationale:** An unattested or tampered artifact must not be installed on the strength of a verdict alone; verifying the signed chain before consumption closes that gap ([[ADR-0016]]).
- **Fit criterion:** Each witness signs its receipt bundle (sigstore keyless where an OIDC identity exists, an enrolled key otherwise); the aggregated verdict, the release artifacts, and the human sign-off are attested and stored on the Release, in the repo, in a transparency log, and on the mesh ledger; a standalone verify tool and the reviewer-workstation install both verify the chain before install.
- **Verification:** The verify-before-consume engine (`experiments/acg-provenance/attest.mjs`, self-test 10/10) is delivered, and the real enrolled-key chain is proven on the live grid -- the codespace and host each signed their own bundle, and verify-before-consume yields consume:true, re-derived by `acg-provenance-verify-before-consume`; the reviewer-workstation verify-before-install ([[LBA-REQ-031]]), the offline Merkle transparency log, and the mesh ledger have since shipped, and the sigstore-keyless + public-rekor tier is wired in `.github/workflows/acg-keyless-attest.yml` (cosign keyless sign-blob under an Actions OIDC identity, gated by `acg-keyless-attest-workflow-wired`); the provenance is now stored on the immutable prerelease `acg-attest-v0.0.2` (keyless-signed `.sigstore` bundle attached at creation; run 30703064254 -> public rekor logIndex 2312189991), completing all four storage locations.

## Specification

- Status: Proven
- Area: Assurance / supply-chain provenance ([[ADR-0016]])
- Statement: The system shall block consumption of a release artifact until its
  corroboration attestation chain verifies.
- Rationale: An unattested or tampered artifact must not be installed on the strength of a
  verdict alone; verifying the signed chain before consumption closes that gap.
- Acceptance Criteria:
  - Each witness signs its receipt bundle (sigstore keyless where an OIDC identity exists,
    an enrolled key otherwise); the verdict, artifacts, and human sign-off are attested.
  - Provenance is stored on the Release, in the repo, in a transparency log, and on the
    mesh ledger.
  - A standalone verify tool and the reviewer-workstation install both verify the chain
    before install.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0016]]). The verify-before-consume engine
  `experiments/acg-provenance/attest.mjs` (Ed25519 enrolled-key attestations + a consume decision
  that re-computes the quorum over the attested bundles; self-test 10/10, gated by
  `acg-provenance-attest`) has shipped, AND the real enrolled-key chain is proven on the live grid
  (the codespace and host each signed their own bundle; verify-before-consume = consume:true,
  gated by `acg-provenance-verify-before-consume`). The reviewer-workstation verify-before-install
  ([[LBA-REQ-031]], [[ADR-0022]]), the self-hosted Merkle transparency log (the offline rekor analogue), and the
  mesh ledger ([[LBA-REQ-028]]) have since shipped, and the sigstore-KEYLESS + public-rekor tier is now wired
  via `.github/workflows/acg-keyless-attest.yml` (cosign keyless `sign-blob` under an Actions OIDC identity
  -> a short-lived Fulcio certificate + a public rekor entry, gated for drift by
  `acg-keyless-attest-workflow-wired`). The live keyless-attest run has now DEMONSTRATED the Fulcio/rekor
  evidence (workflow_dispatch run 30701351016 keyless-signed the release-provenance bundle -> public rekor
  logIndex 2311970781, recorded in `experiments/acg-transparency/keyless-attest-evidence.json` (run 30703064254 ->
  rekor logIndex 2312189991). PROVEN: the provenance is now stored ON THE RELEASE -- the immutable prerelease
  `acg-attest-v0.0.2` carries the keyless-signed `.sigstore` bundle + certificate + signature attached at
  creation -- completing all four storage locations (Release, repo, transparency log, mesh ledger) and the full
  chain. The real ext-v*/collab-cli-v* release lanes are hardened through the same mechanism: the shared
  `.github/actions/keyless-attest` composite action keyless-signs their artifacts (cosign, Actions OIDC ->
  Fulcio + public rekor) and attaches the signatures at creation (drift-gated by `release-lanes-keyless-attested`).
  The reviewer-workstation then cosign-verifies the .vsix keyless signature before install (network-gated,
  fail-closed; drift-gated by `reviewer-workstation-keyless-verify-wired`).
  Authored under
  the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0016]]
- **Tests:** [[T-025]]
- **RTM statement:** The system shall block consumption of a release artifact until its corroboration attestation chain verifies.
- **Code references:**
  - [experiments/acg-provenance/attest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attest.mjs)
  - [experiments/acg-provenance/attest.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attest.selftest.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [experiments/acg-provenance/enrollment/allowlist.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/enrollment/allowlist.json)
  - [experiments/acg-provenance/attestations/codespace.attestation.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attestations/codespace.attestation.json)
  - [experiments/acg-provenance/attestations/host-linux.attestation.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attestations/host-linux.attestation.json)
  - [experiments/acg-provenance/consume-decision-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/consume-decision-receipt.json)
  - [.github/workflows/acg-keyless-attest.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/acg-keyless-attest.yml)
  - [experiments/acg-transparency/keyless-attest-evidence.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/keyless-attest-evidence.json)
  - [.github/actions/keyless-attest/action.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/actions/keyless-attest/action.yml)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [.github/workflows/collab-cli-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/collab-cli-release.yml)
  - [reviewer-workstation/provision.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/provision.ps1)
  - [[ADR-0016]]

### RTM notes

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0016]]): hybrid signing (sigstore keyless where OIDC exists, enrolled keys for VBox/WIN); attest witness bundles + quorum verdict + artifacts + human sign-off; store on Release + repo + rekor + mesh ledger; verify before install. The enforceable verify-before-consume ENGINE has shipped (experiments/acg-provenance/attest.mjs: Ed25519 enrolled-key witness attestations + a consume decision that blocks unless every attestation verifies against the enrolled allowlist, the witnesses are distinct identities, and the re-computed quorum passes; self-test 10/10, gated by acg-provenance-attest). The full chain is now COMPLETE: the reviewer-workstation verify-before-install ([[LBA-REQ-031]]), the offline Merkle transparency log (rekor analogue, [[ADR-0022]]), and the mesh ledger ([[LBA-REQ-028]]) have shipped, and the sigstore-KEYLESS + public-rekor tier is wired via .github/workflows/acg-keyless-attest.yml -- cosign keyless sign-blob under an Actions OIDC identity -> Fulcio cert + public rekor entry, drift-gated by acg-keyless-attest-workflow-wired; the LIVE keyless-attest run has DEMONSTRATED the Fulcio/rekor evidence -- run 30701351016 keyless-signed the bundle -> public rekor logIndex 2311970781, recorded in keyless-attest-evidence.json; the provenance is now STORED ON THE RELEASE -- immutable prerelease acg-attest-v0.0.2 carries the keyless-signed .sigstore bundle + cert + signature attached AT CREATION (org enforces immutable releases; run 30703064254 -> public rekor logIndex 2312189991) -- completing all four storage locations (Release + repo + transparency log + mesh ledger); PROVEN. HARDENED: the real ext-v*/collab-cli-v* release lanes keyless-sign their artifacts (.vsix / lbabus binaries + nupkg) via the shared .github/actions/keyless-attest composite action (cosign, Actions OIDC -> Fulcio + public rekor) and attach the signatures AT CREATION; drift-gated by release-lanes-keyless-attested. The reviewer-workstation additionally cosign-VERIFIES the .vsix keyless signature (cosign verify-blob, Fulcio identity pinned to extension-release.yml + GitHub OIDC issuer + public rekor) BEFORE install (network-gated, fail-closed; drift-gated by reviewer-workstation-keyless-verify-wired) -- grounded by a real cosign verify-blob of acg-attest-v0.0.2 (Verified OK; a wrong identity fails closed). The real chain is now PROVEN on the live grid: the noble codespace and the resolute host each signed its OWN bundle with its OWN enrolled Ed25519 key (private keys held in-environment, only public keys enrolled); verify-before-consume over the two committed attestations = consume:true (both verify, distinct identities, re-computed quorum pass), re-derived tamper-evidently by acg-provenance-verify-before-consume.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
