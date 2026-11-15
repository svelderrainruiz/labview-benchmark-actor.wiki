# LBA-REQ-087: Genuine cross-plane corroboration (a windows-latest + ubuntu-latest witness prove two planes agree)

## Governed requirement

- **Requirement:** The system shall produce a genuine witness on the windows plane and the linux plane and prove, in CI, that they cross-plane corroborate over the deterministic anchors, so a fail-closed gate blocks any claim of two-plane corroboration unless both planes actually agree.
- **Rationale:** [[ADR-0068]] found the ACG's live corroboration single-plane (linux-only) -- genuine cross-plane was PENDING a windows-plane witness, and none was committed. But `windows-latest` CI is a genuine windows plane (the extension runs + the gate passes there), so a real windows witness can be produced automatically; the viewer `seriesHash` is deterministic DATA (identical on every plane), so a linux + windows witness carry the same OS-independent anchors.
- **Fit criterion:** `experiments/acg-quorum/produce-witness.mjs` emits an acg-witness-bundle-v1 from the current plane (os, version, sourceCommit, gate verdict, and the seriesHash projected from the committed mprr fixture by the shipped viewer code); pngSha256 is an optional Linux-only anchor. `.github/workflows/acg-cross-plane-corroboration.yml` runs it on a multi-substrate matrix -- ubuntu-22.04 + ubuntu-24.04 (linux plane) and windows-2022 + windows-2025 (windows plane), each after `npm test` -- and `corroborate-planes.mjs` corroborates ALL substrates (crossPlane), proving the anchor is substrate-independent.
- **Verification:** `node experiments/acg-quorum/produce-witness.selftest.mjs` (a linux+windows pair corroborates; a single-plane, divergent, or non-pass pair fails closed) gated by `acg-cross-plane-corroboration`; the workflow drift gate `acg-cross-plane-corroboration-workflow-wired`; the live dual-OS corroborate job.

## Specification

- Status: Proven
- Area: Assurance / corroboration grid ([[ADR-0069]] -- genuine cross-plane corroboration)
- Statement: The system shall produce a genuine witness on the windows plane and the linux plane and prove, in CI,
  that they cross-plane corroborate over the deterministic anchors, so a fail-closed gate blocks any claim of
  two-plane corroboration unless both planes actually agree.
- Rationale: [[ADR-0068]] corrected independence to the OS-plane and found the ACG's live corroboration single-plane
  (linux-only) -- genuine cross-plane was PENDING a windows-plane witness, and none was committed. But GitHub
  Actions `windows-latest` is a genuine windows plane (the extension activates + the gate suite passes there), so a
  real windows witness can be produced automatically from the same commit. The corroboration anchor that matters
  cross-plane is deterministic DATA: the viewer `seriesHash` (the shipped viewer's projection of the committed mprr
  fixture) is identical on every plane, so a linux + windows witness carry the same OS-independent anchors.
- Acceptance Criteria:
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
- Change Guidance: the producer + corroboration live at `experiments/acg-quorum/produce-witness.mjs` +
  `corroborate-planes.mjs` (+ `produce-witness.selftest.mjs`); the live proof is
  `.github/workflows/acg-cross-plane-corroboration.yml`; gates `acg-cross-plane-corroboration` +
  `acg-cross-plane-corroboration-workflow-wired`. Folding the produced witnesses into the full grid (attestation +
  human sign-off) and the 1.0.0 re-seal is the next step. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0069]]
- **Tests:** [[T-087]]
- **RTM statement:** The system shall produce a genuine witness on the windows plane and the linux plane and prove, in CI, that they cross-plane corroborate over the deterministic anchors, so a fail-closed gate blocks any claim of two-plane corroboration unless both planes actually agree.
- **Code references:**
  - [experiments/acg-quorum/produce-witness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/produce-witness.mjs)
  - [experiments/acg-quorum/corroborate-planes.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/corroborate-planes.mjs)
  - [experiments/acg-quorum/produce-witness.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-quorum/produce-witness.selftest.mjs)
  - [.github/workflows/acg-cross-plane-corroboration.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/acg-cross-plane-corroboration.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0069]] genuine cross-plane corroboration: [[ADR-0068]] found the ACG live corroboration single-plane (linux-only), genuine cross-plane PENDING a windows-plane witness (none committed). windows-latest CI IS a genuine windows plane (extension runs + gate passes), so produce-witness.mjs emits an acg-witness-bundle-v1 from the current plane (os, version, sourceCommit, verdict, + seriesHash projected from the committed mprr fixture by the shipped viewer code -- deterministic DATA identical on every plane). pngSha256 is an optional Linux-only anchor (null = not-claimed, not a divergence). .github/workflows/acg-cross-plane-corroboration.yml runs the producer on a multi-substrate matrix -- ubuntu-22.04 + ubuntu-24.04 (linux) and windows-2022 + windows-2025 (windows), each after npm test = the substrate verdict -- + corroborate-planes.mjs corroborates ALL substrates (crossPlane), proving the anchor is substrate-independent, FAILING CLOSED unless both planes concur AND span distinct OS-planes (crossPlane). produce-witness.selftest.mjs (5/5) proves a linux+windows pair corroborates while single-plane/divergent/non-pass fail closed; gates acg-cross-plane-corroboration + acg-cross-plane-corroboration-workflow-wired. The first genuine two-plane corroboration, automated + live. Enabled by [[ADR-0067]] (both planes build the SAME artifact); folding into the full grid + the 1.0.0 re-seal is next.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
