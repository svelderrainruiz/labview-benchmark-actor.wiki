# LBA-REQ-028: Mesh verdict beacon

## Governed requirement

- **Requirement:** The system shall beacon each witness's corroboration verdict over the lbabus coordination mesh.
- **Rationale:** Verdicts already travel the bus via the gate-suite beacon, so collecting each witness's outcome over the existing mesh gives a live, distributed view without a new transport ([[ADR-0019]]).
- **Fit criterion:** Each witness joins the lbabus mesh and beacons its verdict (reusing the gate-suite verdict beacon and the mesh topology); a mesh ledger records the beaconed verdicts and feeds the provenance store.
- **Verification:** The mesh verdict beacon (`experiments/acg-mesh/verdict-beacon.mjs`, self-test 8/8 incl. a real bus-msg@1 wire round-trip) builds a comms-only verdict NOTE + a tamper-evident MeshLedger and resolves beaconed witnesses to the quorum; gated by `acg-mesh-verdict-beacon`, with the live loopback proof (real {codespace, host} verdicts beaconed over 127.0.0.1 TCP -> ledger -> quorum pass) re-derived by `acg-mesh-loopback-evidence`.

## Specification

- Status: Proven
- Area: Assurance / distributed collection ([[ADR-0019]])
- Statement: The system shall beacon each witness's corroboration verdict over the lbabus
  coordination mesh.
- Rationale: Verdicts already travel the bus via the gate-suite beacon; collecting each
  witness's outcome over the existing mesh gives a live, distributed view without a new
  transport.
- Acceptance Criteria:
  - Each witness joins the lbabus mesh and beacons its verdict (reusing the gate-suite verdict
    beacon and the mesh topology).
  - A mesh ledger records the beaconed verdicts and feeds the provenance store ([[ADR-0016]]).
  - No new transport: the mesh reuses the [[ADR-0003]] coordination-bus wire format.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0019]]). DELIVERED as
  `experiments/acg-mesh/verdict-beacon.mjs` (a comms-only `bus-msg@1` verdict NOTE over the shared
  busFrame -- no new transport; a tamper-evident MeshLedger feeding provenance; `quorumFromLedger`
  resolving beaconed witnesses to bundles by digest; self-test 8/8, gated by `acg-mesh-verdict-beacon`).
  Proven live on loopback (the real {codespace, host} verdicts beaconed over `bus-msg@1` 127.0.0.1 TCP
  -> ledger -> quorum pass, `acg-mesh-loopback-evidence`); a multi-node / VM mesh is the same mechanism
  scaled. Authored under the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0019]]
- **Tests:** [[T-028]]
- **RTM statement:** The system shall beacon each witness's corroboration verdict over the lbabus coordination mesh.
- **Code references:**
  - [experiments/acg-mesh/verdict-beacon.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mesh/verdict-beacon.mjs)
  - [experiments/acg-mesh/verdict-beacon.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mesh/verdict-beacon.selftest.mjs)
  - [experiments/acg-mesh/mesh-loopback-proof.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mesh/mesh-loopback-proof.mjs)
  - [experiments/acg-mesh/mesh-loopback-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-mesh/mesh-loopback-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0019]]

### RTM notes

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0019]]): witnesses join the lbabus mesh + beacon verdicts (reuse gate-suite beacon + mesh topology); mesh ledger records verdicts, feeds provenance; no new transport ([[ADR-0003]]). DELIVERED: verdict-beacon.mjs builds/parses a comms-only bus-msg@1 verdict NOTE (task acg-verdict; carries the small verdict + bundle digest, never the bundle) via the shared busFrame, MeshLedger dedups by witness (tamper-evident ledgerHash feeding provenance), quorumFromLedger resolves beaconed witnesses to bundles by digest + runs the quorum. Self-test 8/8 incl. a real 4-byte-wire round-trip, gated by acg-mesh-verdict-beacon. LIVE loopback proof: the real {codespace, host} verdicts beaconed over bus-msg@1 127.0.0.1 TCP -> ledger -> quorum pass 0.917 (mesh-loopback-receipt.json), re-derived tamper-evidently by acg-mesh-loopback-evidence. Loopback single-node bus; multi-node/VM mesh = the same mechanism scaled.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
