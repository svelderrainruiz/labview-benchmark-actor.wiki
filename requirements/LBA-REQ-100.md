# LBA-REQ-100: Fail-closed autonomous N>=3 controller decision

## Governed requirement

- **Requirement:** The system shall reduce a complete signed cross-plane autonomous actor response set of at least three distinct actors to one fail-closed candidate-bound consume decision.
- **Rationale:** The live N=3 proof required manual request/result correlation and decision assembly, so a missing, duplicated, forged, wrong-task, wrong-answer, or candidate-drifted response could be mishandled outside the actor protocol.
- **Fit criterion:** `autonomousN3Controller.mjs` builds one signed actor-bound request per roster entry and revalidates every requester envelope, actor signature, task, plane, exact candidate, unique response, `SUCCESS`, and fixed known answer before emitting `autonomous-n3-decision@1` with `consume:true`.
- **Verification:** `node experiments/mesh-fulfillment/autonomousN3Controller.selftest.mjs` proves the complete N=3 path across ten cases; `lba actor-n3-decide` emits the same decision from explicit dispatch/response/key/sealed-descriptor files; gated by `mesh-autonomous-n3-controller`.

## Specification

- Status: Proven
- Area: Coordination / security / operation ([[ADR-0083]])
- Statement: The system shall reduce a complete signed cross-plane autonomous actor response set of at least three
  distinct actors to one fail-closed candidate-bound consume decision.
- Rationale: Persistent actors own execution and signed delivery, but the controller must still prove that the full
  expected roster responded exactly once for the sealed candidate before any result is consumed.
- Acceptance Criteria:
  - Dispatch construction requires at least three distinct actor identities spanning LINUX and WIN and emits one
    requester-signed, actor-specific task per roster entry.
  - Decision reduction revalidates each requester envelope and actor response against enrolled public keys, expected
    actor identity, task, plane, request digest, and exact dispatch candidate.
  - Every expected actor returns exactly one signed `SUCCESS` whose fixed known-answer result is observed 3, expected
    3, verdict `PASS`; missing, duplicate, unknown-task, failed, forged, tampered, or wrong-answer outcomes block.
  - The dispatch candidate equals the independently sealed commit/tree/bundle descriptor before `consume:true`.
  - The dependency-free reducer emits one portable `autonomous-n3-decision@1`; `lba actor-n3-decide` accepts only
    explicit local files and exits nonzero when the decision does not consume.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0083]]
- **Tests:** [[T-100]]
- **RTM statement:** The system shall reduce a complete signed cross-plane autonomous actor response set of at least three distinct actors to one fail-closed candidate-bound consume decision.
- **Code references:**
  - [experiments/mesh-fulfillment/autonomousN3Controller.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousN3Controller.mjs)
  - [experiments/mesh-fulfillment/autonomousN3Controller.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousN3Controller.selftest.mjs)
  - [experiments/mesh-fulfillment/autonomousActorProtocol.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorProtocol.mjs)
  - [scripts/lba.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/lba.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0083]]

### RTM notes

[[ADR-0083]]: the dependency-free controller builds one signed actor-bound request per distinct cross-plane roster entry and reduces responses only after revalidating enrolled requester and actor signatures, exact task/plane/request/candidate binding, one response per actor, SUCCESS, and observed=expected=3 PASS. Missing, duplicate, unknown, forged, tampered, wrong-answer, malformed, or candidate-drifted sets emit consume:false. lba actor-n3-decide consumes explicit local files. Selftest 10/10; gate mesh-autonomous-n3-controller.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
