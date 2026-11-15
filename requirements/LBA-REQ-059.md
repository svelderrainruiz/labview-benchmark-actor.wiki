# LBA-REQ-059: Host<->VM-agent closed loop over the lbabus net TCP bus

## Governed requirement

- **Requirement:** The system shall close the host<->VM-agent coordination loop over the `lbabus net` TCP bus -- after driving the reviewer VM's Copilot agent, the host awaits the agent's reply frame correlated by task id (fail-closed on mismatch/timeout) and the signed reviewer verdict announces with a semantic net type (RESOLVED/REFINE/BLOCKED), so a fail-closed gate proves the read-back + the semantic types are correctly derived and coordination rides TCP, not a GitHub Discussion.
- **Rationale:** `drive-agent-chat.sh` drove the VM's chat fire-and-screenshot with no programmatic read-back, and the verdict announcement ([[LBA-REQ-058]]) rode a GitHub Discussion; an operator directive moves coordination onto the private TCP bus (`lbabus net`, [[LBA-REQ-007]]) and deprecates Discussions.
- **Fit criterion:** `await-agent-reply.mjs` runs `lbabus net listen` + correlates the VM agent's reply by task/type (fail-closed); `drive-agent-closed-loop.sh` composes inject (`drive-agent-chat.sh`) + await; the net type set gains RESOLVED/REFINE/BLOCKED (option A); guest->host proven in `provider-delegation/vm-run-evidence.json`.
- **Verification:** Run `node reviewer-workstation/await-agent-reply.selftest.mjs` (7/7); gated by `closed-loop-readback`. Live: 3 drives from the reviewer VM (senderId WIN) -- loop, benchmark review (2604 ms/5 PASS), verdict RESOLVED -- all over TCP.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0039]] -- host<->VM-agent closed loop over TCP, off GitHub Discussions)
- Statement: The system shall close the host<->VM-agent coordination loop over the `lbabus net` TCP bus --
  after driving the reviewer VM's Copilot agent, the host awaits the agent's reply frame correlated by task
  id (fail-closed on mismatch/timeout), and the signed reviewer verdict announces with a semantic net type
  (RESOLVED/REFINE/BLOCKED) -- so a fail-closed gate proves the read-back + the semantic types are correctly
  derived and coordination rides TCP, not a GitHub Discussion.
- Rationale: `drive-agent-chat.sh` drove the VM's chat FIRE-AND-SCREENSHOT (a human read PNGs); there was no
  programmatic read-back, so the host agent could not close the loop. The verdict announcement ([[LBA-REQ-058]])
  rode a GitHub Discussion; an operator directive ("TCP, deprecate the use of github discussions") moves
  coordination onto the private TCP bus that already exists (`lbabus net`, [[LBA-REQ-007]], [[ADR-0003]]/0004).
- Acceptance Criteria:
  - `await-agent-reply.mjs` runs `lbabus net listen`, parses the rendered frame, and returns the VM agent's
    reply CORRELATED by `--task` + `--type`; it FAILS CLOSED on a task mismatch or a timeout (never accepts an
    uncorrelated frame as the answer).
  - `drive-agent-closed-loop.sh` composes the two halves: it starts the awaiter, then keyboard-injects the
    prompt PLUS a deterministic report-back line (single-line; a newline would submit early) so the VM agent
    replies over TCP.
  - The `net` envelope type set carries RESOLVED/REFINE/BLOCKED (option A), so a signed verdict announces over
    `net` as a first-class semantic event (pass->RESOLVED), preserving [[ADR-0038]]'s semantics off the Discussion bus.
  - Comms-only holds ([[ADR-0003]]): the reply/announcement is a one-line status only, never run data.
- Change Guidance: `await-agent-reply.mjs` (+ `.selftest.mjs`), `drive-agent-closed-loop.sh`, and
  `closed-loop-readback-proof.sh` live under `reviewer-workstation/`; the net type set is `BusWire.Types` in
  `tools/collab-cli/Net.cs`. The FULL retirement of the GitHub-Discussion transport is deferred ([[ADR-0039]]
  Consequences). Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0039]]
- **Tests:** [[T-059]]
- **RTM statement:** The system shall close the host<->VM-agent coordination loop over the lbabus net TCP bus -- after driving the reviewer VM's Copilot agent, the host awaits the agent's reply frame correlated by task id (fail-closed on mismatch/timeout) and the signed reviewer verdict announces with a semantic net type (RESOLVED/REFINE/BLOCKED), so a fail-closed gate proves the read-back + the semantic types are correctly derived and coordination rides TCP, not a GitHub Discussion.
- **Code references:**
  - [reviewer-workstation/await-agent-reply.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/await-agent-reply.mjs)
  - [reviewer-workstation/await-agent-reply.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/await-agent-reply.selftest.mjs)
  - [reviewer-workstation/drive-agent-closed-loop.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/drive-agent-closed-loop.sh)
  - [reviewer-workstation/drive-agent-chat.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/drive-agent-chat.sh)
  - [reviewer-workstation/closed-loop-readback-proof.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/closed-loop-readback-proof.sh)
  - [reviewer-workstation/closed-loop-readback-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/closed-loop-readback-receipt.json)
  - [tools/collab-cli/Net.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Net.cs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0039]] host<->VM-agent closed loop over TCP: await-agent-reply.mjs runs lbabus net listen + correlates the VM agent's reply by task/type (fail-closed on mismatch/timeout); drive-agent-closed-loop.sh composes keyboard-inject (drive-agent-chat.sh) + await; the net envelope type set (BusWire.Types in Net.cs) gains RESOLVED/REFINE/BLOCKED (option A) so a signed verdict rides net as a semantic event; guest->host proven in provider-delegation/vm-run-evidence.json; gate closed-loop-readback (await-agent-reply selftest 7/7 + committed closed-loop-readback-receipt.json + net-types assertion). Live: 3 drives from the reviewer VM (senderId WIN) -- closed loop (lbabus ready on VM), release-with-review (ext 0.5.0 launch-to-ready 2604 ms/5 samples PASS via lba-benchmark-summary), verdict announcement (RESOLVED: PASS) -- all over TCP, no GitHub Discussion.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
