# LBA-REQ-001: Standalone extraction of hooking and agentic infrastructure

## Status

Proposed

## Area

Packaging

## Statement

The hooking and agentic infrastructure currently developed on
`vi-history-suite` `develop`/`prototype` shall be packaged as a **standalone
VS Code extension** (`labview-benchmark-actor`) with no build- or run-time
dependency on `vi-history-suite` internals.

## Rationale



## Acceptance Criteria

- The extension builds, packages (`.vsix`), and activates without any
  `vi-history-suite`-private module on its dependency graph.
- Shared logic reused from `vi-history-suite` is vendored or published as an
  explicit dependency with a pinned version, not referenced by relative path.
- The extracted surface is enumerated (a manifest of moved modules) so the
  origin in `vi-history-suite` can be retired or redirected deterministically.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Prefer a clean dependency boundary over a fork; record the
moved-module manifest in the CM plan.

## TestID

[[T-001]]

## CodeRef

package.json; src/extension.ts; docs/cm/moved-module-manifest.json; test/extension-activation.mjs; experiments/vsix-install/golden-vm-install-receipt.json; experiments/vsix-install/codespace-install-receipt.json

## RTM Status

Proven
