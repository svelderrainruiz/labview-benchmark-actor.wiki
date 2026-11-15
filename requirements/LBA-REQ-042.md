# LBA-REQ-042: Cross-plane LabVIEW liveness

## Governed requirement

- **Requirement:** The system shall confirm cross-plane LabVIEW liveness by running the known-answer activation probe on every LabVIEW plane, so a fail-closed gate proves at least two independent LabVIEW planes are activated and operational.
- **Rationale:** Real cross-plane comparison (the North Star) needs more than one activated LabVIEW plane; the capability router ([[ADR-0029]]) now reaches the host plus a LabVIEW VM (the Phase 1 golden VM, [[ADR-0023]]). Running the known-answer probe on each plane and asserting the answer proves independent, activated, operational planes to compare across ([[ADR-0030]]).
- **Fit criterion:** `runCrossPlaneLiveness.mjs` discovers LabVIEW planes (host + running VMs answering `ls LabVIEWCLI` over ssh), runs `LabVIEWCLI RunVI` on each concurrently; `validateLiveness` fails closed unless >= 2 distinct planes each returned the known answer and are activated.
- **Verification:** Run `node experiments/activation/verify-cross-plane-liveness.selftest.mjs` (4/4); gated by `cross-plane-labview-liveness` in `verify-local-gates`. Live: host + Ubuntu golden VM, both LabVIEW 2026, 7+5=12.

## Specification

- Status: Proven
- Area: Deployment / cross-plane ([[ADR-0030]]; extends [[ADR-0029]]; advances [[ADR-0023]] Phase 1)
- Statement: The system shall confirm cross-plane LabVIEW liveness by running the
  known-answer activation probe on every LabVIEW plane, so a fail-closed gate
  proves at least two independent LabVIEW planes are activated and operational.
- Rationale: Real cross-plane comparison (the North Star) needs more than one
  activated LabVIEW plane. The capability router ([[ADR-0029]]) now reaches the host
  plus a LabVIEW VM (the Phase 1 golden VM, [[ADR-0023]]). Running the known-answer
  probe on each plane concurrently and asserting each returns the answer proves the
  fleet has independent, activated, operational LabVIEW planes to compare across
  ([[ADR-0030]]).
- Acceptance Criteria:
  - `runCrossPlaneLiveness.mjs` discovers every LabVIEW plane (the host if
    LabVIEWCLI is present + running VirtualBox VMs answering `ls LabVIEWCLI` over
    their ssh forward) and runs `LabVIEWCLI RunVI` on the shipped `AddTwoNumbers.vi`
    on each concurrently.
  - `validateLiveness` fails closed unless >= 2 distinct planes each returned the
    known answer (`7 + 5 = 12`), reported RunVI success, and are activated.
  - Live evidence: this host + the Ubuntu 24.04 golden VM
    (`lba-ubuntu2404-labview2026-scratch`), both LabVIEW 2026 activated, both
    returning 12; the receipt replays offline in CI.
- Change Guidance: The core `experiments/activation/crossPlaneLiveness.mjs` +
  `runCrossPlaneLiveness.mjs` and the self-test are gated by
  `cross-plane-labview-liveness` in `verify-local-gates` and mapped in the RTM.
  Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0030]]
- **Tests:** [[T-042]]
- **RTM statement:** The system shall confirm cross-plane LabVIEW liveness by running the known-answer activation probe on every LabVIEW plane, so a fail-closed gate proves at least two independent LabVIEW planes are activated and operational.
- **Code references:**
  - [experiments/activation/crossPlaneLiveness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/crossPlaneLiveness.mjs)
  - [experiments/activation/runCrossPlaneLiveness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/runCrossPlaneLiveness.mjs)
  - [experiments/activation/verify-cross-plane-liveness.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/verify-cross-plane-liveness.selftest.mjs)
  - [experiments/activation/fixtures/cross-plane-liveness-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/fixtures/cross-plane-liveness-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0030]] extends [[ADR-0029]] + advances [[ADR-0023]] Phase 1: runCrossPlaneLiveness discovers LabVIEW planes (host + running VBox VMs with LabVIEWCLI over ssh), runs LabVIEWCLI RunVI AddTwoNumbers on each concurrently; PROVEN LIVE across 2 real activated LabVIEW 2026 planes (host + Ubuntu golden VM lba-ubuntu2404-labview2026-scratch, both 7+5=12); gate cross-plane-labview-liveness (selftest 4/4: >=2 activated distinct planes + fail-closed).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
