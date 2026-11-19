# LBA-REQ-035: Generated test report and configuration status accounting

## Status

Proven

## Area

Assurance / configuration management (ISO/IEC/IEEE 29119-3 test report; ISO 10007 / ISO/IEC/IEEE 12207 status accounting)

## Statement

The system shall generate the test report and configuration
status-accounting record from the verification apparatus, so a fail-closed gate
blocks the build when the committed record drifts from the gates, correspondence
rules, requirements, and decisions it accounts for.

## Rationale

The repo kept a test *plan* (design) but no executed test *report*
(ISO/IEC/IEEE 29119-3) and no *configuration status accounting* record (ISO
10007); a deeper clause-level standards audit found the executed outcomes and
the controlled configuration state were never recorded as governed information
items. A single hand-written report would drift; generating it from the very
apparatus CI enforces keeps the outcomes current by construction ([[ADR-0025]]).

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The generator `experiments/reqs-coverage/generate-test-report.mjs`
plus its self-test are gated by `test-report-current` in `verify-local-gates`
and mapped in the RTM; the report is registered in the 15289 information item
map. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-035]]

## CodeRef

experiments/reqs-coverage/generate-test-report.mjs; experiments/reqs-coverage/generate-test-report.selftest.mjs; docs/testing/test-report.md; experiments/verify-local-gates.mjs

## RTM Status

Proven
