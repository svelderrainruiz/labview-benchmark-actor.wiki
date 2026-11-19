# LBA-REQ-007: TCP/UDP coordination bus (replaces GitHub Discussion)

## Status

Proposed

## Area

Coordination Transport

## Statement

Cross-VM coordination shall use a **local TCP and UDP message
bus** in place of a GitHub Discussion, so benchmarking runs without external
network or GitHub availability.

## Rationale



## Acceptance Criteria

- Reliable, ordered coordination messages (claims, handoffs, results) use
  **TCP**; low-latency presence/liveness and time-sync beacons use **UDP**.
- Messages are schema-versioned and carry sender identity, timestamp, and a
  session id; a late-joining VM can reconstruct current session state.
- The bus degrades safely: a lost UDP beacon does not corrupt TCP-ordered
  state, and a dropped TCP peer is detected and surfaced.
- No coordination path depends on `github.com` or a Discussion at run time.
- The bus carries **inter-actor communication only** (claim / handoff / ack /
  done / progress / note) — the GitHub-Discussion replacement. It carries
  **no run data, run/frame metadata, or images**; the entire mprr ring buffer
  stays VM-local ([[LBA-REQ-009]], [[ADR-0005]]).

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Mirror the semantics of the GitHub-Discussion collab bus
(claim / handoff / ack / done, check-before-publish) so the coordination model
is preserved while the transport changes. `[Assumption]` bind to loopback or
the private Vagrant network by default; do not expose the bus publicly.

## TestID

[[T-007]]

## CodeRef

experiments/bus-prototype/receipt.json

## RTM Status

Proven
