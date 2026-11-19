# LBA-REQ-008: Standards-baseline stamp and move-readiness

## Status

Proposed

## Area

Configuration Management

## Statement

This specification package shall carry the `repo-standards-review`
release it was authored against, and shall be structured to **move** to the
`labview-benchmark-actor` repository without losing traceability.

## Rationale



## Acceptance Criteria

- The package overview and CM plan both name `repo-standards-review`
  **v0.12.0** (commit `49dfa312`).
- The `docs/` lane layout matches the standards runner's expected structure
  (requirements, architecture, testing, cm, information-for-users, plus the
  information-item map).
- Requirement IDs are stable across the move (no renumbering on relocation).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

If the baseline bumps, update the stamp in `README.md` and
`docs/cm/cm-plan.md` together and re-run the standards validation.

## TestID

[[T-008]]

## CodeRef

README.md; docs/cm/cm-plan.md; docs/requirements/srs.md; experiments/verify-local-gates.mjs; experiments/reqs-coverage/verify-reqs-coverage.mjs

## RTM Status

Proven
