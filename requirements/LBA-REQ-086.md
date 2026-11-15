# LBA-REQ-086: The cross-plane byte-reproducible extension package (a Windows build equals a Linux build)

## Governed requirement

- **Requirement:** The system shall package the `.vsix` byte-identically on the windows and linux planes -- pinning its OS-dependent zip metadata (entry timestamp, mode, version-made-by) and forcing LF on its packaged content -- so a fail-closed gate proves a windows build and a linux build of the same commit have the same sha256.
- **Rationale:** A plane is the OS the extension runs in (windows, linux); the human reviews on the windows plane and CI publishes on the linux plane, and a genuine corroboration needs a windows- AND a linux-plane witness to agree on ONE artifact. But `vsce`/`yazl` writes OS-dependent metadata (mtime from the clock, mode from `fs.stat`, a version-made-by host byte) and `tsc`/checkout can emit CRLF, so a Windows build and a Linux build of the same commit had different sha256 -- the reviewed artifact was never the shipped one, and two planes could not corroborate one identical artifact.
- **Fit criterion:** `scripts/normalize-vsix.mjs` pins every entry's timestamp (1980-01-01) + external attributes (regular file 0644) + version-made-by (Unix); `.gitattributes` forces LF on the packaged files (scoped past the Windows-captured fixtures) + `tsconfig.json` sets `newLine: lf`, so the packaged bytes depend only on the committed content, not the plane.
- **Verification:** `.github/workflows/vsix-cross-plane-repro.yml` builds `npm run package` on ubuntu-latest AND windows-latest and asserts the two sha256 are identical (fail-closed); the offline gate `vsix-cross-plane-repro-workflow-wired` guards the workflow + prerequisites; `test/normalize-vsix.mjs` covers the mode/version pinning.

## Specification

- Status: Proven
- Area: Packaging / boundary ([[ADR-0067]] -- the cross-plane byte-reproducible extension package)
- Statement: The system shall package the `.vsix` byte-identically on the windows and linux planes -- pinning its
  OS-dependent zip metadata (entry timestamp, mode, version-made-by) and forcing LF on its packaged content -- so
  a fail-closed gate proves a windows build and a linux build of the same commit have the same sha256.
- Rationale: [[ADR-0066]] made the `.vsix` reproducible on a SINGLE plane, but the plane model is that a plane is the
  OS the extension runs in (windows, linux), and a genuine corroboration needs a windows- and a linux-plane
  witness to agree on ONE artifact. Two facts blocked that: the human reviews on windows and CI publishes on
  linux, so a Windows build != a Linux build meant the reviewed `vsixSha256` ([[LBA-REQ-068]]/069) was never the
  shipped one (the v1.0.0 defect); and two independent planes each computed a different hash, so "the planes
  agree on the same `.vsix`" was unprovable. The divergence is OS-dependent zip metadata (mtime, mode, host byte)
  + CRLF-vs-LF packaged content (including `tsc` output, whose `newLine` defaults to the platform).
- Acceptance Criteria:
  - `scripts/normalize-vsix.mjs` pins, for every entry, the DOS mod-time/date (1980-01-01), the external file
    attributes (regular file, mode 0644), and the version-made-by host (Unix) -- so entry metadata no longer
    depends on the building plane's OS or umask.
  - `.gitattributes` pins LF on the files packaged into the `.vsix` (and the `experiments/` sources bundled into
    `out/acg-mcp-bundle`), scoped to avoid the Windows-captured experiment fixtures, and `tsconfig.json` sets
    `newLine: lf` so `tsc` emits LF on every plane -- the packaged content is identical regardless of a plane's
    `core.autocrlf`.
  - `.github/workflows/vsix-cross-plane-repro.yml` builds the normalized `.vsix` on `ubuntu-latest` AND
    `windows-latest` and asserts the two sha256 are identical, failing closed when they diverge.
  - The offline gate `vsix-cross-plane-repro-workflow-wired` proves the workflow builds on both planes + compares
    the sha + fails closed, and that the determinism prerequisites (`newLine: lf`, the LF `.gitattributes`) hold;
    `test/normalize-vsix.mjs` covers the mode/version pinning.
- Change Guidance: the normalizer is `scripts/normalize-vsix.mjs`; the LF pins are in `.gitattributes` +
  `tsconfig.json`; the dual-OS proof is `.github/workflows/vsix-cross-plane-repro.yml`; the offline gate is
  `vsix-cross-plane-repro-workflow-wired`. This cross-plane identity is the foundation for the two-plane
  corroboration re-seal ([[LBA-REQ-024]]/026). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.1 Packaging / boundary in [[Architecture-Packet]]
- **Decisions:** [[ADR-0067]]
- **Tests:** [[T-086]]
- **RTM statement:** The system shall package the .vsix byte-identically on the windows and linux planes -- pinning its OS-dependent zip metadata (entry timestamp, mode, version-made-by) and forcing LF on its packaged content -- so a fail-closed gate proves a windows build and a linux build of the same commit have the same sha256.
- **Code references:**
  - [scripts/normalize-vsix.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/normalize-vsix.mjs)
  - [test/normalize-vsix.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/normalize-vsix.mjs)
  - [.gitattributes](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.gitattributes)
  - [tsconfig.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tsconfig.json)
  - [.github/workflows/vsix-cross-plane-repro.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/vsix-cross-plane-repro.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0067]] the cross-plane byte-reproducible extension package: a plane is the OS the extension runs in (windows, linux); the human reviews on windows + CI publishes on linux, and a genuine corroboration needs a windows- AND a linux-plane witness to agree on ONE artifact. [[ADR-0066]] gave SAME-plane reproducibility; this strengthens it to CROSS-plane. vsce/yazl writes OS-dependent metadata (mtime from the clock, mode 0664 from fs.stat vs a faked Windows mode, a version-made-by host byte) + tsc/checkout can emit CRLF, so a Windows build != a Linux build of the same commit -> reviewed != shipped + two planes could not corroborate one artifact. scripts/normalize-vsix.mjs now pins every entry timestamp (1980-01-01) + external attributes (regular file 0644) + version-made-by (Unix); .gitattributes forces LF on the packaged files (scoped past the Windows-captured mesh-stress fixtures) + tsconfig newLine=lf makes tsc emit LF. Proven by .github/workflows/vsix-cross-plane-repro.yml (builds npm run package on ubuntu-latest AND windows-latest, asserts identical sha256, fail-closed) + offline gate vsix-cross-plane-repro-workflow-wired (workflow + prerequisites) + test/normalize-vsix.mjs (mode/version pinning). This identical artifact is the foundation for reviewed==shipped across planes + the two-plane corroboration re-seal ([[LBA-REQ-024]]/026).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
