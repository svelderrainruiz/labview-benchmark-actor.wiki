# LBA-REQ-026: Witness independence

## Status

Proven

## Area

Assurance / anti-forgery ([[ADR-0017]]; independence axis CORRECTED by [[ADR-0068]])

## Statement

The system shall reject a corroboration quorum whose witnesses do not span
distinct enrolled OS-planes.

## Rationale

N identical nodes -- and even N DISTINCT contexts on the SAME OS -- are not N
independent witnesses. A plane is the OS the extension runs in (windows|linux); requiring
distinct OS-planes (both windows AND linux) prevents forging agreement with look-alike
same-substrate witnesses. The hypervisor/context (codespace, vbox, vmware) is not a plane.

## Acceptance Criteria

- A valid quorum spans distinct enrolled OS-planes (with two planes: both windows and linux).
- A non-enrolled witness, or one that duplicates an already-counted OS-plane (same OS), does
  not count toward the majority.
- Each counted witness's identity is recorded in the provenance.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Sub-requirement of [[LBA-REQ-023]] ([[ADR-0017]], independence axis corrected by
[[ADR-0068]]). DELIVERED as `experiments/acg-independence/independence.mjs` (assessIndependence: a
witness counts only if its OS-plane is enrolled, its identity is recorded, and it does not
duplicate an already-counted plane; independent iff >= quorumMin distinct enrolled OS-planes;
self-test 8/8, gated by `acg-independence-quorum`). The committed live {CODESPACE, LINUX} grid
is BOTH the linux plane -- single-plane, so it is HONESTLY not cross-plane independent; the
engine correctly withholds (re-derived tamper-evidently by `acg-independence-live`). A genuine
cross-plane quorum is pending a windows-plane witness (the 1.0.0 re-seal). Authored under the
`repo-standards-review` singular-requirement directive (one `shall`).

## TestID

[[T-026]]

## CodeRef

experiments/acg-independence/independence.mjs; experiments/acg-independence/independence.selftest.mjs; experiments/acg-independence/enrolled-environments.json; experiments/acg-independence/independence-receipt.json; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0017-witness-independence.md; docs/architecture/adr/ADR-0068-osplane-independence.md

## RTM Status

Proven
