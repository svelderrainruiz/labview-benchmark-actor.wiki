# LBA-REQ-050: Cross-plane benchmark grid

## Governed requirement

- **Requirement:** The system shall unify the golden-VM LabVIEW benchmarks into a cross-plane grid that records, per benchmark, the machine-independent identity on each plane and the performance metric, so a fail-closed gate proves identities agree across planes and no determinism violation is admitted.
- **Rationale:** The golden VM exists to enable objective, reproducible cross-plane comparison (the North Star); a single generated grid that shows every benchmark's identity agreement across planes plus its performance is the artifact that comparison is for, and gating it fail-closed makes a cross-plane determinism violation impossible to merge.
- **Fit criterion:** `benchmarkGrid.mjs` assembles the committed per-benchmark cross-plane receipts into `cross-plane-benchmark-grid@1`, deriving per-benchmark identity agreement + consensus and rendering `docs/benchmarks/benchmark-grid.md`; `validateBenchmarkGrid` fails closed on a benchmark whose planes disagree, a forged agreement/verdict, or a tampered digest.
- **Verification:** Run `node experiments/benchmark-grid/verify-benchmark-grid.selftest.mjs` (7/7); gated by `cross-plane-benchmark-grid`. Live: VI Analyzer (host + scratch VM) resultHash 0419a449; Mass Compile icon-editor resource/ resultHash bf722123 agrees across the OS axis -- host + lba-golden VM (Linux) + win-VITLT-SERGIO (Windows LabVIEW 2026), 3/3 planes; compile 39s host / 24s VM / 211s Windows.

## Specification

- Status: Proven
- Area: Deployment / cross-plane comparison ([[ADR-0031]]; roadmap Phase 4)
- Statement: The system shall unify the golden-VM LabVIEW benchmarks into a cross-plane
  grid that records, per benchmark, the machine-independent identity on each plane and the
  performance metric, so a fail-closed gate proves identities agree across planes and no
  determinism violation is admitted.
- Rationale: The golden VM exists to enable objective, reproducible cross-plane comparison
  -- the North Star. A single generated grid that shows every benchmark's identity
  agreement across planes (proof LabVIEW reproduces) plus its performance (the actual
  benchmark) is the artifact that comparison is for; gating it fail-closed makes a
  cross-plane determinism violation impossible to merge. First slice of the benchmark-grid
  arc (roadmap Phase 4), now proven across the OS axis (Linux + Windows).
- Acceptance Criteria:
  - `benchmarkGrid.mjs` assembles committed per-benchmark cross-plane receipts into a
    `cross-plane-benchmark-grid@1` receipt, deriving each benchmark's identity agreement +
    consensus hash from its planes.
  - The grid is OK iff no benchmark's planes disagree on identity AND at least one
    benchmark is cross-plane-proven (>= 2 agreeing planes).
  - `generate-benchmark-grid.mjs` renders `docs/benchmarks/benchmark-grid.md` and the
    pipeline keeps it current; `validateBenchmarkGrid` fails closed on a determinism
    violation, a forged agreement/verdict, or a tampered digest.
  - Live evidence: VI Analyzer (host + scratch VM) and Mass Compile of the icon-editor
    `resource/` source each agree on identity across their planes; Mass Compile is proven
    across the OS axis -- host + lba-golden (Linux) + win-VITLT-SERGIO (Windows LabVIEW 2026),
    3/3 agreeing on resultHash bf722123; the compile-time delta (39s / 24s / 211s) is the
    performance metric.
- Change Guidance: The grid assembler `experiments/benchmark-grid/benchmarkGrid.mjs` plus
  its self-test are gated by `cross-plane-benchmark-grid` in `verify-local-gates` and
  mapped in the RTM. `docs/benchmarks/benchmark-grid.md` is GENERATED -- never hand-edit;
  re-run `generate-benchmark-grid.mjs`. Authored under the singular-requirement directive
  (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0031]]
- **Tests:** [[T-050]]
- **RTM statement:** The system shall unify the golden-VM LabVIEW benchmarks into a cross-plane grid that records, per benchmark, the machine-independent identity on each plane and the performance metric, so a fail-closed gate proves identities agree across planes and no determinism violation is admitted.
- **Code references:**
  - [experiments/benchmark-grid/benchmarkGrid.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-grid/benchmarkGrid.mjs)
  - [experiments/benchmark-grid/generate-benchmark-grid.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-grid/generate-benchmark-grid.mjs)
  - [experiments/benchmark-grid/verify-benchmark-grid.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-grid/verify-benchmark-grid.selftest.mjs)
  - [experiments/benchmark-grid/fixtures/mass-compile-host.receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-grid/fixtures/mass-compile-host.receipt.json)
  - [experiments/benchmark-grid/fixtures/mass-compile-win.receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-grid/fixtures/mass-compile-win.receipt.json)
  - [[Benchmark-Grid]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0031]] cross-plane comparison generalized to a grid (roadmap Phase 4): benchmarkGrid.mjs assembles the committed per-benchmark cross-plane receipts into cross-plane-benchmark-grid@1, derives per-benchmark identity agreement + consensus, and renders docs/benchmarks/benchmark-grid.md; validateBenchmarkGrid fails closed on a determinism violation (planes disagreeing on identity), a forged agreement/verdict, or a tampered digest; PROVEN LIVE across the OS axis -- VI Analyzer (host + scratch VM) resultHash 0419a449 and Mass Compile icon-editor resource/ resultHash bf722123 agrees across host + lba-golden (Linux) + win-VITLT-SERGIO (Windows LabVIEW 2026), 3/3 planes, compile 39s/24s/211s; gate cross-plane-benchmark-grid (selftest 7/7).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
