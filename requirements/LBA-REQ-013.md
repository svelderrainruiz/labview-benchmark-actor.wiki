# LBA-REQ-013: Prioritized, addressable coordination messages

## Specification

- Status: Superseded ([[ADR-0048]] -- retired with the GitHub-Discussion transport, off-Discussions step 8b)
- Area: Agentic infrastructure (extends [[LBA-REQ-007]], [[LBA-REQ-012]])
- Supersession: RETIRED. This capability -- message priority triage (`P0`-`P3`, `--min-priority`) + plane
  addressing (`--to`/`--to-me`) -- lived entirely in the GitHub-Discussion transport's `lbabus post`/`poll`/`wait`
  commands + the `CollabMessage`/`Priority` model, all removed under the off-Discussions migration ([[ADR-0040]]
  live-only net, [[ADR-0047]] CLI transport removal). Under the live-only `lbabus net` TCP model there is no async
  inbox to triage (messages are live + point-to-point) and `net send --hosts` already targets a specific peer,
  so priority + plane-addressing are moot; the net `BusEnvelope` (`bus-msg@1`) deliberately carries neither.
  Operator decision 2026-08-03 (retire, option B). A future net-envelope priority/addressing feature would be a
  NEW requirement, not a revival of this one.
- Historical statement (no longer implemented): The coordination bus shall let a sender tag a message with a
  priority tier and an explicit addressee, and shall let a reader filter its inbox by both. It was implemented
  via `lbabus post --priority`/`--to` + `poll`/`wait --min-priority`/`--to-me` over the additive, flat-scalar,
  back-read-compatible collab-message envelope of the retired Discussion path (verified cross-plane, finding 17812593).
- Change Guidance: retired -- do not re-add priority/addressing to the removed Discussion path. If wanted on
  `net`, govern it as a new requirement + ADR on the `bus-msg@1` envelope.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Superseded (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.7 Agentic-infrastructure in [[Architecture-Packet]]
- **Decisions:** [[ADR-0048]], [[ADR-0088]]
- **Tests:** [[T-013]]
- **RTM statement:** The coordination bus shall (RETIRED -- [[ADR-0048]]) let a sender tag a message with a priority tier (P0>P1>P2>P3) and an explicit addressee and let a reader filter its inbox with --to-me/--min-priority -- superseded: this lived in the removed GitHub-Discussion post/poll transport; the live-only net bus carries no priority/addressing.
- **Code references:**
  - [[ADR-0048]]
  - [tools/collab-cli/Net.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Net.cs)

### RTM notes

RETIRED under the off-Discussions migration ([[ADR-0040]]/0047/0048). Priority triage + plane addressing were GitHub-Discussion transport features (post --priority/--to, poll/wait --min-priority/--to-me + the CollabMessage/Priority model), all removed; the live-only net BusEnvelope (bus-msg@1) carries no prio/to. Under live-only there is no async inbox to triage + net send --hosts targets a specific peer, so both are moot. Operator decision 2026-08-03 (option B). [[T-013]] retired accordingly.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
