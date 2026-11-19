# LBA-REQ-098: Signed autonomous actor protocol

## Status

Proven

## Area

Deployment / security / operation ([[ADR-0081]])

## Statement

The system shall gate autonomous actor benchmark execution through an enrolled-signer protocol that
binds freshness, target plane, allowlisted workload, exact candidate identity, replay state, plus an actor-signed
outcome to one request digest.

## Rationale

Existing live mesh runners depend on host SSH or hypervisor control. A production actor must decide
locally whether one bus-delivered task is authorized, current, intended for its plane, and bound to exact code.

## Acceptance Criteria

- Requests carry an enrolled requester signature, dispatch/task identity, target plane, nonce, issued/expiry
  timestamps, an allowlisted workload, and candidate source commit/tree/bundle SHA-256.
- Validation rejects an un-enrolled or forged signer, wrong plane, expiry, a lifetime over 15 minutes, replayed
  requester/nonce, candidate mutation, or workload outside the local allowlist.
- Responses bind the request digest, actor identity, plane, status, timestamps, bounded artifact metadata, and an
  enrolled actor signature.
- Success requires a result with no failure; rejection, busy, or failure requires a bounded failure code.
- The protocol stays dependency-free and fits within the existing one-MiB `bus-msg@1` TCP frame.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-098]]

## CodeRef

experiments/mesh-fulfillment/autonomousActorProtocol.mjs; experiments/mesh-fulfillment/autonomousActorProtocol.selftest.mjs; experiments/acg-provenance/attest.mjs; tools/collab-cli/Net.cs; experiments/verify-local-gates.mjs; docs/architecture/adr/ADR-0081-signed-autonomous-actor-protocol.md

## RTM Status

Proven
