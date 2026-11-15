# LBA-REQ-017: LabVIEW authoring-lane dependency manifest

## Governed requirement

- **Requirement:** The system shall record every LabVIEW authoring-lane dependency as a version-pinned entry in a governed dependency manifest.
- **Rationale:** The authoring lane (`labview_assistant` + its DQMH dependency + the `.vipb` VI-Package build) must build reproducibly on the Windows clean room, which requires every dependency pinned to a concrete, verifiable version rather than a floating reference.
- **Fit criterion:** `experiments/labview-authoring/dep-manifest.json` records each authoring dependency with a `pinStatus` of `resolved` (a concrete git SHA, pip version, or vipc) or `tbd-*`, and the verifier rejects a bad schema, a malformed SHA, an unknown plane, a missing python bitness, a bad `pinStatus`, or a `resolved` entry with an empty version.
- **Verification:** Run `node experiments/labview-authoring/verify-dep-manifest.mjs` and `verify-dep-manifest.selftest.mjs`; both gated in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Authoring lane (Windows/ActiveX build reproducibility)
- Statement: The system shall record every LabVIEW authoring-lane dependency as
  a version-pinned entry in a governed dependency manifest.
- Rationale: The authoring lane (`labview_assistant` + its DQMH dependency + the
  `.vipb` VI-Package build) must build reproducibly on the Windows clean room,
  which requires every dependency pinned to a concrete, verifiable version rather
  than a floating reference.
- Acceptance Criteria:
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
- Change Guidance: Keep the manifest single-purpose (pin format + shape only, not
  live resolution) so the check stays deterministic and offline. Authored under
  the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-017]]
- **RTM statement:** The system shall record every LabVIEW authoring-lane dependency as a version-pinned entry in a governed dependency manifest.
- **Code references:**
  - [experiments/labview-authoring/dep-manifest.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/labview-authoring/dep-manifest.json)
  - [experiments/labview-authoring/verify-dep-manifest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/labview-authoring/verify-dep-manifest.mjs)
  - [experiments/labview-authoring/verify-dep-manifest.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/labview-authoring/verify-dep-manifest.selftest.mjs)

### RTM notes

Authoring-lane dependency manifest (dep-manifest@1): each dependency pinned resolved (concrete git SHA / pip version / vipc) or tbd-*; verify-dep-manifest validates shape + pin format fail-closed (bad schema / SHA / plane / python bitness / pinStatus / resolved-but-empty rejected), gated in verify-local-gates. Authored 2026-08-01 to home the labview-authoring tests that already reference LBA-REQ-017 (test->requirement mapping directive).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
