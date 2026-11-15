# LBA-REQ-043: Cross-plane VI Analyzer determinism

## Governed requirement

- **Requirement:** The system shall verify cross-plane benchmark determinism by comparing the same VI Analyzer config's deterministic resultHash across every LabVIEW plane, so a fail-closed gate proves the planes agree.
- **Rationale:** Cross-plane liveness ([[ADR-0030]]) proved >= 2 activated planes; the North Star is objective, reproducible cross-plane COMPARISON. [[LBA-REQ-015]]'s resultHash is machine-independent, so running the same config on each plane and matching the hashes proves benchmark equivalence, not a subjective claim ([[ADR-0031]]).
- **Fit criterion:** `runCrossPlaneViAnalyzer.mjs` runs the shipped LabVIEWCLIExampleProject on each LabVIEW plane concurrently, computes each resultHash via `summarizeViAnalyzerReport` ([[LBA-REQ-015]]); `validateComparison` fails closed unless >= 2 distinct planes carry an identical resultHash.
- **Verification:** Run `node experiments/vi-analyzer/verify-cross-plane-comparison.selftest.mjs` (4/4); gated by `cross-plane-vi-analyzer-determinism`. Live: host + Ubuntu golden VM, 69 tests, byte-identical resultHash.

## Specification

- Status: Proven
- Area: Deployment / cross-plane comparison ([[ADR-0031]]; extends [[ADR-0030]]; builds on [[LBA-REQ-015]])
- Statement: The system shall verify cross-plane benchmark determinism by comparing
  the same VI Analyzer config's deterministic resultHash across every LabVIEW plane,
  so a fail-closed gate proves the planes agree.
- Rationale: Cross-plane liveness ([[ADR-0030]]) proved the fleet has >= 2 activated
  LabVIEW planes; the North Star is objective, reproducible cross-plane
  *comparison*. [[LBA-REQ-015]]'s resultHash canonicalizes a VI Analyzer run so it is
  machine-independent, so running the same config on each plane and asserting the
  hashes match proves benchmark equivalence rather than a subjective claim
  ([[ADR-0031]]).
- Acceptance Criteria:
  - `runCrossPlaneViAnalyzer.mjs` runs the shipped `LabVIEWCLIExampleProject` on
    every LabVIEW plane concurrently and computes each plane's resultHash via the
    established `summarizeViAnalyzerReport` ([[LBA-REQ-015]]).
  - `validateComparison` fails closed unless >= 2 distinct planes each carry a
    resultHash and ALL resultHashes are identical (the consensus).
  - Live evidence: this host + the Ubuntu golden VM, both LabVIEW 2026, 69 tests,
    a byte-identical resultHash; the receipt replays offline in CI.
- Change Guidance: The core `experiments/vi-analyzer/crossPlaneComparison.mjs` +
  `runCrossPlaneViAnalyzer.mjs` and the self-test are gated by
  `cross-plane-vi-analyzer-determinism` in `verify-local-gates` and mapped in the
  RTM. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0031]]
- **Tests:** [[T-043]]
- **RTM statement:** The system shall verify cross-plane benchmark determinism by comparing the same VI Analyzer config's deterministic resultHash across every LabVIEW plane, so a fail-closed gate proves the planes agree.
- **Code references:**
  - [experiments/vi-analyzer/crossPlaneComparison.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/crossPlaneComparison.mjs)
  - [experiments/vi-analyzer/runCrossPlaneViAnalyzer.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/runCrossPlaneViAnalyzer.mjs)
  - [experiments/vi-analyzer/verify-cross-plane-comparison.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/verify-cross-plane-comparison.selftest.mjs)
  - [experiments/vi-analyzer/fixtures/cross-plane-comparison-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/fixtures/cross-plane-comparison-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0031]] (North Star): same VI Analyzer config (LabVIEWCLIExampleProject, 69 tests) run on each LabVIEW plane, resultHash via summarizeViAnalyzerReport ([[LBA-REQ-015]]); PROVEN LIVE across 2 planes (host + Ubuntu golden VM) BYTE-IDENTICAL resultHash 0419a449...; gate cross-plane-vi-analyzer-determinism (selftest 4/4: matching hashes + fail-closed on divergence).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
