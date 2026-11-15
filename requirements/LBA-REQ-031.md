# LBA-REQ-031: Transparency-log inclusion + verify-before-install

## Governed requirement

- **Requirement:** The system shall admit a component release for installation only after its corroboration attestation is proven included in the signed transparency log.
- **Rationale:** Provenance that lives only beside a verdict can be silently dropped or forged; recording each witness attestation in an append-only, Ed25519-signed Merkle transparency log makes an unattested or un-logged release refusable before install, with tamper-evident inclusion proofs ([[ADR-0022]], extends [[ADR-0016]]).
- **Fit criterion:** Each witness attestation is a leaf in a signed Merkle log using RFC 6962 domain-separated hashing; the reviewer-workstation install plus a standalone verifier admit a release only when at least the quorum minimum of enrolled-witness attestations each carry an inclusion proof against the signed tree head; any missing or tampered proof blocks the install.
- **Verification:** The transparency log `experiments/acg-transparency/transparency-log.mjs` (RFC 6962 inclusion + consistency + Ed25519 signed tree heads, self-test 26/26, gated by `acg-transparency-log`) records the real {codespace, host} attestations under one signed head (`acg-transparency-log-live`); the verifier `experiments/acg-transparency/verify-release-inclusion.mjs` admits the real bundle plus blocks a tampered one (`acg-transparency-verify-before-install`), wired fail-closed into `reviewer-workstation/provision.ps1` before the .vsix install (`acg-transparency-verify-before-install-wired`).

## Specification

- Status: Proven
- Area: Assurance / supply-chain transparency ([[ADR-0022]], extends [[ADR-0016]])
- Statement: The system shall admit a component release for installation only after its
  corroboration attestation is proven included in the signed transparency log.
- Rationale: Provenance that lives only beside a verdict can be silently dropped or forged.
  Recording each witness attestation in an append-only, Ed25519-signed Merkle transparency
  log (RFC 6962) makes an unattested or un-logged release refusable before install, with
  tamper-evident inclusion proofs.
- Acceptance Criteria:
  - Each witness attestation is a leaf in a signed Merkle log; the signed tree head binds the
    root, size, and log identity.
  - An inclusion proof reconstructs the signed root from a single leaf without the whole log;
    a consistency proof shows the log was only appended to between two signed heads.
  - The reviewer-workstation install plus a standalone verifier admit a release only when at
    least the quorum minimum of enrolled-witness attestations are proven included; a missing
    or tampered proof blocks the install (fail-closed).
- Change Guidance: Extends [[ADR-0016]] ([[ADR-0022]]); delivers the offline-verifiable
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

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0022]]
- **Tests:** [[T-031]]
- **RTM statement:** The system shall admit a component release for installation only after its corroboration attestation is proven included in the signed transparency log.
- **Code references:**
  - [experiments/acg-transparency/transparency-log.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/transparency-log.mjs)
  - [experiments/acg-transparency/transparency-log.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/transparency-log.selftest.mjs)
  - [experiments/acg-transparency/verify-release-inclusion.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/verify-release-inclusion.mjs)
  - [experiments/acg-transparency/record-release-proof.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/record-release-proof.mjs)
  - [experiments/acg-transparency/release-transparency-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/release-transparency-receipt.json)
  - [experiments/acg-transparency/release-provenance-bundle.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/release-provenance-bundle.json)
  - [experiments/acg-transparency/inclusion-decision-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/inclusion-decision-receipt.json)
  - [experiments/acg-transparency/enrollment/log-allowlist.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-transparency/enrollment/log-allowlist.json)
  - [reviewer-workstation/provision.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/provision.ps1)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0022]]

### RTM notes

Extends [[ADR-0016]] ([[ADR-0022]]): the offline-verifiable transparency-log + reviewer-workstation-verify clauses of [[LBA-REQ-025]]. transparency-log.mjs = RFC 6962 Merkle log (domain-separated 0x00 leaf / 0x01 node hashing, largest-power-of-2 split, inclusion + consistency proofs, Ed25519 signed tree heads reusing the enrolled-key trust root); self-test 26/26 gated by acg-transparency-log. LIVE: the real {codespace,host} attestations recorded under one signed head, both included, so verify-before-install admits (acg-transparency-log-live). verify-release-inclusion.mjs admits the real release-provenance-bundle.json and blocks a tampered one (acg-transparency-verify-before-install); wired fail-closed into reviewer-workstation/provision.ps1 before the .vsix install (acg-transparency-verify-before-install-wired). Grounded in the Merkle construction referenced by github.com/Etelis/Merkle_Tree, hardened to RFC 6962 domain separation. [[LBA-REQ-025]] sigstore-keyless OIDC + public-rekor tier stays Planned.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
