# LBA-REQ-026: Witness independence

## Governed requirement

- **Requirement:** The system shall reject a corroboration quorum whose witnesses do not span distinct enrolled OS-planes.
- **Rationale:** N identical nodes -- and even N distinct contexts on the SAME OS -- are not N independent witnesses; a plane is the OS the extension runs in, so requiring distinct OS-planes (windows AND linux) prevents forging agreement with same-substrate witnesses ([[ADR-0068]] corrects [[ADR-0017]]).
- **Fit criterion:** A valid quorum spans distinct enrolled OS-planes; a non-enrolled witness or one that duplicates an already-counted plane (same OS) does not count toward the majority, and each counted witness's identity is recorded in the provenance.
- **Verification:** The witness-independence engine (`experiments/acg-independence/independence.mjs`, self-test 8/8) counts a witness only if its OS-plane is enrolled, its identity is recorded, and it does not duplicate an already-counted plane; gated by `acg-independence-quorum`, and the committed live grid is single-plane (linux) so the engine correctly WITHHOLDS corroboration, re-derived by `acg-independence-live` (cross-plane pending a windows witness).

## Specification

- Status: Proven
- Area: Assurance / anti-forgery ([[ADR-0017]]; independence axis CORRECTED by [[ADR-0068]])
- Statement: The system shall reject a corroboration quorum whose witnesses do not span
  distinct enrolled OS-planes.
- Rationale: N identical nodes -- and even N DISTINCT contexts on the SAME OS -- are not N
  independent witnesses. A plane is the OS the extension runs in (windows|linux); requiring
  distinct OS-planes (both windows AND linux) prevents forging agreement with look-alike
  same-substrate witnesses. The hypervisor/context (codespace, vbox, vmware) is not a plane.
- Acceptance Criteria:
  - A valid quorum spans distinct enrolled OS-planes (with two planes: both windows and linux).
  - A non-enrolled witness, or one that duplicates an already-counted OS-plane (same OS), does
    not count toward the majority.
  - Each counted witness's identity is recorded in the provenance.
- Change Guidance: Sub-requirement of [[LBA-REQ-023]] ([[ADR-0017]], independence axis corrected by
  [[ADR-0068]]). DELIVERED as `experiments/acg-independence/independence.mjs` (assessIndependence: a
  witness counts only if its OS-plane is enrolled, its identity is recorded, and it does not
  duplicate an already-counted plane; independent iff >= quorumMin distinct enrolled OS-planes;
  self-test 8/8, gated by `acg-independence-quorum`). The committed live {CODESPACE, LINUX} grid
  is BOTH the linux plane -- single-plane, so it is HONESTLY not cross-plane independent; the
  engine correctly withholds (re-derived tamper-evidently by `acg-independence-live`). A genuine
  cross-plane quorum is pending a windows-plane witness (the 1.0.0 re-seal). Authored under the
  `repo-standards-review` singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.9 Corroboration-grid in [[Architecture-Packet]]
- **Decisions:** [[ADR-0017]], [[ADR-0068]]
- **Tests:** [[T-026]]
- **RTM statement:** The system shall reject a corroboration quorum whose witnesses do not span distinct enrolled OS-planes.
- **Code references:**
  - [experiments/acg-independence/independence.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-independence/independence.mjs)
  - [experiments/acg-independence/independence.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-independence/independence.selftest.mjs)
  - [experiments/acg-independence/enrolled-environments.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-independence/enrolled-environments.json)
  - [experiments/acg-independence/independence-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-independence/independence-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0017]]
  - [[ADR-0068]]

### RTM notes

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0017]], independence axis CORRECTED by [[ADR-0068]]): a plane is the OS the extension RUNS in (windows|linux); the hypervisor/context (codespace, vbox, vmware) is NOT a plane -- N linux contexts are ONE linux plane. DELIVERED: experiments/acg-independence/independence.mjs assessIndependence counts a witness toward the quorum ONLY when its OS-plane is enrolled, its identity is recorded, and it does not duplicate an already-counted plane; independent iff >= quorumMin distinct enrolled OS-planes remain (with two planes: BOTH windows AND linux), else fail-closed. Self-test 8/8 gated by acg-independence-quorum. HONEST: the committed live {codespace, host-linux} grid is BOTH the linux plane -- single-plane -- so it is correctly NOT cross-plane independent; the engine WITHHOLDS (independence-receipt.json independent:false), re-derived by acg-independence-live. A genuine cross-plane quorum is pending a windows-plane witness (the operator-gated 1.0.0 re-seal).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
