# LBA-REQ-031: Transparency-log inclusion + verify-before-install

## Status

Proven

## Area

Assurance / supply-chain transparency ([[ADR-0022]], extends [[ADR-0016]])

## Statement

The system shall admit a component release for installation only after its
corroboration attestation is proven included in the signed transparency log.

## Rationale

Provenance that lives only beside a verdict can be silently dropped or forged.
Recording each witness attestation in an append-only, Ed25519-signed Merkle transparency
log (RFC 6962) makes an unattested or un-logged release refusable before install, with
tamper-evident inclusion proofs.

## Acceptance Criteria

- Each witness attestation is a leaf in a signed Merkle log; the signed tree head binds the
  root, size, and log identity.
- An inclusion proof reconstructs the signed root from a single leaf without the whole log;
  a consistency proof shows the log was only appended to between two signed heads.
- The reviewer-workstation install plus a standalone verifier admit a release only when at
  least the quorum minimum of enrolled-witness attestations are proven included; a missing
  or tampered proof blocks the install (fail-closed).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Extends [[ADR-0016]] ([[ADR-0022]]); delivers the offline-verifiable
transparency-log and reviewer-workstation-verify clauses of [[LBA-REQ-025]]. DELIVERED as
`experiments/acg-transparency/transparency-log.mjs` (RFC 6962 domain-separated hashing,
inclusion + consistency proofs, Ed25519 signed tree heads; self-test 26/26, gated by
`acg-transparency-log`), LIVE over the real {codespace, host} attestations recorded under one
signed head (`acg-transparency-log-live`), with the verifier
`experiments/acg-transparency/verify-release-inclusion.mjs` (admits the real bundle, blocks a
tampered one; gated by `acg-transparency-verify-before-install`) wired fail-closed into
`reviewer-workstation/provision.ps1` before the `.vsix` install
(`acg-transparency-verify-before-install-wired`). [[LBA-REQ-025]]'s sigstore-keyless OIDC and
public-rekor clauses remain the networked tier and stay Planned. Authored under the
`repo-standards-review` singular-requirement directive (one `shall`).

## TestID

[[T-031]]

## CodeRef

experiments/acg-transparency/transparency-log.mjs; experiments/acg-transparency/transparency-log.selftest.mjs; experiments/acg-transparency/verify-release-inclusion.mjs; experiments/acg-transparency/record-release-proof.mjs; experiments/acg-transparency/release-transparency-receipt.json; experiments/acg-transparency/release-provenance-bundle.json; experiments/acg-transparency/inclusion-decision-receipt.json; experiments/acg-transparency/enrollment/log-allowlist.json; reviewer-workstation/provision.ps1; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0022-transparency-log-inclusion.md

## RTM Status

Proven
