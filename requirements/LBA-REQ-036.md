# LBA-REQ-036: Resolvable, invariant-complete release procedure

## Governed requirement

- **Requirement:** The system shall keep the ISO/IEC/IEEE 15289 release procedure resolvable and invariant-complete, so a fail-closed gate blocks the build when the procedure cites a workflow or script that does not resolve or omits a required release invariant.
- **Rationale:** A deeper clause-level audit found the repo had a 12207 move/transition procedure but no *release* procedure information item; the signed, corroborated release flow was scattered across the CM plan's branch governance and the corroboration-grid requirements. A procedure that could silently cite a renamed workflow would mislead a releaser, so it is gated to stay resolvable by construction ([[ADR-0026]]).
- **Fit criterion:** `docs/release/release-procedure.md` gives the step-by-step signed, corroborated release; `verify-release-procedure.mjs` asserts every cited workflow/script/action path resolves and every required release invariant is named, failing closed otherwise.
- **Verification:** Run `node experiments/release/verify-release-procedure.selftest.mjs` (3/3); gated by `release-procedure-references-resolve` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Configuration management / release process (ISO/IEC/IEEE 15289 procedure; ISO/IEC/IEEE 12207 / ISO 10007 release process)
- Statement: The system shall keep the ISO/IEC/IEEE 15289 release procedure
  resolvable and invariant-complete, so a fail-closed gate blocks the build when
  the procedure cites a workflow or script that does not resolve or omits a
  required release invariant.
- Rationale: A deeper clause-level standards audit found the repo carried a 12207
  move/transition procedure but no *release* procedure information item — the
  signed, corroborated release flow was scattered across the CM plan's branch
  governance and the corroboration-grid requirements. A procedure that could
  silently cite a renamed workflow would mislead a releaser; gating it keeps the
  procedure resolvable by construction ([[ADR-0026]]).
- Acceptance Criteria:
  - `docs/release/release-procedure.md` exists and gives the step-by-step signed,
    corroborated release: release branch → version bump → `--no-ff` merge to
    `main` → corroboration quorum → bidirectional agreement → keyless signing
    (Fulcio + rekor) → transparency-log inclusion → immutable GitHub Release →
    verify-before-install → merge back.
  - Every workflow / script / action path the procedure cites resolves on disk.
  - The procedure names every required release invariant (SemVer tag on `main`,
    bidirectional agreement, keyless signing, transparency-log inclusion,
    verify-before-install).
  - The checker fails closed when a cited path is missing or a required invariant
    is dropped (proven by the self-test).
- Change Guidance: The checker `experiments/release/verify-release-procedure.mjs`
  plus its self-test are gated by `release-procedure-references-resolve` in
  `verify-local-gates` and mapped in the RTM; the procedure is registered in the
  15289 information item map. Authored under the singular-requirement directive
  (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0026]]
- **Tests:** [[T-036]]
- **RTM statement:** The system shall keep the ISO/IEC/IEEE 15289 release procedure resolvable and invariant-complete, so a fail-closed gate blocks the build when the procedure cites a workflow or script that does not resolve or omits a required release invariant.
- **Code references:**
  - [experiments/release/verify-release-procedure.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/release/verify-release-procedure.mjs)
  - [experiments/release/verify-release-procedure.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/release/verify-release-procedure.selftest.mjs)
  - [[Release-Procedure]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

ISO/IEC/IEEE 15289 release procedure + 12207/ISO 10007 release process; verify-release-procedure resolves all 10 cited enforcement paths and names 10/10 release invariants; gate release-procedure-references-resolve (selftest 3/3: conformant + fail-closed on a missing cited file or a dropped invariant); [[ADR-0026]].

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
