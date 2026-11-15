# LBA-REQ-049: Golden-VM provisioner headless-LabVIEW readiness

## Governed requirement

- **Requirement:** The system shall verify the golden-VM provisioner installs every headless-LabVIEW prerequisite -- Xvfb, VI Server (TCP 3363) configuration for both LabVIEW executable basenames, quoted access lists, and the post-install reboot -- so a fail-closed gate proves a fresh one-command provision yields a headless-benchmark-ready VM.
- **Rationale:** The First Win is a one-command golden VM, but a fresh provision was NOT headless-ready until three fixes were applied by hand during bring-up (Xvfb, VI Server config for both `labview.conf` and `labviewcommunity.conf`, a post-install reboot); folding those into `provision-guest.sh` and gating the provisioner's completeness keeps that hard-won knowledge from silently regressing.
- **Fit criterion:** `provision-guest.sh` installs Xvfb, writes the VI Server config into both exe-basename config files with quoted access lists, and addresses the reboot; `provisionerReadiness.mjs` validates the committed receipt against the ACTUAL script text and fails closed if any prerequisite is missing, the ready verdict is forged, or the digest is tampered.
- **Verification:** Run `node experiments/provisioner-readiness/verify-provisioner-readiness.selftest.mjs` (7/7); gated by `provisioner-headless-readiness`. Live: the hardened `provision-guest.sh` satisfies all 6 headless-readiness checks.

## Specification

- Status: Proven
- Area: Deployment / provisioning ([[ADR-0023]] Phase 1 -- the one-command golden VM)
- Statement: The system shall verify the golden-VM provisioner installs every
  headless-LabVIEW prerequisite -- Xvfb, VI Server (TCP 3363) configuration for both LabVIEW
  executable basenames, quoted access lists, and the post-install reboot -- so a fail-closed
  gate proves a fresh one-command provision yields a headless-benchmark-ready VM.
- Rationale: The near-term First Win is a one-command from-scratch golden VM, but a fresh
  provision was NOT headless-ready until three fixes were applied by hand during bring-up:
  Xvfb was missing, the VI Server config had to be written for BOTH `labview.conf` and
  `labviewcommunity.conf` (LabVIEW picks its config file by the launched exe basename), and
  the install needed a reboot before VI Server would bind :3363. Folding those into the
  provisioner and gating its completeness keeps that knowledge from silently regressing.
- Acceptance Criteria:
  - `provision-guest.sh` apt-installs `xvfb` (headless display for `LabVIEWCLI` over SSH).
  - It writes the VI Server config (`server.tcp.enabled`, port 3363, quoted access lists)
    into both `labview.conf` and `labviewcommunity.conf` under the primary user's home.
  - It addresses the post-install reboot (documented, with an opt-in `PROVISION_REBOOT=1`).
  - `validateReadinessReceipt` re-derives the checks from the ACTUAL script text and fails
    closed if any prerequisite is absent, the ready verdict is forged, or the digest is
    tampered.
- Change Guidance: The verifier `experiments/provisioner-readiness/provisionerReadiness.mjs`
  plus its self-test are gated by `provisioner-headless-readiness` in `verify-local-gates`
  and mapped in the RTM. The committed receipt is bound to the real `provision-guest.sh`, so
  editing the provisioner requires regenerating the fixture. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-049]]
- **RTM statement:** The system shall verify the golden-VM provisioner installs every headless-LabVIEW prerequisite (Xvfb, VI Server config for both LabVIEW executable basenames, quoted access lists, post-install reboot), so a fail-closed gate proves a fresh one-command provision yields a headless-benchmark-ready VM.
- **Code references:**
  - [cleanroom/ubuntu-labview/provision-guest.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/cleanroom/ubuntu-labview/provision-guest.sh)
  - [experiments/provisioner-readiness/provisionerReadiness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner-readiness/provisionerReadiness.mjs)
  - [experiments/provisioner-readiness/verify-provisioner-readiness.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner-readiness/verify-provisioner-readiness.selftest.mjs)
  - [experiments/provisioner-readiness/fixtures/provisioner-headless-readiness-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provisioner-readiness/fixtures/provisioner-headless-readiness-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1 (one-command golden VM): the hardened provision-guest.sh installs Xvfb + writes the VI Server (:3363) config into BOTH labview.conf and labviewcommunity.conf (LabVIEW picks its config by exe basename) with quoted access lists + addresses the post-install reboot; provisionerReadiness.mjs validates the committed receipt against the ACTUAL script text and fails closed if any prerequisite is missing, the ready verdict is forged, or the digest is tampered; folds in the three headless-readiness fixes discovered by hand during lba-golden bring-up; gate provisioner-headless-readiness (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
