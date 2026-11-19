# LBA-REQ-075: The mesh coverage observatory (fold the mesh-run receipts into a coverage matrix)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0056]] -- the mesh coverage observatory, roadmap Phase 3->4)

## Statement

The system shall fold the governed mesh-run receipts (dispatch, fulfillment, cross-plane parity)
into a coverage matrix + a consistency ledger -- which benchmarks x which planes x how many actors fulfilled,
and whether each run's dispatch/fulfillment/parity name the SAME identity -- so a fail-closed gate proves the
operator-facing mesh dashboard reflects the receipts it summarizes.

## Rationale

the mesh dispatch->fulfill loop is closed ([[LBA-REQ-072]]/073/074) but those receipts live as three
separate artifacts; there is no single governed view answering the operator's question -- which benchmarks have
been fulfilled, across which planes, by how many actors, and does each run cohere. The benchmark observatory
([[LBA-REQ-054]]) established the single-plane pattern; the mesh needs its counterpart (roadmap Phase 3->4:
cross-plane comparison AT SCALE).

## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + committed observatory live under `experiments/mesh-fulfillment/`
(`meshObservatory.mjs` / `.selftest.mjs` / `mesh-coverage-observatory-receipt.json`); gate
`mesh-coverage-observatory` in `verify-local-gates`. Folding additional fulfilled runs extends the matrix with
no new machinery. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-075]]

## CodeRef

experiments/mesh-fulfillment/meshObservatory.mjs; experiments/mesh-fulfillment/meshObservatory.selftest.mjs; experiments/mesh-fulfillment/mesh-coverage-observatory-receipt.json; experiments/mesh-fulfillment/mesh-run-fulfillment-receipt.json; experiments/verify-local-gates.mjs

## RTM Status

Proven
