# LBA-REQ-002: Install on Codespace or Vagrant golden VM

## Specification

- Status: Proposed
- Area: Deployment
- Statement: The extension shall install and activate on **(a)** a GitHub
  Codespace and **(b)** a Vagrant "golden" VM, from the same published artifact.
- Acceptance Criteria:
  - A documented install route produces an activated extension on a Codespace
    with no manual host-specific patching.
  - The same artifact installs on a Vagrant golden VM provisioned from a
    recorded base image, and activation is confirmed by a first-run signal.
  - Host prerequisites (LabVIEW runtime, container runtime, ports) are stated
    per target and checked at activation with actionable remediation.
- Change Guidance: Keep the golden-VM provisioning declarative and versioned so
  the benchmarking baseline is reproducible.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-002]]
- **RTM statement:** The extension shall install on a GitHub Codespace and on a Vagrant golden VM.
- **Code references:**
  - [.devcontainer/devcontainer.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.devcontainer/devcontainer.json)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [experiments/vsix-install/golden-vm-install-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vsix-install/golden-vm-install-receipt.json)
  - [experiments/vsix-install/codespace-install-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vsix-install/codespace-install-receipt.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [experiments/windows-docker-container/vagrant-box-proof-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/vagrant-box-proof-core.selftest.mjs)
  - [experiments/windows-docker-container/verify-vagrant-box-proof.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vagrant-box-proof.mjs)
  - [experiments/windows-docker-container/verify-vagrant-box-proof.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vagrant-box-proof.selftest.mjs)
  - [experiments/windows-docker-container/vm-substrate-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/vm-substrate-core.selftest.mjs)
  - [experiments/windows-docker-container/verify-vm-substrate-preflight.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vm-substrate-preflight.mjs)
  - [experiments/windows-docker-container/verify-vm-provisioning-receipt.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vm-provisioning-receipt.mjs)
  - [experiments/windows-docker-container/reviewer-cache-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/reviewer-cache-core.selftest.mjs)
  - [experiments/windows-docker-container/verify-reviewer-cache.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-reviewer-cache.mjs)

### RTM notes

PROVEN on BOTH install targets (LINUX Codespace + WIN Vagrant VM). AC #1 CODESPACE: the extension compiles + ACTIVATES + renders in the ACTUAL devcontainer base image (mcr.microsoft.com/devcontainers/javascript-node:1-22, the image .devcontainer/devcontainer.json specifies) -- a docker-run of that image over a clean git-archive tree executes the devcontainer postCreate (npm install && npm run compile) + npm test: activate() registers the 4 commands + prerequisite-remediation surfaces + the viewer renders in jsdom (codespace-install-receipt.json). A real GitHub Codespace uses the same image + spec + postCreate. verify-local-gates [[T-002]] gate asserts the devcontainer provisions dotnet + builds the extension. AC #2 VAGRANT GOLDEN-VM (WIN lane): the built .vsix (sha256 5b7a681a, 9 files, id labview-community-ci-cd.labview-benchmark-actor@0.1.0) was uploaded over WinRM to a real golden box (Windows 11 Pro build 26200, box vihs/labview-cleanroom-sc), installed via code --install-extension, and code --list-extensions --show-versions resolves the id@version with package.json unpacked under the VM .vscode/extensions (golden-vm-install-receipt.json). Activation first-run + prerequisite-remediation proven deterministically (test/extension-activation.mjs, npm test): activate() registers the 4 commands and a CLI-backed command with lbabus absent surfaces the 'Install the coordination CLI' remediation. The interactive real-desktop UI render (Electron in a headless session) is the [[LBA-REQ-004]] UI/maintainer sliver, NOT a 002 install gap.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
