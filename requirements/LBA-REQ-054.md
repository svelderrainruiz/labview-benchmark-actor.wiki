# LBA-REQ-054: Benchmark Observatory (suite-wide coverage + determinism map)

## Governed requirement

- **Requirement:** The system shall assemble every committed benchmark receipt into a benchmark-type x plane coverage matrix (the Benchmark Observatory), so a fail-closed gate proves the suite-wide determinism ledger and coverage are correctly derived.
- **Rationale:** As the suite grows along its axes (benchmark type x plane x OS x hardware), one governed artifact must map what has been measured where, whether it reproduces, and what to measure next -- above the per-benchmark grid.
- **Fit criterion:** `benchmarkObservatory.mjs` folds the VI Analyzer + Mass Compile + PPL build + LUnit test receipts into a coverage matrix + determinism ledger + frontier; `validateObservatory` fails closed on a determinism violation, a matrix that contradicts the receipts, a forged verdict, or a tampered digest; the generated `docs/benchmarks/benchmark-observatory.md` is drift-gated.
- **Verification:** Run `node experiments/benchmark-observatory/verify-benchmark-observatory.selftest.mjs` (8/8); gated by `benchmark-observatory`. Derived: 4 benchmark types x 5 planes, 2 cross-plane-proven, 0 violations, 13-cell frontier.

## Specification

- Status: Proven
- Area: Deployment / benchmark ([[ADR-0034]] -- the observatory above the cross-plane grid)
- Statement: The system shall assemble every committed benchmark receipt into a
  benchmark-type x plane coverage matrix (the Benchmark Observatory), so a fail-closed gate
  proves the suite-wide determinism ledger and coverage are correctly derived.
- Rationale: The suite now spans several benchmark types (VI Analyzer, Mass Compile, the
  icon-editor PPL build + LUnit test) across several planes (bare-metal host, golden VM, NI
  container, Windows). The per-benchmark grid ([[ADR-0031]]) proves determinism but offers no
  suite-wide view. One governed artifact must map what has been measured where, whether it
  reproduces, and what to measure next.
- Acceptance Criteria:
  - `benchmarkObservatory.mjs` folds every committed benchmark receipt into a benchmark-type
    x plane coverage matrix, a determinism ledger (identity must agree across a benchmark's
    planes), and a data-driven frontier (the empty cells).
  - The observatory is derived from committed receipts (pure + offline) and the generated
    `docs/benchmarks/benchmark-observatory.md` is regenerated in the `lba verify` pipeline.
  - `validateObservatory` fails closed on a determinism violation, a coverage matrix that
    contradicts the receipts, a stale surface, a forged verdict, or a tampered digest.
  - Derived evidence: 4 benchmark types x 5 planes, 2 cross-plane-proven (Mass Compile 3
    planes, VI Analyzer 2 planes), 2 pending, 0 violations, ~35% cell coverage, 13-cell
    frontier.
- Change Guidance: The `experiments/benchmark-observatory/` model + generator + self-test are
  gated by `benchmark-observatory` in `verify-local-gates` and mapped in the RTM. The
  observatory composes with -- does not replace -- the grid ([[ADR-0031]]) + the 2-actor
  icon-editor grid ([[ADR-0033]]); new benchmark types / planes / projects slot in as receipts.
  Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0034]]
- **Tests:** [[T-054]]
- **RTM statement:** The system shall assemble every committed benchmark receipt into a benchmark-type x plane coverage matrix (the Benchmark Observatory), so a fail-closed gate proves the suite-wide determinism ledger and coverage are correctly derived.
- **Code references:**
  - [experiments/benchmark-observatory/benchmarkObservatory.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-observatory/benchmarkObservatory.mjs)
  - [experiments/benchmark-observatory/generate-benchmark-observatory.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-observatory/generate-benchmark-observatory.mjs)
  - [experiments/benchmark-observatory/verify-benchmark-observatory.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-observatory/verify-benchmark-observatory.selftest.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0034]] benchmark observatory (roadmap Phase 2): benchmarkObservatory.mjs folds every committed benchmark receipt (VI Analyzer + Mass Compile host/golden/win + icon-editor PPL build + LUnit test) into a benchmark-type x plane coverage matrix + determinism ledger + data-driven frontier; derived from committed receipts (pure/offline), the generated docs/benchmarks/benchmark-observatory.md is regenerated in lba verify + drift-gated; validateObservatory fails closed on a determinism violation, a coverage matrix that contradicts the receipts, a stale surface, a forged verdict, or a tampered digest; DERIVED -- 4 benchmark types x 5 planes, 2 cross-plane-proven, 0 violations, 35% cells, 13-cell frontier; gate benchmark-observatory (selftest 8/8).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
