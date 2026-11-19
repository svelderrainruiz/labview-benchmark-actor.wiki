# LBA-REQ-042: Cross-plane LabVIEW liveness

## Status

Proven

## Area

Deployment / cross-plane ([[ADR-0030]]; extends [[ADR-0029]]; advances [[ADR-0023]] Phase 1)

## Statement

The system shall confirm cross-plane LabVIEW liveness by running the
known-answer activation probe on every LabVIEW plane, so a fail-closed gate
proves at least two independent LabVIEW planes are activated and operational.

## Rationale

Real cross-plane comparison (the North Star) needs more than one
activated LabVIEW plane. The capability router ([[ADR-0029]]) now reaches the host
plus a LabVIEW VM (the Phase 1 golden VM, [[ADR-0023]]). Running the known-answer
probe on each plane concurrently and asserting each returns the answer proves the
fleet has independent, activated, operational LabVIEW planes to compare across
([[ADR-0030]]).

## Acceptance Criteria

- `runCrossPlaneLiveness.mjs` discovers every LabVIEW plane (the host if
  LabVIEWCLI is present + running VirtualBox VMs answering `ls LabVIEWCLI` over
  their ssh forward) and runs `LabVIEWCLI RunVI` on the shipped `AddTwoNumbers.vi`
  on each concurrently.
- `validateLiveness` fails closed unless >= 2 distinct planes each returned the
  known answer (`7 + 5 = 12`), reported RunVI success, and are activated.
- Live evidence: this host + the Ubuntu 24.04 golden VM
  (`lba-ubuntu2404-labview2026-scratch`), both LabVIEW 2026 activated, both
  returning 12; the receipt replays offline in CI.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The core `experiments/activation/crossPlaneLiveness.mjs` +
`runCrossPlaneLiveness.mjs` and the self-test are gated by
`cross-plane-labview-liveness` in `verify-local-gates` and mapped in the RTM.
Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-042]]

## CodeRef

experiments/activation/crossPlaneLiveness.mjs; experiments/activation/runCrossPlaneLiveness.mjs; experiments/activation/verify-cross-plane-liveness.selftest.mjs; experiments/activation/fixtures/cross-plane-liveness-receipt.json; experiments/verify-local-gates.mjs

## RTM Status

Proven
