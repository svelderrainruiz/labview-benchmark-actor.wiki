# LBA-REQ-013: Prioritized, addressable coordination messages

## Status

Superseded ([[ADR-0048]] -- retired with the GitHub-Discussion transport, off-Discussions step 8b)

## Area

Agentic infrastructure (extends [[LBA-REQ-007]], [[LBA-REQ-012]])

## Statement



## Rationale



## Acceptance Criteria



## Verification



## Historical statement (no longer implemented)

The coordination bus shall let a sender tag a message with a
priority tier and an explicit addressee, and shall let a reader filter its inbox by both. It was implemented
via `lbabus post --priority`/`--to` + `poll`/`wait --min-priority`/`--to-me` over the additive, flat-scalar,
back-read-compatible collab-message envelope of the retired Discussion path (verified cross-plane, finding 17812593).

## Supersession

RETIRED. This capability -- message priority triage (`P0`-`P3`, `--min-priority`) + plane
addressing (`--to`/`--to-me`) -- lived entirely in the GitHub-Discussion transport's `lbabus post`/`poll`/`wait`
commands + the `CollabMessage`/`Priority` model, all removed under the off-Discussions migration ([[ADR-0040]]
live-only net, [[ADR-0047]] CLI transport removal). Under the live-only `lbabus net` TCP model there is no async
inbox to triage (messages are live + point-to-point) and `net send --hosts` already targets a specific peer,
so priority + plane-addressing are moot; the net `BusEnvelope` (`bus-msg@1`) deliberately carries neither.
Operator decision 2026-08-03 (retire, option B). A future net-envelope priority/addressing feature would be a
NEW requirement, not a revival of this one.

## Change Guidance

retired -- do not re-add priority/addressing to the removed Discussion path. If wanted on
`net`, govern it as a new requirement + ADR on the `bus-msg@1` envelope.

## TestID

[[T-013]]

## CodeRef

docs/architecture/adr/ADR-0048-retire-priority-addressing.md; tools/collab-cli/Net.cs

## RTM Status

Superseded
