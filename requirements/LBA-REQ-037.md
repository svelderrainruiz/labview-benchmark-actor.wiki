# LBA-REQ-037: Continuous five-lens compliance self-audit

## Governed requirement

- **Requirement:** The system shall self-audit its five-lens standards posture at clause-evidence granularity, so a fail-closed gate blocks the build when any lens drops below its target score or a required information item, wired gate, or clause anchor is missing.
- **Rationale:** The standards audit's meta-finding (F4) was that non-gated conformance is where standards drift silently, and the coarse 25/25 was a point-in-time score rather than a continuously-verified guarantee. A generated, fail-closed self-audit that re-scores the repo against the repo-standards-review five-lens rubric on every change makes full compliance corroborated by construction ([[ADR-0027]]).
- **Fit criterion:** `verify-compliance-posture.mjs` encodes each lens's level-5 clause-evidence (real information items + wired gates + clause anchors) and scores REQ/ARCH/TEST/CM/DOC into `docs/compliance/compliance-posture.md`; `--check` fails closed below 25/25 or on scorecard drift.
- **Verification:** Run `node experiments/compliance/verify-compliance-posture.selftest.mjs` (4/4); gated by `continuous-compliance-self-audit` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Assurance / configuration management (repo-standards-review five-lens rubric over 29148/42010/29119/10007/15289/26514)
- Statement: The system shall self-audit its five-lens standards posture at
  clause-evidence granularity, so a fail-closed gate blocks the build when any
  lens drops below its target score or a required information item, wired gate, or
  clause anchor is missing.
- Rationale: The standards audit's meta-finding (F4) was that non-gated
  conformance is where standards drift silently, and the coarse 25/25 was a
  point-in-time score rather than a continuously-verified guarantee. A generated,
  fail-closed self-audit that re-scores the repo against the repo-standards-review
  five-lens rubric on every change makes full compliance corroborated by
  construction rather than asserted ([[ADR-0027]]).
- Acceptance Criteria:
  - `experiments/compliance/verify-compliance-posture.mjs` encodes each lens's
    level-5 clause-evidence — real information items, wired fail-closed gates, and
    standard clause anchors — and scores REQ/ARCH/TEST/CM/DOC.
  - `docs/compliance/compliance-posture.md` is generated and reports 25/25 with a
    per-lens evidence checklist; `--check` fails closed if the posture is below
    target or the scorecard drifts.
  - The scoring fails closed on any single missing clause-evidence item (proven by
    the self-test), and the deep-compliance artifacts (test report, release
    procedure) are load-bearing across lenses.
- Change Guidance: The checker `experiments/compliance/verify-compliance-posture.mjs`
  plus its self-test are gated by `continuous-compliance-self-audit` in
  `verify-local-gates` and mapped in the RTM; the scorecard is registered in the
  15289 information item map. Authored under the singular-requirement directive
  (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0027]]
- **Tests:** [[T-037]]
- **RTM statement:** The system shall self-audit its five-lens standards posture at clause-evidence granularity, so a fail-closed gate blocks the build when any lens drops below its target score or a required information item, wired gate, or clause anchor is missing.
- **Code references:**
  - [experiments/compliance/verify-compliance-posture.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/compliance/verify-compliance-posture.mjs)
  - [experiments/compliance/verify-compliance-posture.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/compliance/verify-compliance-posture.selftest.mjs)
  - [[Compliance-Posture]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

repo-standards-review five-lens rubric (REQ/ARCH/TEST/CM/DOC) self-audited at clause-evidence granularity over 41 checks; posture 25/25 CONFORMANT; gate continuous-compliance-self-audit (selftest 4/4: conformant + fail-closed on any single missing item); closes audit finding F4 for all standards; [[ADR-0027]].

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
