# LBA-REQ-017: LabVIEW authoring-lane dependency manifest

## Status

Proven

## Area

Authoring lane (Windows/ActiveX build reproducibility)

## Statement

The system shall record every LabVIEW authoring-lane dependency as
a version-pinned entry in a governed dependency manifest.

## Rationale

The authoring lane (`labview_assistant` + its DQMH dependency + the
`.vipb` VI-Package build) must build reproducibly on the Windows clean room,
which requires every dependency pinned to a concrete, verifiable version rather
than a floating reference.

## Acceptance Criteria

- `experiments/labview-authoring/dep-manifest.json` (`dep-manifest@1`) records
  each authoring dependency with a `pinStatus` of `resolved` — carrying a
  concrete git SHA, pip version, or vipc — or `tbd-*` (a pin LINUX still has to
  verify on the VM; allowed to omit its concrete value but not its shape).
- `verify-dep-manifest.mjs` validates the manifest shape and pin format
  fail-closed: it rejects a bad schema, a malformed SHA, an unknown plane, a
  missing python bitness, a bad `pinStatus`, or a `resolved` entry with an
  empty version.
- Gated: `verify-dep-manifest.mjs` + `verify-dep-manifest.selftest.mjs` run in
  `verify-local-gates` (an authoring-namespaced check).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Keep the manifest single-purpose (pin format + shape only, not
live resolution) so the check stays deterministic and offline. Authored under
the `repo-standards-review` singular-requirement directive (one `shall`).

## TestID

[[T-017]]

## CodeRef

experiments/labview-authoring/dep-manifest.json; experiments/labview-authoring/verify-dep-manifest.mjs; experiments/labview-authoring/verify-dep-manifest.selftest.mjs

## RTM Status

Proven
