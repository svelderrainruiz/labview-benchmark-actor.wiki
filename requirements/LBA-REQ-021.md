# LBA-REQ-021: Test-to-requirement correspondence gate

## Governed requirement

- **Requirement:** The system shall reject any governed test file that does not correspond to at least one requirement in the traceability register.
- **Rationale:** A test that maps to no requirement is either an untraceable capability or dead weight; enforcing the test-to-requirement correspondence as a fail-closed gate keeps the 29119 test suite tied to the 29148 requirements and seeds the ISO/IEC/IEEE 42010 correspondence graph ([[ADR-0013]]) that later rules extend.
- **Fit criterion:** `verify-correspondences.mjs` enumerates the governed test set (`test/*.mjs`, `experiments/**/verify-*.mjs`, `*.selftest.mjs`, `*.playwright.{mjs,cjs}`, `playwright/*.mjs`, `tools/**/verify-*`) from the working tree and exits 1 listing any file absent from every RTM CodeRef (rule TR-1); it also enforces the ADR-to-requirement (AD-1) and requirement-to-view (VW-1) correspondence rules fail-closed after the [[ADR-0013]] register reconciliation.
- **Verification:** Run `node experiments/reqs-coverage/verify-correspondences.mjs`; gated in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Assurance / traceability (ISO/IEC/IEEE 42010 correspondence graph; [[ADR-0013]])
- Statement: The system shall reject any governed test file that does not
  correspond to at least one requirement in the traceability register.
- Rationale: A test that maps to no requirement is either an untraceable
  capability or dead weight. Enforcing the test-to-requirement correspondence as
  a fail-closed gate keeps the 29119 test suite tied to the 29148 requirements,
  and seeds the 42010 correspondence graph ([[ADR-0013]]) whose later rules extend
  the same engine to the decisions and views.
- Acceptance Criteria:
  - `verify-correspondences.mjs` enumerates the governed test set from the
    working tree — `test/*.mjs`, `experiments/**/verify-*.mjs`, `*.selftest.mjs`,
    `*.playwright.{mjs,cjs}`, `playwright/*.mjs`, and `tools/**/verify-*` — and
    exits 1 listing any file absent from every RTM CodeRef (rule TR-1).
  - The engine additionally enforces the ADR-to-requirement (AD-1) and
    requirement-to-view (VW-1) correspondence rules fail-closed: every ADR traces
    to a requirement and is registered in the `overview.md` decision register, and
    every requirement is described by an architecture view (the [[ADR-0013]]
    reconciliation).
  - Gated in `verify-local-gates`; deterministic, offline, dependency-free.
- Change Guidance: A new governed test must be added to an RTM CodeRef (or the
  test and its implementation removed) to pass TR-1; a new ADR must trace to a
  requirement and be registered in `overview.md`, and a new requirement must be
  described by a view, to keep AD-1 / VW-1 green ([[ADR-0013]]). Authored under the
  `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0013]]
- **Tests:** [[T-021]]
- **RTM statement:** The system shall reject any governed test file that does not correspond to at least one requirement in the traceability register.
- **Code references:**
  - [experiments/reqs-coverage/verify-correspondences.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/reqs-coverage/verify-correspondences.mjs)
  - [[ADR-0013]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

42010 correspondence-conformance engine ([[ADR-0013]]): models the assurance surface as a traceability graph and enforces correspondence rules dependency-free. Rule TR-1 fail-closed -- every governed test file (test/*.mjs, experiments/**/verify-*.mjs, *.selftest.mjs, *.playwright.*, playwright/*.mjs, tools/**/verify-*) must appear in >=1 RTM CodeRef; exits 1 listing orphans (it surfaced tools/collab-cli/ci/verify-linux.sh + verify-windows.ps1 that the git-based scan missed). Rules AD-1 (every ADR traces to a requirement AND is registered in overview.md) + VW-1 (every requirement described by an architecture view) are also fail-closed after the [[ADR-0013]] stage-2 reconciliation (overview.md §3 views + §4 register extended to REQ-011..021, §6 ADR index completed). Gated in verify-local-gates. Authored 2026-08-01 ('think bigger' correspondence-graph increment).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
