# LBA-REQ-080: The composite mesh-run-attested decision (one verdict to trust a run)

## Status

Proven

## Area

Deployment / mesh ([[ADR-0061]] -- the composite mesh-run-attested decision, roadmap Phase 3)

## Statement

The system shall decide a mesh run FULLY ATTESTED only when its fulfillment, cross-plane parity,
verified-tier signatures, transparency inclusion, and append-only proof all hold and name the SAME run identity
-- so a fail-closed gate gives a consumer ONE verdict to trust a mesh run end-to-end.

## Rationale

the mesh sub-proofs ([[LBA-REQ-072]]..079) are each a separate fail-closed gate over its own receipt, but
a consumer that wants to TRUST a run (before letting its result inform a release) had no single decision to check
-- and would have to confirm by hand that the five verifiers all refer to the SAME run rather than a mix of
receipts. The composite-release-decision ([[LBA-REQ-071]]) established the pattern: conjoin independent gates into one
enforced verdict bound to the same subject.

## Acceptance Criteria

- `meshAttested.mjs` `decideAttested` conjoins the five sub-proofs by REUSING their verifiers -- `decideFulfillment`
  (073), `validateReceipt` on the parity receipt (072), `validateVerifiedCollection` (077),
  `validateLoggedCollection` (078), `validateHistory` (079) -- with no new proof logic.
- A run is `attested` iff every gate passes AND all five layers name the SAME run identity
  (`fulfillment.identity === parity.launchIdentity === verified.identity === logged.identity` and the fulfillment
  decision's identity) -- the cross-proof identity binding.
- A `mesh-run-attested@1` receipt records the five gate booleans + the shared identity + the verdict;
  `validateReceipt` re-derives the decision from the committed source receipts (currency) and fails closed on a
  stale gate set, an identity mismatch, a verdict that contradicts the re-derived decision, or a tampered digest.
- The gate `mesh-run-attested` proves offline: the selftest (7/7, one break per sub-proof); the committed decision
  re-derives from every source receipt; all five gates pass; the identity is consistent; and `mesh-run.yml` runs
  the capstone step.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the verifier + selftest + committed decision live under `experiments/mesh-fulfillment/`
(`meshAttested.mjs` / `.selftest.mjs` / `mesh-run-attested-receipt.json`); the workflow step is in
`.github/workflows/mesh-run.yml`; gate `mesh-run-attested` in `verify-local-gates`. It mirrors the
composite-release-decision ([[LBA-REQ-071]]); the mesh subsystem (072-080) is complete. Authored under the
singular-requirement directive (one `shall`).

## TestID

[[T-080]]

## CodeRef

experiments/mesh-fulfillment/meshAttested.mjs; experiments/mesh-fulfillment/meshAttested.selftest.mjs; experiments/mesh-fulfillment/mesh-run-attested-receipt.json; experiments/verify-local-gates.mjs

## RTM Status

Proven
