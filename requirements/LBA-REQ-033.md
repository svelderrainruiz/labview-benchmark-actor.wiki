# LBA-REQ-033: Personal golden-VM onboarding for the LabVIEW community

## Governed requirement

- **Requirement:** The system shall provision a from-scratch Ubuntu 24.04 golden VM with activated LabVIEW 2026 Community Edition plus VIPM, confirming the activation with a headless probe VI before registering the VM as a mesh actor.
- **Rationale:** The single biggest gap is that a community member cannot yet get a reproducible LabVIEW benchmark environment from scratch; a one-command Ubuntu provisioner with functional activation confirmation and a locally-minted personal golden VM unlocks the Linux plane and community onboarding ([[ADR-0023]], builds on the Windows golden box).
- **Fit criterion:** `lba init` provisions Ubuntu 24.04 Noble, installs `ni-labview-2026-community` plus `vipm` from the NI apt repo, and after the interactive activation a headless `LabVIEWCLI` `RunVI` probe emits an `activation-receipt@1` whose success gates minting the local golden VM plus its `mesh-actors.csv` registration; the confirmation is deterministically replayable offline from a committed receipt.
- **Verification:** Proven: `lba init` (`scripts/lba.mjs`) composes the six First Win flow steps from their Proven slices; `firstWinOnboarding.mjs` gates that every step resolves to a committed realization and that activation was confirmed live on `lba-golden`. Run `node experiments/first-win/verify-first-win-onboarding.selftest.mjs` (7/7); gated by `first-win-onboarding`; tracked as [[T-033]].

## Specification

- Status: Proven
- Area: Deployment / onboarding (personal golden VM, Ubuntu + LabVIEW CE)
- Statement: The system shall provision a from-scratch Ubuntu 24.04 golden VM
  with activated LabVIEW 2026 Community Edition plus VIPM, confirming the
  activation with a headless probe VI before registering the VM as a mesh actor.
- Rationale: The single most valuable missing capability (maintainer interview,
  2026-08) is fully-automated, from-scratch provisioning of a Ubuntu VM with
  LabVIEW Community Edition + VIPM, so that once the member activates them the
  tool confirms activation and mints their personal golden VM. The proven golden
  box today is Windows-only, which excludes the Linux community and blocks the OS
  axis of cross-plane comparison. On-host inspection confirms the concrete spine:
  LabVIEW 2026 CE for Linux installs from the NI apt repo, ships `LabVIEWCLI`
  headless operations, and installs VIPM; activation is interactive ([[ADR-0023]]).
- Acceptance Criteria:
  - `lba init` detects the host (Windows / Linux) and hypervisor (VirtualBox +
    Vagrant, or Hyper-V/WSL2 on Windows) and provisions a clean Ubuntu 24.04
    (Noble) VM.
  - The NI apt repo is added with the committed GPG key and
    `ni-labview-2026-community` plus `vipm` install non-interactively.
  - Activation is a hybrid step: the member signs in to their NI account and
    activates; automation handles everything before and after.
  - Activation is confirmed functionally by a headless `LabVIEWCLI -OperationName
    RunVI ... -Headless` probe VI that emits a signed `activation-receipt@1`; a
    functional probe is chosen over parsing NI license files.
  - On a confirmed receipt the personal golden VM is minted locally (a
    re-importable box, no shared registry) and registered as an actor in
    `mesh-actors.csv`.
- Change Guidance: COVERED by composition -- `lba init` (`scripts/lba.mjs`) orchestrates
  the six roadmap Sec 4 flow steps, each realized by a Proven slice ([[LBA-REQ-044]] provisioner
  installs LabVIEW + VIPM, [[LBA-REQ-049]] headless readiness, [[LBA-REQ-038]] activation receipt,
  [[LBA-REQ-039]] mesh registration); `experiments/first-win/firstWinOnboarding.mjs` composes them
  into a `first-win-onboarding@1` receipt and the `first-win-onboarding` gate fails closed unless
  every step resolves to a committed realization and activation was confirmed live (proven
  end-to-end on `lba-golden`: fresh Ubuntu 24.04 VM -> LabVIEW 2026 CE + VIPM -> NI-account
  activation -> headless RunVI 42). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-033]]
- **RTM statement:** The system shall provision a from-scratch Ubuntu 24.04 golden VM with activated LabVIEW 2026 Community Edition plus VIPM, confirming the activation with a headless probe VI before registering the VM as a mesh actor.
- **Code references:**
  - [scripts/lba.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/lba.mjs)
  - [experiments/first-win/firstWinOnboarding.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/first-win/firstWinOnboarding.mjs)
  - [experiments/first-win/verify-first-win-onboarding.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/first-win/verify-first-win-onboarding.selftest.mjs)
  - [experiments/first-win/fixtures/first-win-onboarding-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/first-win/fixtures/first-win-onboarding-receipt.json)
  - [cleanroom/ubuntu-labview/build-virtualbox.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/build-virtualbox.sh)
  - [cleanroom/ubuntu-labview/provision-guest.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/provision-guest.sh)
  - [experiments/activation/probe-activation.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/probe-activation.sh)
  - [experiments/activation/registerMeshActor.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/registerMeshActor.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1 First Win -- COVERED by composition: lba init (scripts/lba.mjs) orchestrates the six roadmap flow steps, each realized by a Proven slice (provision [[LBA-REQ-044]], headless-ready [[LBA-REQ-049]], activation-receipt [[LBA-REQ-038]], mesh-registration [[LBA-REQ-039]]); firstWinOnboarding.mjs composes them into first-win-onboarding@1 and validates every step resolves + activation confirmed; PROVEN LIVE end-to-end on lba-golden (fresh Ubuntu 24.04 VM -> LabVIEW 2026 CE + VIPM -> operator NI-account activation -> headless RunVI 42 -> VIPM g-cli install -> MassCompile clean); gate first-win-onboarding (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
