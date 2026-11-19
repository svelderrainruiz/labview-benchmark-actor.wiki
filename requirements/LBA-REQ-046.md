# LBA-REQ-046: VIPM functionally installs a community package

## Status

Proven

## Area

Deployment / onboarding ([[ADR-0023]] Phase 1 -- functional VIPM on the golden VM)

## Statement

The system shall prove VIPM functionally installs a LabVIEW community
package into the golden VM's LabVIEW package library, so a fail-closed gate blocks the
claim unless the operator-designated self-test package installed cleanly with its
files landing in vi.lib.

## Rationale

[[LBA-REQ-044]] proves the provisioner INSTALLS the VIPM tool; the golden VM
is only "Ubuntu + LabVIEW + VIPM" ([[ADR-0023]]) once VIPM actually WORKS to install a
package. The operator designated g-cli (`wiresmith_technology_lib_g_cli`) as the VIPM
self-test; installing it also exercises real dependency resolution.

## Acceptance Criteria

- On the from-scratch golden VM, VIPM (Community Edition) installs the self-test
  package g-cli plus its dependency closure into LabVIEW 2026.
- Each installed package leaves a `files-installed` manifest in the VIPM package
  database and its VIs land under `vi.lib`.
- `validateVipmInstallReceipt` fails closed unless every recorded package installed
  cleanly (`No Errors`, > 0 files), vi.lib gained files, the designated package is
  present, and the verdict-bearing digest is intact.
- Live evidence: VIPM 26.3.1-4000 installed g-cli 3.0.1.98 (+ LUnit, LUnit-for-G-CLI,
  Rainbow Terminal) on `lba-golden`; 279 files under vi.lib; the receipt records it.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The receipt validator
`experiments/vipm-install/vipmInstallReceipt.mjs` plus its self-test are gated by
`vipm-functional-package-install` in `verify-local-gates` and mapped in the RTM.
Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-046]]

## CodeRef

experiments/vipm-install/vipmInstallReceipt.mjs; experiments/vipm-install/verify-vipm-package-install.selftest.mjs; experiments/vipm-install/fixtures/vipm-package-install-receipt.json; experiments/verify-local-gates.mjs

## RTM Status

Proven
