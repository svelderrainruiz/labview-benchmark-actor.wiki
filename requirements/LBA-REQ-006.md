# LBA-REQ-006: Multi-VM Vagrant benchmarking topology

## Status

Proposed

## Area

Deployment

## Statement

The system shall support **multiple Vagrant VMs spawned
concurrently**, each running the extension, participating in one benchmarking
session.

## Rationale



## Acceptance Criteria

- A declarative topology spawns N VMs, each provisioned with the extension
  activated and a unique participant identity.
- Each VM runs benchmarks independently and stores its results in its **own
  local mprr ring buffer**; VMs do **not** compare runs across each other and
  exchange **no run data** — only inter-actor coordination crosses the bus
  ([[LBA-REQ-007]], [[LBA-REQ-010]]).
- VM teardown is clean and leaves no orphaned bus listeners or lock state.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Keep participant identity and topology declarative so a
session is reproducible and auditable.

## TestID

[[T-006]]

## CodeRef

experiments/multi-vm-topology/run-topology.ps1; experiments/ephemeral-mesh/verify-ephemeral-mesh.mjs

## RTM Status

Proven
