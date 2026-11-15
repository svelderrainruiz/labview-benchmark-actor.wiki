# LBA-REQ-075: The mesh coverage observatory (fold the mesh-run receipts into a coverage matrix)

## Governed requirement

- **Requirement:** The system shall fold the governed mesh-run receipts (dispatch, fulfillment, cross-plane parity) into a coverage matrix + a consistency ledger -- which benchmarks x which planes x how many actors fulfilled, and whether each run's dispatch/fulfillment/parity name the SAME identity -- so a fail-closed gate proves the operator-facing mesh dashboard reflects the receipts it summarizes.
- **Rationale:** The mesh dispatch->fulfill loop is closed ([[LBA-REQ-072]]/073/074) but those receipts are three separate artifacts with no single governed view of which benchmarks are fulfilled, across which planes, by how many actors -- the roadmap Phase 3->4 cross-plane-comparison-at-scale dashboard (the benchmark observatory [[LBA-REQ-054]] is the single-plane precedent).
- **Fit criterion:** `meshObservatory.mjs` folds the committed dispatch + fulfillment + parity receipts into a `mesh-coverage-observatory@1` matrix + ledger, re-derived byte-stably from the source receipts (currency) + grounded in the real fulfillment (identity + actors + planes).
- **Verification:** `node experiments/mesh-fulfillment/meshObservatory.selftest.mjs` (7/7) + the committed observatory (via the CLI) + the re-fold currency + the grounding; gated by `mesh-coverage-observatory`.

## Specification

- Status: Proven
- Area: Deployment / mesh ([[ADR-0056]] -- the mesh coverage observatory, roadmap Phase 3->4)
- Statement: The system shall fold the governed mesh-run receipts (dispatch, fulfillment, cross-plane parity)
  into a coverage matrix + a consistency ledger -- which benchmarks x which planes x how many actors fulfilled,
  and whether each run's dispatch/fulfillment/parity name the SAME identity -- so a fail-closed gate proves the
  operator-facing mesh dashboard reflects the receipts it summarizes.
- Rationale: the mesh dispatch->fulfill loop is closed ([[LBA-REQ-072]]/073/074) but those receipts live as three
  separate artifacts; there is no single governed view answering the operator's question -- which benchmarks have
  been fulfilled, across which planes, by how many actors, and does each run cohere. The benchmark observatory
  ([[LBA-REQ-054]]) established the single-plane pattern; the mesh needs its counterpart (roadmap Phase 3->4:
  cross-plane comparison AT SCALE).
- Acceptance Criteria:
  - `meshObservatory.mjs` folds each mesh run -- its dispatch (`mesh-run-dispatch@1`), fulfillment
    (`mesh-run-fulfillment-receipt@1`), and parity (`cross-plane-launch-parity-receipt@1`) -- into a coverage row
    (benchmark id + identity, dispatched, fulfilled, distinct actors, covered planes, parity proven, and a
    `consistent` flag true iff a dispatch + a fulfilled fulfillment are present and every artifact names the SAME
    identity), and derives a coverage matrix + a consistency ledger.
  - The verifier FAILS CLOSED on a run whose dispatch/fulfillment/parity disagree on identity, an un-fulfilled run
    counted coherent, a miscounted coverage statistic, a stale re-fold (the committed observatory must reproduce
    byte-for-byte from the committed source receipts), or a tampered digest.
  - The gate `mesh-coverage-observatory` proves offline: the selftest (7/7); the committed observatory validates +
    is coherent; coverage spans the fulfilled benchmarks across the LINUX + WIN planes; and the folded row is
    grounded in the real [[LBA-REQ-073]] fulfillment (same identity + actor count + covered planes).
- Change Guidance: the verifier + selftest + committed observatory live under `experiments/mesh-fulfillment/`
  (`meshObservatory.mjs` / `.selftest.mjs` / `mesh-coverage-observatory-receipt.json`); gate
  `mesh-coverage-observatory` in `verify-local-gates`. Folding additional fulfilled runs extends the matrix with
  no new machinery. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0056]]
- **Tests:** [[T-075]]
- **RTM statement:** The system shall fold the governed mesh-run receipts (dispatch, fulfillment, cross-plane parity) into a coverage matrix + a consistency ledger -- which benchmarks x which planes x how many actors fulfilled, and whether each run's dispatch/fulfillment/parity name the SAME identity -- so a fail-closed gate proves the operator-facing mesh dashboard reflects the receipts it summarizes.
- **Code references:**
  - [experiments/mesh-fulfillment/meshObservatory.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshObservatory.mjs)
  - [experiments/mesh-fulfillment/meshObservatory.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/meshObservatory.selftest.mjs)
  - [experiments/mesh-fulfillment/mesh-coverage-observatory-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-coverage-observatory-receipt.json)
  - [experiments/mesh-fulfillment/mesh-run-fulfillment-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/mesh-run-fulfillment-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0056]] the mesh coverage observatory (roadmap Phase 3->4): folds the governed mesh-run receipts (dispatch [[LBA-REQ-074]] + fulfillment [[LBA-REQ-073]] + cross-plane parity [[LBA-REQ-072]]) into a mesh-coverage-observatory@1 coverage matrix + consistency ledger -- benchmarks x planes x actors, and whether each run's dispatch/fulfillment/parity name the SAME identity. meshObservatory.mjs folds each run into a coverage row (dispatched, fulfilled, distinct actors, covered planes, parity proven, consistent) + derives the matrix + ledger; fails closed on identity-disagreement/un-fulfilled-counted-coherent/miscounted-coverage/stale-re-fold/tampered-digest (selftest 7/7). The committed observatory re-derives byte-stably from the committed source receipts (currency) + is grounded in the real [[LBA-REQ-073]] fulfillment (identity + actor count + covered planes). Gate mesh-coverage-observatory. The operator-facing mesh dashboard + the Phase 3->4 cross-plane-comparison-at-scale bridge; folding more fulfilled runs extends the matrix with no new machinery.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
