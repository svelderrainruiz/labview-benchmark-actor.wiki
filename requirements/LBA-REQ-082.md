# LBA-REQ-082: The benchmark-suite parity observatory (one view over the parity families)

## Governed requirement

- **Requirement:** The system shall fold the benchmark suite's cross-plane parity receipts into one coverage matrix, so a fail-closed gate proves which benchmark families have proven cross-plane parity and records their LINUX-vs-WIN timing.
- **Rationale:** The suite has two parity families (launch [[LBA-REQ-072]] + VI Analyzer [[LBA-REQ-081]]), each a separate gate with its own schema, but no single view of which families are cross-plane parity-proven -- the roadmap Phase 2 capstone + Phase 4 (comparison at scale) bridge; the mesh observatory ([[LBA-REQ-075]]) is the pattern to mirror.
- **Fit criterion:** `suiteParityObservatory.mjs` folds the committed parity receipts into a `benchmark-suite-parity-observatory@1` coverage matrix (family + identity + parity flags + LINUX/WIN performance), re-derived byte-stably from the source receipts (currency); it EXTENDS with no new machinery as families land.
- **Verification:** `node experiments/benchmark-suite/suiteParityObservatory.selftest.mjs` (7/7) + the committed observatory (via the CLI) + the re-fold currency + the grounding; gated by `benchmark-suite-parity-observatory`.

## Specification

- Status: Proven
- Area: Deployment / benchmark suite ([[ADR-0063]] -- the benchmark-suite parity observatory, roadmap Phase 2 -> 4)
- Statement: The system shall fold the benchmark suite's cross-plane parity receipts into one coverage matrix, so a
  fail-closed gate proves which benchmark families have proven cross-plane parity and records their LINUX-vs-WIN
  timing.
- Rationale: the benchmark suite has two cross-plane parity families -- launch ([[LBA-REQ-072]]) and VI Analyzer
  ([[LBA-REQ-081]]) -- each a separate fail-closed gate over its own parity receipt with its own schema, but there is no
  single view answering which families are cross-plane parity-proven and what their Linux-vs-Windows timing is. The
  mesh already has its analogue (the mesh coverage observatory [[LBA-REQ-075]]); the benchmark suite needs the same
  folded, governed view -- the Phase 2 capstone + the Phase 4 (comparison at scale) bridge.
- Acceptance Criteria:
  - `suiteParityObservatory.mjs` `foldParity` normalizes each family's parity receipt (different schemas:
    `cross-plane-launch-parity-receipt@1`, `cross-plane-vi-analyzer-parity-receipt@1`) into a uniform coverage row:
    the family (from the schema), the benchmark spec, the identity (`launchIdentity` or `benchmarkIdentity`), the
    parity flags (`crossPlane`, `identityMatch`, and `resultHashMatch` where present), the `parityProven` verdict,
    and the LINUX-vs-WIN performance witness.
  - `buildObservatory` derives the coverage (family count, parity-proven count, family list) + `observatoryOk` iff
    every folded family is parity-proven; `validateObservatory` fails closed on a row claiming parity without
    cross-plane + identity match, a miscounted coverage statistic, a verdict that contradicts the rows, or a
    tampered digest.
  - The gate `benchmark-suite-parity-observatory` proves offline: the selftest (7/7); the committed observatory
    validates + the whole suite is parity-proven; it re-folds byte-stably from the committed launch + VI Analyzer
    parity receipts (currency); and each folded row is grounded in a real parity receipt identity.
- Change Guidance: the verifier + selftest + committed observatory live under `experiments/benchmark-suite/`
  (`suiteParityObservatory.mjs` / `.selftest.mjs` / `benchmark-suite-parity-observatory-receipt.json`), folded from
  the committed `experiments/launch-parity/` + `experiments/vi-analyzer/` parity receipts; gate
  `benchmark-suite-parity-observatory` in `verify-local-gates`. Folding a mass-compile / unit-test parity family
  extends the matrix with no new machinery. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0063]]
- **Tests:** [[T-082]]
- **RTM statement:** The system shall fold the benchmark suite's cross-plane parity receipts into one coverage matrix, so a fail-closed gate proves which benchmark families have proven cross-plane parity and records their LINUX-vs-WIN timing.
- **Code references:**
  - [experiments/benchmark-suite/suiteParityObservatory.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-suite/suiteParityObservatory.mjs)
  - [experiments/benchmark-suite/suiteParityObservatory.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-suite/suiteParityObservatory.selftest.mjs)
  - [experiments/benchmark-suite/benchmark-suite-parity-observatory-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/benchmark-suite/benchmark-suite-parity-observatory-receipt.json)
  - [experiments/launch-parity/cross-plane-launch-parity-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/cross-plane-launch-parity-receipt.json)
  - [experiments/vi-analyzer/cross-plane-vi-analyzer-parity-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vi-analyzer/cross-plane-vi-analyzer-parity-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0063]] the benchmark-suite parity observatory (roadmap Phase 2 -> 4): folds the suite's cross-plane parity receipts (launch [[LBA-REQ-072]] + VI Analyzer [[LBA-REQ-081]]) into a benchmark-suite-parity-observatory@1 coverage matrix -- which families have proven cross-plane parity + their LINUX-vs-WIN timing. suiteParityObservatory.mjs foldParity normalizes the two different-schema receipts into uniform rows (family from schema, identity, parity flags, performance); buildObservatory derives coverage + observatoryOk iff every family is parity-proven. Fails closed on parity-without-cross-plane-or-identity/miscounted-coverage/verdict-contradiction/tampered-digest (selftest 7/7). Committed observatory re-folds byte-stably from the committed parity receipts (currency) + is grounded in the real receipt identities. Mirrors the mesh coverage observatory ([[LBA-REQ-075]]). Gate benchmark-suite-parity-observatory. Extends with no new machinery as mass-compile/unit-test families land -- the Phase 2 capstone + Phase 4 bridge.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
