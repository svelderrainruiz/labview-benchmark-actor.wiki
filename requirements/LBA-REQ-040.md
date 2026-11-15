# LBA-REQ-040: Distributed capacity-weighted parallel workload

## Governed requirement

- **Requirement:** The system shall distribute an independent-task workload across a budget-capped pool of ripgrep-only instances proportional to each instance's capacity, so a fail-closed gate proves the shards ran disjointly on distinct instances with every task passing.
- **Rationale:** The North Star is on-demand distributed benchmark runs across planes with no central aggregation (docs/roadmap.md); a capacity-weighted executor that dynamically discovers a budget-capped pool (host + codespaces + local VMs) and runs disjoint shards concurrently — every instance searching with ripgrep only — is the first distributed-execution primitive and spreads load off the host ([[ADR-0028]]).
- **Fit criterion:** `discoverPool` enumerates host + codespaces + running VMs up to a conservative budget (default host + 2 remote); `capacityWeightedPartition` splits proportional to static per-type weights; per-type SSH adapters run the shards concurrently; `validateReceipt` fails closed unless the split re-derives disjoint distinct-instance rg-only shards with every task passing.
- **Verification:** Run `node experiments/parallel/verify-parallel-workload.selftest.mjs` (4/4); gated by `distributed-parallel-workload` in `verify-local-gates`. Live: 42 self-tests split 25/9/8 across three instances.

## Specification

- Status: Proven
- Area: Deployment / distributed execution ([[ADR-0028]]; docs/roadmap.md North Star mesh)
- Statement: The system shall distribute an independent-task workload across a
  budget-capped pool of ripgrep-only instances proportional to each instance's
  capacity, so a fail-closed gate proves the shards ran disjointly on distinct
  instances with every task passing.
- Rationale: The North Star is on-demand distributed benchmark runs across planes
  with no central aggregation (docs/roadmap.md). A capacity-weighted executor that
  dynamically discovers a budget-capped pool (this host + codespaces + local VMs),
  splits the workload proportionally, and runs the shards concurrently — every
  instance searching with ripgrep only — is the first distributed-execution
  primitive and spreads load off the host, the only instance with LabVIEW
  ([[ADR-0028]]). Deliberately not two-instance-specific: N heterogeneous instances.
- Acceptance Criteria:
  - `discoverPool` enumerates the host (always) + labview-benchmark-actor
    codespaces + running VMs up to a conservative budget (default host + 2
    remote), concurrency = pool size; stopped instances may be resumed up to the
    cap.
  - `capacityWeightedPartition` splits the task list proportional to static
    per-type weights (host fastest); the split is deterministic given the weights.
  - Per-type SSH adapters (local / `gh codespace ssh` / `vagrant ssh`) run the
    shards concurrently; every instance attests ripgrep-only search.
  - `validateReceipt` fails closed unless the capacity split re-derived from the
    recorded weights reproduces the disjoint shards, the instances are distinct,
    all searched with ripgrep, and every task passed.
  - Live evidence: 42 self-tests split host 25 / codespace 9 / codespace 8 across
    three instances, all passed concurrently; the receipt replays offline in CI.
- Change Guidance: The executor `experiments/parallel/parallelWorkload.mjs` +
  `runParallel.mjs` and the self-test are gated by `distributed-parallel-workload`
  in `verify-local-gates` and mapped in the RTM. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0028]]
- **Tests:** [[T-040]]
- **RTM statement:** The system shall distribute an independent-task workload across a budget-capped pool of ripgrep-only instances proportional to each instance's capacity, so a fail-closed gate proves the shards ran disjointly on distinct instances with every task passing.
- **Code references:**
  - [experiments/parallel/parallelWorkload.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/parallelWorkload.mjs)
  - [experiments/parallel/runParallel.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/runParallel.mjs)
  - [experiments/parallel/verify-parallel-workload.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/verify-parallel-workload.selftest.mjs)
  - [experiments/parallel/fixtures/parallel-workload-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/fixtures/parallel-workload-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0028]] distributed execution: dynamic pool discovery (host + codespaces + VMs) budget-capped (default host + 2 remote), capacity-weighted split, per-type SSH adapters, ripgrep-only; proven LIVE across 3 instances (host + 2 codespaces, 42 self-tests split 25/9/8, all passed concurrently); gate distributed-parallel-workload (selftest 4/4: N-instance validate + fail-closed on overlap/shared-instance/non-rg/failure).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
