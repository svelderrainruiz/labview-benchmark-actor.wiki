# LBA-REQ-051: Icon-editor Packed Library build benchmark

## Governed requirement

- **Requirement:** The system shall build the ni/labview-icon-editor Editor Packed Library inside the NI LabVIEW container as a benchmark, so a fail-closed gate proves the committed build result is correctly derived and cross-plane comparable.
- **Rationale:** The operator-directed 2-actor icon-editor grid reproduces the project's real CI (one actor builds the PPL, one runs the LUnit tests); the builder is the icon-editor's own Editor Packed Library build spec, which native LabVIEWCLI ExecuteBuildSpec runs in the NI LabVIEW container (nationalinstruments/labview:2026q1-linux) where LabVIEW is licensed + headless -- no g-cli required for the build.
- **Fit criterion:** `LabVIEWCLI -OperationName ExecuteBuildSpec` builds the Editor Packed Library from lv_icon_editor.lvproj -> lv_icon.lvlibp; `pplBuildBenchmark.mjs` records the machine-independent build identity + build time; `validatePplReceipt` fails closed unless the resultHash re-derives, the verdict matches, and the digest is intact.
- **Verification:** Run `node experiments/ppl-build/verify-ppl-build-benchmark.selftest.mjs` (7/7); gated by `ppl-build-benchmark`. Live: the NI container built lv_icon.lvlibp (2.9 MB) from icon-editor @9545c48 in 59s, succeeded.

## Specification

- Status: Proven
- Area: Deployment / benchmark ([[ADR-0033]] -- the 2-actor icon-editor grid, builder actor)
- Statement: The system shall build the ni/labview-icon-editor Editor Packed Library inside
  the NI LabVIEW container as a benchmark, so a fail-closed gate proves the committed build
  result is correctly derived and cross-plane comparable.
- Rationale: The operator-directed 2-actor icon-editor grid reproduces the project's real CI
  -- one actor builds the Packed Project Library (PPL), one runs the LUnit tests. The builder
  is the icon-editor's own "Editor Packed Library" build spec, which native `LabVIEWCLI
  ExecuteBuildSpec` runs in the NI LabVIEW container (`nationalinstruments/labview:2026q1-linux`)
  where LabVIEW is licensed + headless (RunVI known-answer confirmed) -- no g-cli required for
  the build.
- Acceptance Criteria:
  - `LabVIEWCLI -OperationName ExecuteBuildSpec` builds the "Editor Packed Library" spec of
    `lv_icon_editor.lvproj` in the NI container and emits `lv_icon.lvlibp`.
  - `pplBuildBenchmark.mjs` records the machine-independent build identity (project + target +
    build spec + generated artifact + success) plus the build time (and byte size).
  - `validatePplReceipt` fails closed unless the `resultHash` re-derives, the verdict matches
    the rule, and the digest is intact.
  - Live evidence: the NI container built `lv_icon.lvlibp` (2.9 MB) from the pinned icon-editor
    (`9545c483`) in ~59s, `ExecuteBuildSpec operation succeeded`.
- Change Guidance: The builder `experiments/ppl-build/pplBuildBenchmark.mjs` plus its
  self-test are gated by `ppl-build-benchmark` in `verify-local-gates` and mapped in the RTM.
  The companion TESTER actor (LUnit via g-cli) is the next slice per [[ADR-0033]]. Authored under
  the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0033]]
- **Tests:** [[T-051]]
- **RTM statement:** The system shall build the ni/labview-icon-editor Editor Packed Library inside the NI LabVIEW container as a benchmark, so a fail-closed gate proves the committed build result is correctly derived and cross-plane comparable.
- **Code references:**
  - [experiments/ppl-build/pplBuildBenchmark.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ppl-build/pplBuildBenchmark.mjs)
  - [experiments/ppl-build/verify-ppl-build-benchmark.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ppl-build/verify-ppl-build-benchmark.selftest.mjs)
  - [experiments/ppl-build/fixtures/ppl-build-benchmark-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ppl-build/fixtures/ppl-build-benchmark-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0033]] icon-editor container benchmarks (2-actor grid, builder actor): LabVIEWCLI -OperationName ExecuteBuildSpec builds the icon-editor Editor Packed Library spec of lv_icon_editor.lvproj inside the NI LabVIEW container nationalinstruments/labview:2026q1-linux -> lv_icon.lvlibp (native, no g-cli); pplBuildBenchmark.mjs records the machine-independent build identity (project + target + build spec + generated artifact + success) + build time; validatePplReceipt fails closed on a stale/tampered resultHash, forged verdict, no-artifact build, or tampered digest; PROVEN LIVE -- NI container built lv_icon.lvlibp (2948583 bytes) from icon-editor @9545c48 in 59s, ExecuteBuildSpec succeeded; gate ppl-build-benchmark (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
