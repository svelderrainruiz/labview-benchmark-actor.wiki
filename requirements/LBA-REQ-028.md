# LBA-REQ-028: Mesh verdict beacon

## Status

Proven

## Area

Assurance / distributed collection ([[ADR-0019]])

## Statement

The system shall beacon each witness's corroboration verdict over the lbabus
coordination mesh.

## Rationale

Verdicts already travel the bus via the gate-suite beacon; collecting each
witness's outcome over the existing mesh gives a live, distributed view without a new
transport.

## Acceptance Criteria

- Each witness joins the lbabus mesh and beacons its verdict (reusing the gate-suite verdict
  beacon and the mesh topology).
- A mesh ledger records the beaconed verdicts and feeds the provenance store ([[ADR-0016]]).
- No new transport: the mesh reuses the [[ADR-0003]] coordination-bus wire format.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0019]]). DELIVERED as
`experiments/acg-mesh/verdict-beacon.mjs` (a comms-only `bus-msg@1` verdict NOTE over the shared
busFrame -- no new transport; a tamper-evident MeshLedger feeding provenance; `quorumFromLedger`
resolving beaconed witnesses to bundles by digest; self-test 8/8, gated by `acg-mesh-verdict-beacon`).
Proven live on loopback (the real {codespace, host} verdicts beaconed over `bus-msg@1` 127.0.0.1 TCP
-> ledger -> quorum pass, `acg-mesh-loopback-evidence`); a multi-node / VM mesh is the same mechanism
scaled. Authored under the `repo-standards-review` singular-requirement directive (one `shall`).

## TestID

[[T-028]]

## CodeRef

experiments/acg-mesh/verdict-beacon.mjs; experiments/acg-mesh/verdict-beacon.selftest.mjs; experiments/acg-mesh/mesh-loopback-proof.mjs; experiments/acg-mesh/mesh-loopback-receipt.json; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0019-mesh-integration.md

## RTM Status

Proven
