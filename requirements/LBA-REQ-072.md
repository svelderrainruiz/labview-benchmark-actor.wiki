# LBA-REQ-072: Cross-plane launch-benchmark parity (identity is the spec, not the series)

## Governed requirement

- **Requirement:** The system shall prove that a Linux and a Windows launch-to-ready benchmark receipt measure the SAME benchmark via a machine-independent launch identity (metric + workload + sample count) -- so their plane-specific timings are legitimately comparable -- and a fail-closed gate rejects an identity mismatch, a non-cross-plane pair, or a tampered receipt.
- **Rationale:** Cross-plane PARITY is governed for deterministic benchmarks whose value is plane-independent (mprr seriesHash [[LBA-REQ-014]]; VI Analyzer resultHash [[LBA-REQ-015]]/043), but the flagship exact-12-FPS launch-to-ready benchmark measures a plane-DEPENDENT quantity (~2604 ms Linux vs ~2410 ms Windows), so there is no identical series to anchor -- today's launch cross-plane receipts compare timing deltas as witnesses, proving nothing about whether the two planes ran the SAME benchmark.
- **Fit criterion:** `launchParity.mjs` anchors on the launch SPEC (`launchIdentity` = sha256 over metric + workload + n), records the plane-specific timing (mean/delta/faster-plane) as witnesses, and seals a committed `cross-plane-launch-parity-receipt@1` derived from the real committed launch trends; the gate re-derives it + checks it reflects the real trend means.
- **Verification:** `node experiments/launch-parity/launchParity.selftest.mjs` (7/7) + the committed receipt (identity + digest via the verifier main, grounded in the committed fixtures experiments/launch-parity/fixtures/{linux,win}-launch-trend.json); gated by `cross-plane-launch-parity`.

## Specification

- Status: Proven
- Area: Deployment / benchmark ([[ADR-0053]] -- cross-plane launch-benchmark parity, roadmap Phase 2/4)
- Statement: The system shall prove that a Linux and a Windows launch-to-ready benchmark receipt measure the SAME
  benchmark via a machine-independent launch identity (metric + workload + sample count) -- so their
  plane-specific timings are legitimately comparable -- and a fail-closed gate rejects an identity mismatch, a
  non-cross-plane pair, or a tampered receipt.
- Rationale: cross-plane PARITY is governed for benchmarks whose measured value is deterministic + plane-INDEPENDENT
  (the mprr ring-buffer `seriesHash`, [[LBA-REQ-014]]; the VI Analyzer `resultHash`, [[LBA-REQ-015]]/043). The flagship
  exact-12-FPS launch-to-ready benchmark (`workload-trend@1`, metric `launchMs`) measures a plane-DEPENDENT quantity
  (~2604 ms Linux vs ~2410 ms Windows), so there is no identical series/result to anchor -- and the existing launch
  cross-plane receipts compare timing/resource deltas as WITNESSES, proving nothing about whether the two planes ran
  the SAME benchmark (the precondition that makes their timings comparable).
- Acceptance Criteria:
  - `launchParity.mjs`'s `launchIdentity` = sha256 over `{ metric, workload, n }` (the benchmark spec),
    deliberately EXCLUDING the plane-dependent timing, the plane, and the hypervisor; two planes running the same
    launch benchmark share it.
  - A committed receipt (`experiments/launch-parity/cross-plane-launch-parity-receipt.json`, schema
    `cross-plane-launch-parity-receipt@1`) proves parity iff both receipts are valid `workload-trend@1`, they are
    cross-plane (one LINUX + one WIN), and their launch identities match; it records the plane means + the signed
    delta + the faster plane as performance WITNESSES. It fails closed on an identity mismatch, a non-cross-plane
    pair, an invalid trend, or a tampered digest (selftest 7/7).
  - The committed receipt is DERIVED FROM the committed launch-trend fixtures (`experiments/launch-parity/fixtures/{linux,win}-launch-trend.json`);
    the gate re-derives it and asserts the plane means equal the real trend means (non-fabricable).
- Change Guidance: the verifier + selftest + receipt live under `experiments/launch-parity/`
  (`launchParity.mjs` / `.selftest.mjs` / `cross-plane-launch-parity-receipt.json`); gate
  `cross-plane-launch-parity` in `verify-local-gates`. A new plane joins by emitting a `workload-trend@1` with the
  same `{ metric, workload, n }`. Complements (does not duplicate) the deterministic-series parity of
  [[LBA-REQ-014]]/015/043. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0053]]
- **Tests:** [[T-072]]
- **RTM statement:** The system shall prove that a Linux and a Windows launch-to-ready benchmark receipt measure the SAME benchmark via a machine-independent launch identity (metric + workload + sample count) -- so their plane-specific timings are legitimately comparable -- and a fail-closed gate rejects an identity mismatch, a non-cross-plane pair, or a tampered receipt.
- **Code references:**
  - [experiments/launch-parity/launchParity.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/launchParity.mjs)
  - [experiments/launch-parity/launchParity.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/launchParity.selftest.mjs)
  - [experiments/launch-parity/cross-plane-launch-parity-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/cross-plane-launch-parity-receipt.json)
  - [experiments/launch-parity/fixtures/linux-launch-trend.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/fixtures/linux-launch-trend.json)
  - [experiments/launch-parity/fixtures/win-launch-trend.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/launch-parity/fixtures/win-launch-trend.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0053]] cross-plane launch-benchmark parity: the flagship exact-12-FPS launch-to-ready benchmark measures a plane-DEPENDENT quantity (~2604 ms Linux vs ~2410 ms Windows), so its cross-plane identity is the benchmark SPEC not the series (unlike mprr seriesHash [[LBA-REQ-014]] / VI Analyzer resultHash [[LBA-REQ-015]]/043). launchParity.mjs launchIdentity = sha256 over {metric,workload,n}; parity proven iff both are valid workload-trend@1, cross-plane (one LINUX + one WIN), identities match; the plane means + signed delta + faster plane are performance witnesses, not identity. The committed cross-plane-launch-parity-receipt@1 is DERIVED FROM the committed launch-trend fixtures (experiments/launch-parity/fixtures/{linux,win}-launch-trend.json) -- LINUX 2604.2 ms vs WIN 2410.6 ms, WIN faster by 193.6 ms (-7.4%); the gate re-derives it + asserts it reflects the real trend means (non-fabricable). Fails closed on identity mismatch / non-cross-plane / invalid trend / tampered digest; selftest 7/7; gate cross-plane-launch-parity. Realizes the roadmap Phase 2/4 parity metric for the flagship benchmark.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
