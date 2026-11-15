# LBA-REQ-044: Remotely automatable Ubuntu golden base and provisioner

## Governed requirement

- **Requirement:** The system shall provision the from-scratch Ubuntu golden VM with a remotely automatable base before human login, preserve that proof in every production golden clone, then install both LabVIEW 2026 Community and VIPM, so fail-closed gates block the build when OpenSSH, Git, supported guest utilities, LabVIEW, or VIPM are omitted.
- **Rationale:** [[ADR-0023]]'s golden VM is Ubuntu + LabVIEW + VIPM, but a clean Ubuntu clone required a 20+ minute graphical-login/manual-SSH bootstrap and later Git installation before maintained provisioning could begin. VirtualBox's supported unattended post-install hook makes the base remotely automatable without moving LabVIEW or activation into that early trust boundary; binding the receipt into production packaging prevents later clones from losing the proven base.
- **Fit criterion:** `build-virtualbox.sh` supplies the maintained `base-bootstrap.sh` post-install template, an explicit host-loopback-only NAT forward, and a credential file rather than a credential argument; the bootstrap installs/enables OpenSSH, Git, and `virtualbox-guest-utils`, then emits a first-boot receipt. The production golden Vagrantfile revalidates that receipt on each clone, and `golden-activation-cycle.ps1` binds it plus exact definition metadata into the package receipt before any halt or package mutation. The separate `provision-guest.sh` installs `ni-labview-2026-community` (NI apt, committed key) + VIPM from `packages.jki.net`.
- **Verification:** Run `node test/ubuntu-base-bootstrap.mjs`, `node test/ubuntu-golden-box.mjs`, and `node experiments/provisioner/verify-provisioner-labview-vipm.selftest.mjs`; the tests fail closed on a missing package/service/hook, secret-bearing CLI value, non-loopback NAT rule, missing or stale receipt, definition drift, incomplete package guard, or omitted later install.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0023]] Phase 1 -- the from-scratch golden-VM provisioner)
- Statement: The system shall provision the from-scratch Ubuntu golden VM with a
  remotely automatable base before human login, preserve that proof in every
  production golden clone, then install both LabVIEW 2026 Community and VIPM, so
  fail-closed gates block the build when OpenSSH, Git, supported guest utilities,
  LabVIEW, or VIPM are omitted.
- Rationale: [[ADR-0023]]'s golden VM is "Ubuntu + LabVIEW + VIPM", but a clean Ubuntu
  base previously required graphical login before OpenSSH and Git were available.
  The unattended hook establishes that boundary before login. The production
  definition and package receipt must retain it so a later golden clone cannot lose
  remote automation while continuing to appear valid.
- Acceptance Criteria:
  - `build-virtualbox.sh` invokes the supported unattended post-install template,
    accepts the disposable credential only by private file, and binds SSH only to an
    operator-selected host-loopback NAT port.
  - `base-bootstrap.sh` installs and enables OpenSSH, Git, and supported VirtualBox
    guest utilities, then emits a machine-readable first-boot PASS receipt.
  - `production-golden-box.Vagrantfile` fails closed when that receipt is missing or
    stale, and its governed metadata binds the exact definition digest.
  - `golden-activation-cycle.ps1 -Mode Package` validates and binds the base receipt
    before any existing box deletion, VM halt, or Vagrant packaging, in addition to
    the console, activation, and identity-freshness guards.
  - `cleanroom/ubuntu-labview/provision-guest.sh` installs `ni-labview-2026-community`
    from the NI apt repo signed by the committed keyring.
  - It installs VIPM from the JKI package server
    (`https://packages.jki.net/vipm/preview/vipm_latest_preview_amd64.deb`) via
    `dpkg -i` + `apt-get install -f`, idempotent via a `dpkg -s vipm` guard.
  - The deterministic base, golden-box, and provisioner tests fail closed unless all
    early and later boundaries remain present.
  - Live evidence: VIPM 26.3.1-4000 was installed on the real scratch VM
    (`lba-ubuntu2404-labview2026-scratch`) from the JKI source; the receipt records it.
- Change Guidance: The base and golden-box tests plus
  `experiments/provisioner/checkProvisioner.mjs` are gated by
  `ubuntu-base-bootstrap-prerequisites`, `ubuntu-production-golden-box`, and
  `provisioner-installs-labview-and-vipm` in `verify-local-gates` and mapped in the
  RTM. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-044]]
- **RTM statement:** The system shall provision the from-scratch Ubuntu golden VM with a remotely automatable base before human login, preserve that proof in every production golden clone, then install both LabVIEW 2026 Community and VIPM, so fail-closed gates block the build when OpenSSH, Git, supported guest utilities, LabVIEW, or VIPM are omitted.
- **Code references:**
  - [cleanroom/ubuntu-labview/build-virtualbox.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/build-virtualbox.sh)
  - [cleanroom/ubuntu-labview/base-bootstrap.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/base-bootstrap.sh)
  - [cleanroom/ubuntu-labview/production-golden-box.Vagrantfile](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/production-golden-box.Vagrantfile)
  - [cleanroom/ubuntu-labview/production-golden-box.metadata.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/production-golden-box.metadata.json)
  - [cleanroom/ubuntu-labview/production-golden-base-proof.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/production-golden-base-proof.json)
  - [cleanroom/ubuntu-labview/golden-activation-cycle.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/golden-activation-cycle.ps1)
  - [scripts/verify-ubuntu-base-bootstrap.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/verify-ubuntu-base-bootstrap.mjs)
  - [scripts/verify-ubuntu-golden-box.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/verify-ubuntu-golden-box.mjs)
  - [test/ubuntu-base-bootstrap.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/ubuntu-base-bootstrap.mjs)
  - [test/ubuntu-golden-box.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/ubuntu-golden-box.mjs)
  - [experiments/provisioner/checkProvisioner.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner/checkProvisioner.mjs)
  - [experiments/provisioner/verify-provisioner-labview-vipm.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner/verify-provisioner-labview-vipm.selftest.mjs)
  - [experiments/provisioner/fixtures/provisioner-vipm-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner/fixtures/provisioner-vipm-receipt.json)
  - [cleanroom/ubuntu-labview/provision-guest.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/provision-guest.sh)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1: VirtualBox unattended installation invokes a maintained fail-closed base bootstrap before first login. It installs and enables OpenSSH, Git, and virtualbox-guest-utils, emits a first-boot machine receipt, accepts the disposable credential only by private file, redacts VirtualBox credential diagnostics, and exposes SSH only through an operator-selected 127.0.0.1 NAT forward. The production golden definition revalidates that receipt on every clone; package mode validates and binds the base receipt plus exact definition metadata before any box deletion, VM halt, or Vagrant package mutation. The separate provision-guest.sh remains responsible for unactivated ni-labview-2026-community + VIPM. Deterministic base, golden-box, and provisioner tests cover all boundaries.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
