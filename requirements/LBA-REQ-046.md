# LBA-REQ-046: VIPM functionally installs a community package

## Governed requirement

- **Requirement:** The system shall prove VIPM functionally installs a LabVIEW community package into the golden VM's LabVIEW package library, so a fail-closed gate blocks the claim unless the operator-designated self-test package installed cleanly with its files landing in vi.lib.
- **Rationale:** [[LBA-REQ-044]] proves the provisioner installs the VIPM tool; the golden VM is "Ubuntu + LabVIEW + VIPM" ([[ADR-0023]]) only once VIPM WORKS to install a package. The operator designated g-cli (`wiresmith_technology_lib_g_cli`) as the VIPM self-test; installing it exercises real dependency resolution.
- **Fit criterion:** The operator installed g-cli via VIPM Desktop (Community Edition) on lba-golden; `validateVipmInstallReceipt` fails closed unless every package installed cleanly (No Errors, > 0 files), vi.lib gained files, the designated package is present, and the verdict-bearing digest is intact.
- **Verification:** Run `node experiments/vipm-install/verify-vipm-package-install.selftest.mjs` (8/8); gated by `vipm-functional-package-install`. Live: VIPM 26.3.1-4000 installed g-cli 3.0.1.98 + deps -> 279 files in vi.lib.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0023]] Phase 1 -- functional VIPM on the golden VM)
- Statement: The system shall prove VIPM functionally installs a LabVIEW community
  package into the golden VM's LabVIEW package library, so a fail-closed gate blocks the
  claim unless the operator-designated self-test package installed cleanly with its
  files landing in vi.lib.
- Rationale: [[LBA-REQ-044]] proves the provisioner INSTALLS the VIPM tool; the golden VM
  is only "Ubuntu + LabVIEW + VIPM" ([[ADR-0023]]) once VIPM actually WORKS to install a
  package. The operator designated g-cli (`wiresmith_technology_lib_g_cli`) as the VIPM
  self-test; installing it also exercises real dependency resolution.
- Acceptance Criteria:
  - On the from-scratch golden VM, VIPM (Community Edition) installs the self-test
    package g-cli plus its dependency closure into LabVIEW 2026.
  - Each installed package leaves a `files-installed` manifest in the VIPM package
    database and its VIs land under `vi.lib`.
  - `validateVipmInstallReceipt` fails closed unless every recorded package installed
    cleanly (`No Errors`, > 0 files), vi.lib gained files, the designated package is
    present, and the verdict-bearing digest is intact.
  - Live evidence: VIPM 26.3.1-4000 installed g-cli 3.0.1.98 (+ LUnit, LUnit-for-G-CLI,
    Rainbow Terminal) on `lba-golden`; 279 files under vi.lib; the receipt records it.
- Change Guidance: The receipt validator
  `experiments/vipm-install/vipmInstallReceipt.mjs` plus its self-test are gated by
  `vipm-functional-package-install` in `verify-local-gates` and mapped in the RTM.
  Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-046]]
- **RTM statement:** The system shall prove VIPM functionally installs a LabVIEW community package into the golden VM's LabVIEW package library, so a fail-closed gate blocks the claim unless the operator-designated self-test package installed cleanly with its files landing in vi.lib.
- **Code references:**
  - [experiments/vipm-install/vipmInstallReceipt.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vipm-install/vipmInstallReceipt.mjs)
  - [experiments/vipm-install/verify-vipm-package-install.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vipm-install/verify-vipm-package-install.selftest.mjs)
  - [experiments/vipm-install/fixtures/vipm-package-install-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vipm-install/fixtures/vipm-package-install-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1 (functional VIPM): the operator installed the designated self-test package g-cli (wiresmith_technology_lib_g_cli) via VIPM Desktop (Community Edition) on lba-golden, resolving its dependency closure (LUnit, LUnit-for-G-CLI, Rainbow Terminal); validateVipmInstallReceipt fails closed unless every package installed cleanly (No Errors, >0 files-installed), vi.lib gained files, the designated package is present, and the verdict-bearing digest is intact; PROVEN LIVE -- VIPM 26.3.1-4000 installed g-cli 3.0.1.98 + deps -> 279 files under vi.lib; gate vipm-functional-package-install (selftest 8/8).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
