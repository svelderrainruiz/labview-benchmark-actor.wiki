# LBA-REQ-087: Genuine cross-plane corroboration (a windows-latest + ubuntu-latest witness prove two planes agree)

## Status

Proven

## Area

Assurance / corroboration grid ([[ADR-0069]] -- genuine cross-plane corroboration)

## Statement

The system shall produce a genuine witness on the windows plane and the linux plane and prove, in CI,
that they cross-plane corroborate over the deterministic anchors, so a fail-closed gate blocks any claim of
two-plane corroboration unless both planes actually agree.

## Rationale

[[ADR-0068]] corrected independence to the OS-plane and found the ACG's live corroboration single-plane
(linux-only) -- genuine cross-plane was PENDING a windows-plane witness, and none was committed. But GitHub
Actions `windows-latest` is a genuine windows plane (the extension activates + the gate suite passes there), so a
real windows witness can be produced automatically from the same commit. The corroboration anchor that matters
cross-plane is deterministic DATA: the viewer `seriesHash` (the shipped viewer's projection of the committed mprr
fixture) is identical on every plane, so a linux + windows witness carry the same OS-independent anchors.

## Acceptance Criteria

- `experiments/acg-quorum/produce-witness.mjs` emits an acg-witness-bundle-v1 from the CURRENT plane: os from the
  platform, version from package.json, sourceCommit from the commit, verdict from the plane's own gate run, and
  seriesHash computed from the committed mprr fixture; pngSha256 is optional (a non-rendering plane omits it, and
  assembleWitness + compareWitnesses treat a null Linux-only anchor as not-claimed, not a divergence).
- `.github/workflows/acg-cross-plane-corroboration.yml` runs the producer on a multi-substrate matrix --
  ubuntu-22.04 + ubuntu-24.04 (linux plane) and windows-2022 + windows-2025 (windows plane), each after `npm
  test` (the substrate's verdict) -- and the corroborate job runs `corroborate-planes.mjs` over ALL substrates,
  FAILING CLOSED unless they concur AND span distinct OS-planes (crossPlane); proves the anchor is substrate-independent.
- `produce-witness.selftest.mjs` proves a linux+windows pair corroborates while a single-plane, divergent, or
  non-pass pair fails closed (gate `acg-cross-plane-corroboration`); a drift gate keeps the workflow wired.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

the producer + corroboration live at `experiments/acg-quorum/produce-witness.mjs` +
`corroborate-planes.mjs` (+ `produce-witness.selftest.mjs`); the live proof is
`.github/workflows/acg-cross-plane-corroboration.yml`; gates `acg-cross-plane-corroboration` +
`acg-cross-plane-corroboration-workflow-wired`. Folding the produced witnesses into the full grid (attestation +
human sign-off) and the 1.0.0 re-seal is the next step. Authored under the singular-requirement directive (one `shall`).

## TestID

[[T-087]]

## CodeRef

experiments/acg-quorum/produce-witness.mjs; experiments/acg-quorum/corroborate-planes.mjs; experiments/acg-quorum/produce-witness.selftest.mjs; .github/workflows/acg-cross-plane-corroboration.yml; experiments/verify-local-gates.mjs

## RTM Status

Proven
