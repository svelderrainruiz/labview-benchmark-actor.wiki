# LBA-REQ-041: Capability-aware distributed task routing

## Governed requirement

- **Requirement:** The system shall route each distributed task only to an instance advertising the capability the task requires, so a fail-closed gate proves every task ran on a capability-matching instance.
- **Rationale:** The distributed executor ([[ADR-0028]]) is heterogeneous, but LabVIEW lives only on capable instances (the host and LabVIEW VMs) — a VI task sent to a node-only codespace would fail. Capability-aware routing sends each task only where it can run ([[ADR-0029]], operator directive).
- **Fit criterion:** `routeByCapability` groups tasks by required capability and capacity-weight-splits each group across only the advertising instances (throws if none can); host advertises `labview` iff LabVIEWCLI present, codespaces `node` only; `validateRouting` fails closed unless every task ran capability-matched, the re-route reproduces the shards, disjoint + covered + distinct + rg-only + all passed.
- **Verification:** Run `node experiments/parallel/verify-capability-routing.selftest.mjs` (5/5); gated by `capability-aware-routing` in `verify-local-gates`. Live: LabVIEW probe -> host, 43 node tasks across 3 instances.

## Specification

- Status: Proven
- Area: Deployment / distributed execution ([[ADR-0029]]; extends [[ADR-0028]])
- Statement: The system shall route each distributed task only to an instance
  advertising the capability the task requires, so a fail-closed gate proves every
  task ran on a capability-matching instance.
- Rationale: The distributed executor ([[ADR-0028]]) is heterogeneous, but LabVIEW
  lives only on capable instances (this host and, later, LabVIEW VMs) — a VI task
  sent to a node-only codespace would simply fail. Capability-aware routing sends
  each task only where it can run: LabVIEW work to LabVIEW-capable instances,
  non-LabVIEW parts to codespaces, so the fleet does real cross-plane work
  correctly ([[ADR-0029]], operator directive).
- Acceptance Criteria:
  - Instances advertise capabilities (host: `labview` iff LabVIEWCLI present +
    `node`; codespace: `node`); tasks declare required capabilities.
  - `routeByCapability` capacity-weight-splits each capability group across only
    the advertising instances, and throws if a required capability is
    unsatisfiable.
  - `validateRouting` fails closed unless every task ran on a capability-matching
    instance, the re-route from the recorded capabilities + weights reproduces the
    shards, they are disjoint + cover every task + distinct-instance + ripgrep-only
    + all passed.
  - Live evidence: a real `LabVIEWCLI RunVI` activation probe routed to the host
    while 43 node self-tests spread across the host + two codespaces, all passed;
    the receipt replays offline in CI.
- Change Guidance: The router `experiments/parallel/capabilityRouter.mjs` +
  `runCapabilityRouted.mjs` and the self-test are gated by `capability-aware-routing`
  in `verify-local-gates` and mapped in the RTM. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0029]]
- **Tests:** [[T-041]]
- **RTM statement:** The system shall route each distributed task only to an instance advertising the capability the task requires, so a fail-closed gate proves every task ran on a capability-matching instance.
- **Code references:**
  - [experiments/parallel/capabilityRouter.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/capabilityRouter.mjs)
  - [experiments/parallel/runCapabilityRouted.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/runCapabilityRouted.mjs)
  - [experiments/parallel/verify-capability-routing.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/verify-capability-routing.selftest.mjs)
  - [experiments/parallel/fixtures/capability-routed-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/parallel/fixtures/capability-routed-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0029]] extends [[ADR-0028]]: routeByCapability places each task only on an instance advertising its required capability (host labview+node, codespaces node), capacity-weighted within eligible, throws if unsatisfiable; proven LIVE -- real LabVIEWCLI RunVI activation probe routed to host + 43 node self-tests across host + 2 codespaces, all passed; gate capability-aware-routing (selftest 5/5: capability-correct + fail-closed on misroute/non-rg/failure).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
