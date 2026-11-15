# LBA-REQ-035: Generated test report and configuration status accounting

## Governed requirement

- **Requirement:** The system shall generate the test report and configuration status-accounting record from the verification apparatus, so a fail-closed gate blocks the build when the committed record drifts from the gates, correspondence rules, requirements, and decisions it accounts for.
- **Rationale:** A deeper clause-level standards audit found the repo kept a test *plan* but no executed test *report* (ISO/IEC/IEEE 29119-3) and no *configuration status-accounting* record (ISO 10007); outcomes and controlled state were never governed information items. Generating them from the very apparatus CI enforces keeps them current by construction ([[ADR-0025]]).
- **Fit criterion:** `generate-test-report.mjs` derives the 29119-2 completion criteria, the fail-closed gate inventory, the correspondence rules, the coverage floors, and the requirement / ADR / test-item status accounting into `docs/testing/test-report.md`; `--check` fails closed on drift.
- **Verification:** Run `node experiments/reqs-coverage/generate-test-report.selftest.mjs` (4/4); gated by `test-report-current` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Assurance / configuration management (ISO/IEC/IEEE 29119-3 test report; ISO 10007 / ISO/IEC/IEEE 12207 status accounting)
- Statement: The system shall generate the test report and configuration
  status-accounting record from the verification apparatus, so a fail-closed gate
  blocks the build when the committed record drifts from the gates, correspondence
  rules, requirements, and decisions it accounts for.
- Rationale: The repo kept a test *plan* (design) but no executed test *report*
  (ISO/IEC/IEEE 29119-3) and no *configuration status accounting* record (ISO
  10007); a deeper clause-level standards audit found the executed outcomes and
  the controlled configuration state were never recorded as governed information
  items. A single hand-written report would drift; generating it from the very
  apparatus CI enforces keeps the outcomes current by construction ([[ADR-0025]]).
- Acceptance Criteria:
  - `docs/testing/test-report.md` exists and is GENERATED (never hand-edited): it
    states the 29119-2 completion criteria, enumerates the fail-closed gate
    inventory and the correspondence rules (29119-3 executed evidence), records
    the coverage floors, and accounts the requirement / ADR / gate / test-item
    configuration state (ISO 10007 status accounting).
  - The generator is deterministic (no timestamps / HEAD): two renders are
    byte-identical, so `--check` is a reliable drift gate.
  - The `test-report-current` gate fails closed when the committed report drifts
    from the sources; the self-test also proves fail-closed detection on any
    mutation.
- Change Guidance: The generator `experiments/reqs-coverage/generate-test-report.mjs`
  plus its self-test are gated by `test-report-current` in `verify-local-gates`
  and mapped in the RTM; the report is registered in the 15289 information item
  map. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0025]]
- **Tests:** [[T-035]]
- **RTM statement:** The system shall generate the test report and configuration status-accounting record from the verification apparatus, so a fail-closed gate blocks the build when the committed record drifts from the gates, correspondence rules, requirements, and decisions it accounts for.
- **Code references:**
  - [experiments/reqs-coverage/generate-test-report.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/reqs-coverage/generate-test-report.mjs)
  - [experiments/reqs-coverage/generate-test-report.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/reqs-coverage/generate-test-report.selftest.mjs)
  - [[Test-Report]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

ISO/IEC/IEEE 29119-3 test report + ISO 10007 / ISO/IEC/IEEE 12207 configuration status accounting, generated from the apparatus (gate inventory + 7 correspondence rules + coverage floors + RTM + ADRs) into docs/testing/test-report.md; gate test-report-current (selftest 4/4: current + deterministic + fail-closed on any mutation); [[ADR-0025]].

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
