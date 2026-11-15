# LBA-REQ-023: Actor Corroboration Grid (multi-witness release corroboration)

## Governed requirement

- **Requirement:** The system shall gate each governed component release on an on-demand corroboration quorum in which a majority of independent witnesses across distinct environments agree on the release's deterministic anchors.
- **Rationale:** A single cleanroom is an unwitnessed single point of trust; requiring a majority of independent, distinct-environment witnesses to agree on the deterministic anchors raises release confidence and makes a drifted or forged witness detectable as a quorum divergence rather than a silent pass.
- **Fit criterion:** The Actor Corroboration Grid ([[ADR-0014]]) collects a signed receipt bundle from at least two of three heterogeneous witnesses (Codespace-Linux, VirtualBox-Linux, Windows) and passes only when a majority agree on the OS-independent anchors (viewer `seriesHash`, `lbabus` version + `sourceCommit`, gate-suite `verdict`); a sub-majority blocks the release and opens a divergence issue.
- **Verification:** The Actor Corroboration Grid end-to-end gate (`experiments/acg-grid/grid.mjs`) composes every sub-engine -- independence + quorum + attestation + mesh + human sign-off -- into one release decision (self-test 6/6, gated by `acg-grid-e2e`); the real {codespace, host} grid corroborates through every machine stage, held only at the human sign-off (`acg-grid-run-live`).

## Specification

- Status: Proven
- Area: Assurance / release corroboration (ISO/IEC/IEEE 42010; [[ADR-0014]])
- Statement: The system shall gate each governed component release on an on-demand
  corroboration quorum in which a majority of independent witnesses across distinct
  environments agree on the release's deterministic anchors.
- Rationale: A single cleanroom is an unwitnessed single point of trust. Requiring a
  majority of independent, distinct-environment witnesses to agree on the deterministic
  anchors raises release confidence and makes a drifted or forged witness detectable as
  a quorum divergence rather than a silent pass.
- Acceptance Criteria:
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
- Change Guidance: Umbrella requirement for the ACG platform ([[ADR-0014]]), delivered
  design-first. The sub-requirement family shipped -- [[LBA-REQ-024]] (quorum), 026 (independence),
  027 (reviewer sign-off), 028 (mesh), 029 (MCP), 030 (governance) Proven, 025 (provenance)
  enrolled-chain Proven -- and the end-to-end grid `experiments/acg-grid/grid.mjs` composes them
  into one release gate (independence + quorum + attestation + mesh + human sign-off; self-test 6/6,
  gated by `acg-grid-e2e`), with the real {codespace, host} grid corroborated through every machine
  stage and held only at the human sign-off (`acg-grid-run-live`). 025's remaining external bits
  (sigstore-keyless OIDC + rekor) stay Planned. Authored under the `repo-standards-review`
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0014]]
- **Tests:** [[T-023]]
- **RTM statement:** The system shall gate each governed component release on an on-demand corroboration quorum in which a majority of independent witnesses across distinct environments agree on the release's deterministic anchors.
- **Code references:**
  - [experiments/acg-grid/grid.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-grid/grid.mjs)
  - [experiments/acg-grid/grid.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-grid/grid.selftest.mjs)
  - [experiments/acg-grid/grid-run-proof.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-grid/grid-run-proof.mjs)
  - [experiments/acg-grid/grid-run-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-grid/grid-run-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0014]]

### RTM notes

Umbrella requirement for the Actor Corroboration Grid ([[ADR-0014]]). DELIVERED: the sub-requirement family shipped (024 quorum, 026 independence, 027 reviewer, 028 mesh, 029 MCP, 030 governance Proven; 025 enrolled-chain Proven) and experiments/acg-grid/grid.mjs runGrid composes them into ONE release gate -- independence + quorum + attestation + mesh + human sign-off -- machineCorroborated iff stages 1-4 pass, released iff a recorded human sign-off also accompanies the verdict; fail-closed on N-of-a-kind/sub-majority/tampered/unsigned. Self-test 6/6 gated by acg-grid-e2e. LIVE: the real {codespace,host} grid corroborates through every MACHINE stage (machineCorroborated:true) and is held only at the human gate (released:false; grid-run-receipt.json), re-derived by acg-grid-run-live. 025's remaining external bits (sigstore-keyless OIDC + rekor) stay Planned.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
