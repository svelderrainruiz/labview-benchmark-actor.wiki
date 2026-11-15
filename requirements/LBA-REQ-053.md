# LBA-REQ-053: Icon-editor LUnit test benchmark

## Governed requirement

- **Requirement:** The system shall run the ni/labview-icon-editor LUnit suite via g-cli as a benchmark, so a fail-closed gate proves the committed test inventory is correctly derived and cross-plane comparable.
- **Rationale:** This is the TESTER actor of the 2-actor icon-editor grid (companion to the builder, [[LBA-REQ-051]]): the Rust-built g-cli ([[LBA-REQ-052]]) runs the project's real unit tests, with the LUnit framework from the CORRECT icon-editor-developer.vipc (NOT the CI-runner runner_dependencies.vipc).
- **Fit criterion:** `g-cli --lv-ver 2026 --arch 64 lunit -- -r <report.xml> lv_icon_editor.lvproj` discovers + runs the project's LUnit classes and emits a JUnit report; `lunitTestBenchmark.mjs` records the machine-independent test inventory (sorted class/case set + suite structure); `validateLunitReceipt` fails closed unless the inventory matches the total, the resultHash re-derives, the verdict matches, and the digest is intact.
- **Verification:** Run `node experiments/lunit-test/verify-lunit-test-benchmark.selftest.mjs` (7/7); gated by `lunit-test-benchmark`. Live: g-cli lunit ran the suite on lba-golden -- 4 classes / 25 cases (10 passed, 2 failed, 8 errored headless, 5 setup), well-formed report.

## Specification

- Status: Proven
- Area: Deployment / benchmark ([[ADR-0033]] -- the 2-actor icon-editor grid, tester actor)
- Statement: The system shall run the ni/labview-icon-editor LUnit suite via g-cli as a
  benchmark, so a fail-closed gate proves the committed test inventory is correctly derived
  and cross-plane comparable.
- Rationale: This is the TESTER actor of the operator-directed 2-actor icon-editor grid
  (companion to the builder, [[LBA-REQ-051]]). The Rust-built g-cli ([[LBA-REQ-052]]) runs the
  project's real unit tests via `g-cli lunit`. The LUnit framework is installed from the
  project's CORRECT `icon-editor-developer.vipc` (the developer/test dependency) -- NOT the
  CI-runner `runner_dependencies.vipc`, which needlessly bundles the g-cli VIPM package
  (the launcher is built from Rust) and the PowerShell-automation glue.
- Acceptance Criteria:
  - `g-cli --lv-ver 2026 --arch 64 lunit -- -r <report.xml> lv_icon_editor.lvproj` discovers
    the project's LUnit test classes, runs them, and emits a JUnit report.
  - `lunitTestBenchmark.mjs` records the machine-independent test inventory (sorted
    `class/case` set + suite structure) plus the observed outcomes (passed/failed/errored).
  - `validateLunitReceipt` fails closed unless the inventory length matches the total, the
    `resultHash` re-derives, the verdict matches the rule, and the digest is intact.
  - Live evidence: g-cli lunit ran the suite on `lba-golden` -- 4 LUnit classes / 25 cases
    (10 passed, 2 failed, 8 errored, 5 setup/helper), a well-formed 14.7 KB JUnit report in
    5.4 s. The 8 errors are window-geometry / INI tests that need a real editor window,
    unavailable under headless xvfb.
- Change Guidance: The tester `experiments/lunit-test/lunitTestBenchmark.mjs` plus its
  self-test are gated by `lunit-test-benchmark` in `verify-local-gates` and mapped in the
  RTM. The benchmark asserts the tester actor EXECUTED the suite + produced a well-formed
  report matching its inventory (the machine-independent identity), not that the icon-editor
  tests are all green (outcomes are environment-dependent). With builder ([[LBA-REQ-051]]) +
  tester proven, the 2-actor icon-editor grid is complete. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0033]]
- **Tests:** [[T-053]]
- **RTM statement:** The system shall run the ni/labview-icon-editor LUnit suite via g-cli as a benchmark, so a fail-closed gate proves the committed test inventory is correctly derived and cross-plane comparable.
- **Code references:**
  - [experiments/lunit-test/lunitTestBenchmark.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/lunit-test/lunitTestBenchmark.mjs)
  - [experiments/lunit-test/verify-lunit-test-benchmark.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/lunit-test/verify-lunit-test-benchmark.selftest.mjs)
  - [experiments/lunit-test/fixtures/lunit-test-benchmark-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/lunit-test/fixtures/lunit-test-benchmark-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0033]] icon-editor container benchmarks (2-actor grid, tester actor): the Rust-built g-cli ([[LBA-REQ-052]]) runs g-cli --lv-ver 2026 --arch 64 lunit -- -r <report> lv_icon_editor.lvproj with the LUnit framework from icon-editor-developer.vipc (NOT runner_dependencies.vipc); lunitTestBenchmark.mjs records the machine-independent test inventory (sorted class/case set + suite structure), outcomes recorded but not hashed; validateLunitReceipt fails closed on an inventory/total mismatch, a stale/tampered resultHash, a forged verdict, or a tampered digest; PROVEN LIVE -- g-cli lunit ran the icon-editor suite on lba-golden @9545c48, 4 LUnit classes / 25 cases (10 passed, 2 failed, 8 errored headless, 5 setup), well-formed JUnit report; gate lunit-test-benchmark (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
