# LBA-REQ-001: Standalone extraction of hooking and agentic infrastructure

## Specification

- Status: Proposed
- Area: Packaging
- Statement: The hooking and agentic infrastructure currently developed on
  `vi-history-suite` `develop`/`prototype` shall be packaged as a **standalone
  VS Code extension** (`labview-benchmark-actor`) with no build- or run-time
  dependency on `vi-history-suite` internals.
- Acceptance Criteria:
  - The extension builds, packages (`.vsix`), and activates without any
    `vi-history-suite`-private module on its dependency graph.
  - Shared logic reused from `vi-history-suite` is vendored or published as an
    explicit dependency with a pinned version, not referenced by relative path.
  - The extracted surface is enumerated (a manifest of moved modules) so the
    origin in `vi-history-suite` can be retired or redirected deterministically.
- Change Guidance: Prefer a clean dependency boundary over a fork; record the
  moved-module manifest in the CM plan.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.1 Packaging / boundary in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-001]]
- **RTM statement:** The system shall extract the hooking and agentic infrastructure from vi-history-suite into a standalone labview-benchmark-actor VS Code extension.
- **Code references:**
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [docs/cm/moved-module-manifest.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/cm/moved-module-manifest.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [experiments/vsix-install/golden-vm-install-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vsix-install/golden-vm-install-receipt.json)
  - [experiments/vsix-install/codespace-install-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vsix-install/codespace-install-receipt.json)

### RTM notes

Standalone VS Code extension COMPLETE + boundary-clean: root package.json manifest (engines.vscode ^1.85, 4 contributed commands) + src/extension.ts wrapping the lbabus coordination bus (show-capabilities/poll-bus/post-note/open-viewer, depends only on vscode + node builtins) compiles clean via tsc, PACKAGES clean to a .vsix (vsce, 9 files), and activate() registers the 4-command surface + prerequisite-remediation (test/extension-activation.mjs, npm test). docs/cm/moved-module-manifest.json enumerates the extracted surface (AC #3); the verify-local-gates [[T-001]] boundary gate asserts the manifest surface + NO vi-history-suite dependency + every moved-module surface exists on disk. The extraction is PROVEN end-to-end by installing + activating the SAME .vsix on BOTH deployment targets ([[LBA-REQ-002]] Proven): a GitHub Codespace -- the devcontainer base image (javascript-node:1-22) builds + activates it via postCreate + npm test (codespace-install-receipt.json) -- and a real Vagrant golden-box VM -- Windows 11 Pro, WIN uploaded the .vsix over WinRM, installed via code --install-extension, and code --list-extensions --show-versions resolves the id@version (golden-vm-install-receipt.json).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
