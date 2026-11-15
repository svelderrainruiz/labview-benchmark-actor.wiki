# LBA-REQ-038: LabVIEW activation confirmation via a headless known-answer probe

## Governed requirement

- **Requirement:** The system shall confirm LabVIEW activation with a headless known-answer probe VI, so a fail-closed gate refuses an install whose activation receipt does not show the probe executed and returned the known answer.
- **Rationale:** [[ADR-0023]]'s onboarding hinges on confirming activation before minting a personal golden VM, and license-file parsing is brittle for Community Edition; a functional probe (`LabVIEWCLI RunVI` on the shipped `AddTwoNumbers.vi`) that must return the known answer is the robust signal and doubles as the benchmark-execution path. First delivered slice of the Planned [[LBA-REQ-033]] umbrella, proven live on the reference host's activated LabVIEW 2026.
- **Fit criterion:** `probe-activation.sh` runs `LabVIEWCLI RunVI` headless (Xvfb) on the known-answer probe; `buildActivationReceipt.mjs` builds a deterministic `activation-receipt@1` (digest over verdict-bearing fields), and validation denies activation on a non-zero exit, wrong value, missing success line, or tampered receipt. The committed REAL capture replays offline in CI.
- **Verification:** Run `node experiments/activation/buildActivationReceipt.selftest.mjs` (5/5); gated by `activation-receipt-confirms-activation` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0023]] Phase 1 — personal golden-VM activation confirmation)
- Statement: The system shall confirm LabVIEW activation with a headless
  known-answer probe VI, so a fail-closed gate refuses an install whose activation
  receipt does not show the probe executed and returned the known answer.
- Rationale: [[ADR-0023]]'s onboarding hinges on confirming activation before minting
  a personal golden VM, and license-file parsing is brittle for Community Edition.
  A functional probe — `LabVIEWCLI RunVI` on the shipped, canonical
  `AddTwoNumbers.vi` — that must return the known answer is the robust signal and
  doubles as the benchmark-execution path. This is the first delivered slice of
  the Planned [[LBA-REQ-033]] umbrella, proven live on the reference host's activated
  LabVIEW 2026.
- Acceptance Criteria:
  - `experiments/activation/probe-activation.sh` runs `LabVIEWCLI -OperationName
    RunVI` headless (Xvfb) on the known-answer probe VI and captures a raw result.
  - `buildActivationReceipt.mjs` produces a deterministic `activation-receipt@1`
    whose digest covers only the verdict-bearing fields (inputs, expected + parsed
    output, exit code, success, VI name, LabVIEW version), so a committed real
    capture replays offline byte-stably.
  - Activation is confirmed only when the probe exits cleanly, reports success,
    and returns the expected sum; the checker FAILS CLOSED on a non-zero exit, a
    wrong value, a missing success line, a tampered digest, or a contradicted
    verdict.
  - A committed REAL capture + receipt (LabVIEW 2026, 20 + 22 = 42) is the live
    evidence; CI replays it deterministically without LabVIEW.
- Change Guidance: The builder/validator `experiments/activation/buildActivationReceipt.mjs`
  plus its self-test are gated by `activation-receipt-confirms-activation` in
  `verify-local-gates` and mapped in the RTM. Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0023]]
- **Tests:** [[T-038]]
- **RTM statement:** The system shall confirm LabVIEW activation with a headless known-answer probe VI, so a fail-closed gate refuses an install whose activation receipt does not show the probe executed and returned the known answer.
- **Code references:**
  - [experiments/activation/buildActivationReceipt.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/buildActivationReceipt.mjs)
  - [experiments/activation/buildActivationReceipt.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/buildActivationReceipt.selftest.mjs)
  - [experiments/activation/probe-activation.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/probe-activation.sh)
  - [experiments/activation/fixtures/activation-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/fixtures/activation-receipt.json)
  - [experiments/activation/fixtures/activation-capture.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/activation/fixtures/activation-capture.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [experiments/windows-docker-container/vm-lifecycle-core.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/vm-lifecycle-core.selftest.mjs)
  - [experiments/windows-docker-container/vm-lifecycle.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/vm-lifecycle.selftest.mjs)
  - [experiments/windows-docker-container/verify-vm-lifecycle-cache.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/windows-docker-container/verify-vm-lifecycle-cache.mjs)

### RTM notes

[[ADR-0023]] Phase 1 first slice: headless LabVIEWCLI RunVI known-answer probe (shipped AddTwoNumbers.vi) confirms activation; activation-receipt@1 deterministic (digest over verdict-bearing fields); proven LIVE on the reference host (LabVIEW 2026, 20+22=42, exit 0); gate activation-receipt-confirms-activation (selftest 5/5: offline replay + fail-closed on bad exit/value/success/digest/verdict).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
