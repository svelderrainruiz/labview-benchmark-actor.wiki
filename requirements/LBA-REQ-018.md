# LBA-REQ-018: Provider-delegated cleanroom AI uplift

## Governed requirement

- **Requirement:** The system shall delegate a validated uplift task to a capability-matched cleanroom AI provider over the coordination bus.
- **Rationale:** Uplift and documentation-drafting work runs where the licensed tooling and capability differentiation live (cleanroom actors running Ollama / Copilot CLI / Codex), so the host observes each cleanroom's gated outcome over the existing `lbabus` transport rather than hosting providers centrally.
- **Fit criterion:** `delegateUplift` validates an `lba-uplift-task@v1` spec, drives the provider through a provider-agnostic adapter seam, applies a deterministic acceptance gate (pass and fail), and writes an `lba-uplift-delegation-receipt@v1` announced as an [[ADR-0003]] `DONE` frame; the registry routes a `CLAIM` only to a live capability-matched worker; the worker pool bounds concurrency; each uplift domain (coverage-lift, evidence, risky-test, VIPM credential + routing) gates fail-closed — all proven offline via the mock adapter.
- **Verification:** Run the provider-delegation verify suite (`verify-provider-delegation`, `verify-registry`, `verify-claim-tasking`, `verify-worker-pool`, `verify-quality-gate`, `verify-vipm-routing`, `verify-vipm-gate`, `verify-coverage-lift`, `verify-evidence`, `verify-risky-test`); gated in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Distributed CI (AI-provider uplift over the coordination bus; [[ADR-0011]])
- Statement: The system shall delegate a validated uplift task to a
  capability-matched cleanroom AI provider over the coordination bus.
- Rationale: Uplift and documentation-drafting work runs where the licensed
  tooling and capability differentiation live (cleanroom actors running Ollama /
  Copilot CLI / Codex), so the host observes each cleanroom's gated outcome over
  the existing `lbabus` transport rather than hosting providers centrally.
- Acceptance Criteria:
  - `delegateUplift.mjs` validates an `lba-uplift-task@v1` spec, drives a provider
    through the provider-agnostic adapter seam (`providerAdapters.mjs`), applies a
    deterministic acceptance gate (pass and fail), and writes an
    `lba-uplift-delegation-receipt@v1` announced as an [[ADR-0003]] `DONE` frame.
  - The registry/router (`registry.mjs`) dispatches a `CLAIM` only to a live,
    capability-matched worker; the persistent worker pool bounds concurrency; the
    quality pre-gate short-circuits a weak / off-topic / refusal draft.
  - Each uplift domain gates fail-closed: coverage-lift (a proposed test gated on
    the measured line coverage of a target module), evidence (receipt gathering +
    summary accuracy), risky-test (external-tool gate), and VIPM credential +
    capability routing.
  - Gated: the ten `provider-delegation/verify-*.mjs` self-tests run in
    `verify-local-gates`, all deterministic and offline (mock adapter, no GPU /
    no network).
- Change Guidance: Keep the harness provider-agnostic (the adapter seam) and
  composed of existing infra ([[ADR-0003]] bus + `ollama-drive` + `ollama-comparison`);
  do not introduce a new transport. Decision recorded in [[ADR-0011]]. Authored under
  the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.7 Agentic-infrastructure in [[Architecture-Packet]]
- **Decisions:** [[ADR-0011]]
- **Tests:** [[T-018]]
- **RTM statement:** The system shall delegate a validated uplift task to a capability-matched cleanroom AI provider over the coordination bus.
- **Code references:**
  - [experiments/provider-delegation/delegateUplift.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/delegateUplift.mjs)
  - [experiments/provider-delegation/providerAdapters.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/providerAdapters.mjs)
  - [experiments/provider-delegation/registry.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/registry.mjs)
  - [experiments/provider-delegation/coordinator.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/coordinator.mjs)
  - [experiments/provider-delegation/worker.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/worker.mjs)
  - [experiments/provider-delegation/qualityGate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/qualityGate.mjs)
  - [experiments/provider-delegation/verify-provider-delegation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-provider-delegation.mjs)
  - [experiments/provider-delegation/verify-registry.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-registry.mjs)
  - [experiments/provider-delegation/verify-claim-tasking.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-claim-tasking.mjs)
  - [experiments/provider-delegation/verify-worker-pool.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-worker-pool.mjs)
  - [experiments/provider-delegation/verify-quality-gate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-quality-gate.mjs)
  - [experiments/provider-delegation/verify-vipm-routing.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-vipm-routing.mjs)
  - [experiments/provider-delegation/verify-vipm-gate.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-vipm-gate.mjs)
  - [experiments/provider-delegation/verify-coverage-lift.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-coverage-lift.mjs)
  - [experiments/provider-delegation/verify-evidence.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-evidence.mjs)
  - [experiments/provider-delegation/verify-risky-test.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/provider-delegation/verify-risky-test.mjs)
  - [[ADR-0011]]

### RTM notes

Provider-delegation harness (LINUX slice, #221): cleanroom actors run a local AI provider (ollama/copilot-cli/codex/mock) against a delegated uplift/doc task, gate deterministically, announce an lba-uplift-delegation-receipt@v1 over lbabus ([[ADR-0003]]). Ten deterministic offline self-tests (mock adapter, no GPU/network) cover task-spec validation, the provider seam, the accept gate (pass+fail), registry capability-routing, worker-pool concurrency bounding, the quality pre-gate, and the coverage-lift/evidence/risky-test/vipm-gate/vipm-routing domains. Composes existing infra, no new transport; [[ADR-0011]]. Authored 2026-08-01 (test->requirement mapping directive).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
