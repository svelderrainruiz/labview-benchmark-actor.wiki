# LBA-REQ-100: Fail-closed autonomous N>=3 controller decision

## Status

Proven

## Area

Coordination / security / operation ([[ADR-0083]])

## Statement

The system shall reduce a complete signed cross-plane autonomous actor response set of at least three
distinct actors to one fail-closed candidate-bound consume decision.

## Rationale

Persistent actors own execution and signed delivery, but the controller must still prove that the full
expected roster responded exactly once for the sealed candidate before any result is consumed.

## Acceptance Criteria

- Dispatch construction requires at least three distinct actor identities spanning LINUX and WIN and emits one
  requester-signed, actor-specific task per roster entry.
- Decision reduction revalidates each requester envelope and actor response against enrolled public keys, expected
  actor identity, task, plane, request digest, and exact dispatch candidate.
- Every expected actor returns exactly one signed `SUCCESS` whose fixed known-answer result is observed 3, expected
  3, verdict `PASS`; missing, duplicate, unknown-task, failed, forged, tampered, or wrong-answer outcomes block.
- The dispatch candidate equals the independently sealed commit/tree/bundle descriptor before `consume:true`.
- The dependency-free reducer emits one portable `autonomous-n3-decision@1`; `lba actor-n3-decide` accepts only
  explicit local files and exits nonzero when the decision does not consume.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-100]]

## CodeRef

experiments/mesh-fulfillment/autonomousN3Controller.mjs; experiments/mesh-fulfillment/autonomousN3Controller.selftest.mjs; experiments/mesh-fulfillment/autonomousActorProtocol.mjs; scripts/lba.mjs; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0083-fail-closed-autonomous-n3-controller.md

## RTM Status

Proven
