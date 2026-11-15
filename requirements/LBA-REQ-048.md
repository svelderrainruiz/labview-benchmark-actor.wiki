# LBA-REQ-048: Golden-VM Mass Compile benchmark

## Governed requirement

- **Requirement:** The system shall benchmark the golden VM by mass-compiling the public icon-editor source with LabVIEWCLI, so a fail-closed gate proves the committed benchmark result is correctly derived and cross-plane comparable.
- **Rationale:** The golden VM exists to run objective, reproducible benchmarks (the North Star cross-plane comparison); a MassCompile of a pinned public source (ni/labview-icon-editor) is a real LabVIEW workload whose machine-independent result (VI count + bad count + success) is comparable across planes, with the compile time as the performance metric. Replaces the deferred VI Analyzer benchmark.
- **Fit criterion:** `LabVIEWCLI -OperationName MassCompile` compiles the icon-editor `resource/` source headless-as-actor; `massCompileBenchmark.mjs` records the result + a timing-invariant resultHash; `validateMassCompileReceipt` fails closed unless the resultHash re-derives, the verdict matches, the bad-VI list is consistent, and the digest is intact.
- **Verification:** Run `node experiments/mass-compile/verify-mass-compile-benchmark.selftest.mjs` (7/7); gated by `mass-compile-benchmark`. Live: MassCompile of icon-editor resource/ on lba-golden = 307 VIs/CTLs, 0 bad, succeeded, 24s.

## Specification

- Status: Proven
- Area: Deployment / benchmark ([[ADR-0023]] Phase 1 -- the golden VM as a benchmark actor)
- Statement: The system shall benchmark the golden VM by mass-compiling the public
  icon-editor source with LabVIEWCLI, so a fail-closed gate proves the committed benchmark
  result is correctly derived and cross-plane comparable.
- Rationale: The golden VM exists to run objective, reproducible benchmarks -- the North
  Star is cross-plane comparison. A MassCompile of a pinned public source
  (`ni/labview-icon-editor`) is a real LabVIEW workload whose machine-independent result
  (VI count + bad count + success) is comparable across planes, with the compile time as
  the performance metric. This replaces the deferred VI Analyzer benchmark (operator-directed).
- Acceptance Criteria:
  - `LabVIEWCLI -OperationName MassCompile` compiles the icon-editor `resource/` source
    headless-as-actor (Xvfb, VI Server 3363).
  - `massCompileBenchmark.mjs` records the result (directory, VI/CTL count, bad-VI count,
    success) plus a timing-invariant `resultHash` and the compile time.
  - `validateMassCompileReceipt` fails closed unless the `resultHash` re-derives from the
    result, the verdict matches the rule, the bad-VI list is consistent with its count, and
    the digest is intact.
  - Live evidence: MassCompile of `ni/labview-icon-editor` `resource/` on `lba-golden`
    compiled 307 VIs/CTLs with 0 bad and "operation succeeded" in ~24s; the receipt records it.
- Change Guidance: The benchmark validator `experiments/mass-compile/massCompileBenchmark.mjs`
  plus its self-test are gated by `mass-compile-benchmark` in `verify-local-gates` and mapped
  in the RTM. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-048]]
- **RTM statement:** The system shall benchmark the golden VM by mass-compiling the public icon-editor source with LabVIEWCLI, so a fail-closed gate proves the committed benchmark result is correctly derived and cross-plane comparable.
- **Code references:**
  - [experiments/mass-compile/massCompileBenchmark.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mass-compile/massCompileBenchmark.mjs)
  - [experiments/mass-compile/verify-mass-compile-benchmark.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mass-compile/verify-mass-compile-benchmark.selftest.mjs)
  - [experiments/mass-compile/fixtures/mass-compile-benchmark-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mass-compile/fixtures/mass-compile-benchmark-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0023]] Phase 1 (golden-VM benchmark, replaces deferred VI Analyzer): LabVIEWCLI -OperationName MassCompile compiles the ni/labview-icon-editor resource/ source headless-as-actor; massCompileBenchmark.mjs records the result + a timing-invariant machine-independent resultHash (directory + VI count + bad count + success) for cross-plane comparison; validateMassCompileReceipt fails closed unless the resultHash re-derives, the verdict matches, the bad-VI list is consistent, and the digest is intact; PROVEN LIVE -- MassCompile of resource/ on lba-golden = 307 VIs/CTLs, 0 bad, succeeded, 24s; gate mass-compile-benchmark (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
