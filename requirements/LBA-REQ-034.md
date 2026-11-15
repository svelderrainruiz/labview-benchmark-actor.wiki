# LBA-REQ-034: Governed 26514 information for users

## Governed requirement

- **Requirement:** The system shall keep the bounded ISO/IEC/IEEE 26514 information-for-users product set complete and command-covering, so a fail-closed gate blocks the build when a required user-information item is missing or a contributed command is undocumented.
- **Rationale:** The standards audit found user information was the repo's weakest, non-gated surface (a single user guide, no audience/task/navigation/reference), and non-gated conformance is where documentation drifts from the product; gating the bounded 26514 product set keeps user information current by construction ([[ADR-0024]]).
- **Fit criterion:** `verify-information-for-users.mjs` checks the 10 required items exist and are non-trivial, the command reference covers every `package.json` contributed command, the conformance boundary states a bounded product claim and disclaims full process conformance, and the navigation hub indexes the set; the self-test also proves an empty set fails closed.
- **Verification:** Run `node experiments/information-for-users/verify-information-for-users.selftest.mjs` (2/2); gated by `information-for-users-26514` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Documentation / information for users (ISO/IEC/IEEE 26514:2022)
- Statement: The system shall keep the bounded ISO/IEC/IEEE 26514
  information-for-users product set complete and command-covering, so a
  fail-closed gate blocks the build when a required user-information item is
  missing or a contributed command is undocumented.
- Rationale: A `repo-standards-review` audit scored the repo 25/25 on the scored
  lenses but found the substantive gaps live where conformance is not gated; the
  weakest surface was 26514 user information (a single user guide). Gating a
  bounded 26514 product set keeps user information from drifting from the product
  ([[ADR-0024]]).
- Acceptance Criteria:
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
- Change Guidance: The checker `experiments/information-for-users/verify-information-for-users.mjs`
  plus its self-test are gated by `information-for-users-26514` in
  `verify-local-gates` and mapped in the RTM; the set is registered in the 15289
  information item map. Authored under the singular-requirement directive (one
  `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0024]]
- **Tests:** [[T-034]]
- **RTM statement:** The system shall keep the bounded ISO/IEC/IEEE 26514 information-for-users product set complete and command-covering, so a fail-closed gate blocks the build when a required user-information item is missing or a contributed command is undocumented.
- **Code references:**
  - [experiments/information-for-users/verify-information-for-users.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/information-for-users/verify-information-for-users.mjs)
  - [experiments/information-for-users/verify-information-for-users.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/information-for-users/verify-information-for-users.selftest.mjs)
  - [[Navigation-And-Search]]
  - [[Getting-Started]]
  - [[Command-Reference]]
  - [[Glossary]]
  - [[FAQ]]
  - [[Audience-And-Task-Model]]
  - [[Delivery-Profile]]
  - [[Information-For-Users-Plan]]
  - [[Conformance-Boundary]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

ISO/IEC/IEEE 26514:2022 bounded information-for-users product set; gate information-for-users-26514 (selftest 2/2: committed conformant + fail-closed on an empty set); 10 items, 21/21 commands covered; [[ADR-0024]].

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
