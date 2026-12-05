# LBA-REQ-034: Governed 26514 information for users

## Status

Proven

## Area

Documentation / information for users (ISO/IEC/IEEE 26514:2022)

## Statement

The system shall keep the bounded ISO/IEC/IEEE 26514
information-for-users product set complete and command-covering, so a
fail-closed gate blocks the build when a required user-information item is
missing or a contributed command is undocumented.

## Rationale

A `repo-standards-review` audit scored the repo 25/25 on the scored
lenses but found the substantive gaps live where conformance is not gated; the
weakest surface was 26514 user information (a single user guide). Gating a
bounded 26514 product set keeps user information from drifting from the product
([[ADR-0024]]).

## Acceptance Criteria

- The bounded product set exists under `docs/information-for-users/`: a
  navigation hub, getting started, user guide, command reference, glossary,
  FAQ, audience-and-task model, delivery profile, information plan, and a
  conformance boundary; each is non-trivial.
- The command reference covers every VS Code command the extension contributes
  (cross-checked against `package.json`).
- The conformance boundary states a bounded product claim and explicitly
  disclaims full process conformance to 26514 Clauses 5-6 (`26514 §4`).
- The navigation hub indexes every item; a self-test proves the checker fails
  closed on an empty or incomplete set.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The checker `experiments/information-for-users/verify-information-for-users.mjs`
plus its self-test are gated by `information-for-users-26514` in
`verify-local-gates` and mapped in the RTM; the set is registered in the 15289
information item map. Authored under the singular-requirement directive (one
`shall`).

## TestID

[[T-034]]

## CodeRef

experiments/information-for-users/verify-information-for-users.mjs; experiments/information-for-users/verify-information-for-users.selftest.mjs; test/approvals.mjs; test/approvals-helper.mjs; test/helpers/approvals.mjs; docs/testing/approval-checks.md; docs/information-for-users/navigation-and-search.md; docs/information-for-users/getting-started.md; docs/information-for-users/command-reference.md; docs/information-for-users/glossary.md; docs/information-for-users/faq.md; docs/information-for-users/audience-and-task-model.md; docs/information-for-users/delivery-profile.md; docs/information-for-users/plan.md; docs/information-for-users/conformance-boundary.md; experiments/verify-local-gates.mjs

## RTM Status

Proven
