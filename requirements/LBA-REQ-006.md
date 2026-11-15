# LBA-REQ-006: Multi-VM Vagrant benchmarking topology

## Specification

- Status: Proposed
- Area: Deployment
- Statement: The system shall support **multiple Vagrant VMs spawned
  concurrently**, each running the extension, participating in one benchmarking
  session.
- Acceptance Criteria:
  - A declarative topology spawns N VMs, each provisioned with the extension
    activated and a unique participant identity.
  - Each VM runs benchmarks independently and stores its results in its **own
    local mprr ring buffer**; VMs do **not** compare runs across each other and
    exchange **no run data** — only inter-actor coordination crosses the bus
    ([[LBA-REQ-007]], [[LBA-REQ-010]]).
  - VM teardown is clean and leaves no orphaned bus listeners or lock state.
- Change Guidance: Keep participant identity and topology declarative so a
  session is reproducible and auditable.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0004]]
- **Tests:** [[T-006]]
- **RTM statement:** The system shall support multiple Vagrant VMs coordinating over a local TCP/UDP bus.
- **Code references:**
  - [experiments/multi-vm-topology/run-topology.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/multi-vm-topology/run-topology.ps1)
  - [experiments/ephemeral-mesh/verify-ephemeral-mesh.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ephemeral-mesh/verify-ephemeral-mesh.mjs)

### RTM notes

Two golden-box VMs (ACTOR-A/ACTOR-B) coordinate over lbabus net: 2 UDP presence beacons + ordered TCP CLAIM/HANDOFF/DONE with echoed ACKs, unique identities, comms-only, clean teardown. Re-runnable driver run-topology.ps1 + receipt.json under experiments/multi-vm-topology/. WIN lane; claimed on collab bus (msg 17814090).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
