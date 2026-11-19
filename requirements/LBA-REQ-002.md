# LBA-REQ-002: Install on Codespace or Vagrant golden VM

## Status

Proposed

## Area

Deployment

## Statement

The extension shall install and activate on **(a)** a GitHub
Codespace and **(b)** a Vagrant "golden" VM, from the same published artifact.

## Rationale



## Acceptance Criteria

- A documented install route produces an activated extension on a Codespace
  with no manual host-specific patching.
- The same artifact installs on a Vagrant golden VM provisioned from a
  recorded base image, and activation is confirmed by a first-run signal.
- Host prerequisites (LabVIEW runtime, container runtime, ports) are stated
  per target and checked at activation with actionable remediation.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Keep the golden-VM provisioning declarative and versioned so
the benchmarking baseline is reproducible.

## TestID

[[T-002]]

## CodeRef

.devcontainer/devcontainer.json; package.json; experiments/vsix-install/golden-vm-install-receipt.json; experiments/vsix-install/codespace-install-receipt.json; test/extension-activation.mjs; experiments/windows-docker-container/vagrant-box-proof-core.selftest.mjs; experiments/windows-docker-container/verify-vagrant-box-proof.mjs; experiments/windows-docker-container/verify-vagrant-box-proof.selftest.mjs; experiments/windows-docker-container/vm-substrate-core.selftest.mjs; experiments/windows-docker-container/verify-vm-substrate-preflight.mjs; experiments/windows-docker-container/verify-vm-provisioning-receipt.mjs; experiments/windows-docker-container/reviewer-cache-core.selftest.mjs; experiments/windows-docker-container/verify-reviewer-cache.mjs

## RTM Status

Proven
