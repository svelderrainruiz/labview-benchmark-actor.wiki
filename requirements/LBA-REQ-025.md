# LBA-REQ-025: Corroboration provenance + attestation

## Status

Proven

## Area

Assurance / supply-chain provenance ([[ADR-0016]])

## Statement

The system shall block consumption of a release artifact until its
corroboration attestation chain verifies.

## Rationale

An unattested or tampered artifact must not be installed on the strength of a
verdict alone; verifying the signed chain before consumption closes that gap.

## Acceptance Criteria

- Each witness signs its receipt bundle (sigstore keyless where an OIDC identity exists,
  an enrolled key otherwise); the verdict, artifacts, and human sign-off are attested.
- Provenance is stored on the Release, in the repo, in a transparency log, and on the
  mesh ledger.
- A standalone verify tool and the reviewer-workstation install both verify the chain
  before install.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0016]]). The verify-before-consume engine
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

## TestID

[[T-025]]

## CodeRef

experiments/acg-provenance/attest.mjs; experiments/acg-provenance/attest.selftest.mjs; experiments/verify-local-gates.mjs; experiments/acg-provenance/enrollment/allowlist.json; experiments/acg-provenance/attestations/codespace.attestation.json; experiments/acg-provenance/attestations/host-linux.attestation.json; experiments/acg-provenance/consume-decision-receipt.json; .github/workflows/acg-keyless-attest.yml; experiments/acg-transparency/keyless-attest-evidence.json; .github/actions/keyless-attest/action.yml; .github/workflows/extension-release.yml; reviewer-workstation/provision.ps1; docs/architecture/adr/ADR-0016-provenance-attestation.md

## RTM Status

Proven
