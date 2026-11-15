# LBA-REQ-098: Signed autonomous actor protocol

## Governed requirement

- **Requirement:** The system shall gate autonomous actor benchmark execution through an enrolled-signer protocol that binds freshness, target plane, allowlisted workload, exact candidate identity, replay state, plus an actor-signed outcome to one request digest.
- **Rationale:** The governed mesh binds dispatch through fulfillment, but host-driven SSH and hypervisor controls cannot prove that an actor independently authorized the task or prevent a captured request from being replayed against another candidate.
- **Fit criterion:** `autonomousActorProtocol.mjs` builds and validates Ed25519-signed request/response envelopes over the existing bounded `bus-msg@1` transport, requiring a short expiry, requester nonce, candidate commit/tree/bundle SHA-256, local workload allowlist, one-task concurrency, content-addressed artifacts, and bounded failure codes.
- **Verification:** `node experiments/mesh-fulfillment/autonomousActorProtocol.selftest.mjs` proves an authorized request plus signed success/BUSY outcomes while rejecting expiry, replay, unallowlisted work, tampering, un-enrolled requesters, request rebinding, and unbounded failures; gated by `mesh-autonomous-actor-protocol`.

## Specification

- Status: Proven
- Area: Deployment / security / operation ([[ADR-0081]])
- Statement: The system shall gate autonomous actor benchmark execution through an enrolled-signer protocol that
  binds freshness, target plane, allowlisted workload, exact candidate identity, replay state, plus an actor-signed
  outcome to one request digest.
- Rationale: Existing live mesh runners depend on host SSH or hypervisor control. A production actor must decide
  locally whether one bus-delivered task is authorized, current, intended for its plane, and bound to exact code.
- Acceptance Criteria:
  - Requests carry an enrolled requester signature, dispatch/task identity, target plane, nonce, issued/expiry
    timestamps, an allowlisted workload, and candidate source commit/tree/bundle SHA-256.
  - Validation rejects an un-enrolled or forged signer, wrong plane, expiry, a lifetime over 15 minutes, replayed
    requester/nonce, candidate mutation, or workload outside the local allowlist.
  - Responses bind the request digest, actor identity, plane, status, timestamps, bounded artifact metadata, and an
    enrolled actor signature.
  - Success requires a result with no failure; rejection, busy, or failure requires a bounded failure code.
  - The protocol stays dependency-free and fits within the existing one-MiB `bus-msg@1` TCP frame.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0081]]
- **Tests:** [[T-098]]
- **RTM statement:** The system shall gate autonomous actor benchmark execution through an enrolled-signer protocol that binds freshness, target plane, allowlisted workload, exact candidate identity, replay state, plus an actor-signed outcome to one request digest.
- **Code references:**
  - [experiments/mesh-fulfillment/autonomousActorProtocol.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorProtocol.mjs)
  - [experiments/mesh-fulfillment/autonomousActorProtocol.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorProtocol.selftest.mjs)
  - [experiments/acg-provenance/attest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-provenance/attest.mjs)
  - [tools/collab-cli/Net.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Net.cs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0081]]

### RTM notes

[[ADR-0081]]: bus-native actors accept only enrolled-requester Ed25519 envelopes bound to dispatch/task IDs, plane, 15-minute-or-shorter freshness, replay nonce, allowlisted workload, and exact candidate commit/tree/bundle digest. Every success, rejection, busy result, or failure is actor-signed and bound to the request digest; artifacts are content-addressed and failures expose only bounded codes. The 11-case selftest proves valid request/success/BUSY paths and rejects expiry, replay, unallowlisted work, mutation, un-enrolled requesters, request rebinding, actor-response tampering, and unbounded failure. Gate mesh-autonomous-actor-protocol.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
