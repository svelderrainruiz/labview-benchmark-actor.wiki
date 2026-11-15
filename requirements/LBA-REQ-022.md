# LBA-REQ-022: Generated traceability matrix

## Governed requirement

- **Requirement:** The system shall generate the requirement traceability matrix from the governed requirement, test, and decision sources.
- **Rationale:** Hand-maintaining the requirement-to-view-to-decision-to-test cross-references invites drift, so deriving one matrix from the canonical SRS, RTM, architecture description, and ADR register keeps the traceability view honest and current by construction ([[ADR-0013]] correspondence graph, Stage 3).
- **Fit criterion:** `generate-traceability.mjs` reads the requirement ids and titles from `docs/requirements/srs.md`, the status / TestID / CodeRef count from `docs/requirements/rtm.csv`, the addressing architecture view from `docs/architecture/overview.md`, and the decisions from the ADR index, then writes `docs/requirements/traceability-matrix.md`; `--check` exits non-zero when the committed matrix is stale.
- **Verification:** Run `node experiments/reqs-coverage/generate-traceability.mjs --check`; gated by `traceability-matrix-current` in `verify-local-gates`.

## Specification

- Status: Proven
- Area: Assurance / traceability (ISO/IEC/IEEE 42010 correspondence graph, Stage 3; [[ADR-0013]])
- Statement: The system shall generate the requirement traceability matrix from
  the governed requirement, test, and decision sources.
- Rationale: Hand-maintaining the requirement -> view -> decision -> test -> code
  cross-references invites drift. Deriving a single matrix from the canonical
  sources (the SRS, the RTM, the architecture description, and the ADR register)
  keeps the traceability view honest and current by construction, and makes the
  correspondence graph ([[ADR-0013]]) presentable, not only enforceable.
- Acceptance Criteria:
  - `generate-traceability.mjs` reads requirement ids + titles from
    `docs/requirements/srs.md`, status / TestID / CodeRef count from
    `docs/requirements/rtm.csv`, the addressing architecture view from
    `docs/architecture/overview.md` (the `### N.M ... addresses` headings), and
    the decisions from the ADR index `README.md` "Traces to" column, then writes
    `docs/requirements/traceability-matrix.md` (one row per requirement).
  - The generator is deterministic: `--check` re-derives the matrix and exits
    non-zero when the committed file drifts from the sources.
  - Gated: `traceability-matrix-current` runs `--check` in `verify-local-gates`,
    so the derived view cannot rot.
- Change Guidance: Never hand-edit `traceability-matrix.md` -- re-run the
  generator and commit. When a source changes (a requirement, a test mapping, a
  view, or an ADR trace), regenerate. Decision recorded in [[ADR-0013]]. Authored
  under the `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0013]]
- **Tests:** [[T-022]]
- **RTM statement:** The system shall generate the requirement traceability matrix from the governed requirement, test, and decision sources.
- **Code references:**
  - [experiments/reqs-coverage/generate-traceability.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/reqs-coverage/generate-traceability.mjs)
  - [[Requirements-Traceability-Matrix]]
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

Traceability-matrix generator ([[ADR-0013]] Stage 3): generate-traceability.mjs DERIVES docs/requirements/traceability-matrix.md from the canonical graph -- requirement ids/titles (srs.md), status/TestID/CodeRef (rtm.csv), addressing view (overview.md ### N.M addresses headings), decisions (ADR index README Traces-to column). Deterministic; --check fails closed on drift; gated by traceability-matrix-current in verify-local-gates. Presents the correspondence graph that [[LBA-REQ-021]] enforces. Authored 2026-08-01 ([[ADR-0013]] roadmap Stage 3).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
