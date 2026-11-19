# LBA-REQ-023: Actor Corroboration Grid (multi-witness release corroboration)

## Status

Proven

## Area

Assurance / release corroboration (ISO/IEC/IEEE 42010; [[ADR-0014]])

## Statement

The system shall gate each governed component release on an on-demand
corroboration quorum in which a majority of independent witnesses across distinct
environments agree on the release's deterministic anchors.

## Rationale

A single cleanroom is an unwitnessed single point of trust. Requiring a
majority of independent, distinct-environment witnesses to agree on the deterministic
anchors raises release confidence and makes a drifted or forged witness detectable as
a quorum divergence rather than a silent pass.

## Acceptance Criteria

- The Actor Corroboration Grid ([[ADR-0014]]) collects a signed receipt bundle from the
  initial three heterogeneous witnesses (Codespace-Linux, VirtualBox-Linux, Windows).
- OS-independent anchors (viewer `seriesHash`, `lbabus` version + `sourceCommit`,
  gate-suite `verdict`) must agree across all participating witnesses; Linux-only
  anchors (pinned `pngSha256`, Ubuntu codename) across the Linux subset;
  capability / host / timestamps are recorded witnesses.
- The quorum passes on a >=2-of-3 majority; a sub-majority blocks the release and
  opens a divergence issue.
- A valid quorum spans distinct environments (N-of-a-kind rejected); each witness
  signs its receipt bundle; consumption verifies the attestation before install.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Umbrella requirement for the ACG platform ([[ADR-0014]]), delivered
design-first. The sub-requirement family shipped -- [[LBA-REQ-024]] (quorum), 026 (independence),
027 (reviewer sign-off), 028 (mesh), 029 (MCP), 030 (governance) Proven, 025 (provenance)
enrolled-chain Proven -- and the end-to-end grid `experiments/acg-grid/grid.mjs` composes them
into one release gate (independence + quorum + attestation + mesh + human sign-off; self-test 6/6,
gated by `acg-grid-e2e`), with the real {codespace, host} grid corroborated through every machine
stage and held only at the human sign-off (`acg-grid-run-live`). 025's remaining external bits
(sigstore-keyless OIDC + rekor) stay Planned. Authored under the `repo-standards-review`
singular-requirement directive (one `shall`).

## TestID

[[T-023]]

## CodeRef

experiments/acg-grid/grid.mjs; experiments/acg-grid/grid.selftest.mjs; experiments/acg-grid/grid-run-proof.mjs; experiments/acg-grid/grid-run-receipt.json; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0014-actor-corroboration-grid.md

## RTM Status

Proven
