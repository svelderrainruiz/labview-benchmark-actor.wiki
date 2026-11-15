# LBA-REQ-045: Human-assisted VM bridge

## Governed requirement

- **Requirement:** The system shall provide a human-assisted terminal bridge to the golden VM that lets an automation agent drive the VM's interactive shell while a human types any password or token directly on the VM, so a fail-closed gate proves credentials never transit the agent.
- **Rationale:** Agent-driven golden-VM onboarding ([[ADR-0023]]) needs secrets -- LabVIEW and VIPM activation, sudo -- that must never pass through the agent or the model; a shared tmux session on the VM lets the agent drive while the human supplies credentials in-band, at the prompt ([[ADR-0032]]).
- **Fit criterion:** `tools/vm-bridge/vm-bridge.sh` is a shared tmux session on the VM; the agent drives via tmux send-keys/capture-pane over ssh (run/send/keys/read), `secret?` detects a credential prompt to hand off, `attach` prints the human's one-line attach; `checkVmBridge` fails closed unless the bridge is secret-safe (no --password/read -s/sshpass) and the receipt shows the agent detected but never answered a prompt.
- **Verification:** Run `node experiments/vm-bridge/verify-vm-bridge.selftest.mjs` (4/4); gated by `vm-bridge-human-assisted-secret-safety`. Live: agent drove the scratch VM; a real `password:` prompt was detected (exit 42) + handed off, never answered.

## Specification

- Status: Proven
- Area: Deployment / onboarding ([[ADR-0032]] -- human-in-the-loop secret safety)
- Statement: The system shall provide a human-assisted terminal bridge to the golden
  VM that lets an automation agent drive the VM's interactive shell while a human
  types any password or token directly on the VM, so a fail-closed gate proves
  credentials never transit the agent.
- Rationale: Agent-driven golden-VM onboarding ([[ADR-0023]]) needs secrets -- LabVIEW
  and VIPM activation, sudo passwords -- that must never pass through the automation
  agent or the LLM. A shared tmux session that lives on the VM lets the agent drive
  every non-secret step while the human supplies a credential in-band, exactly at the
  prompt ([[ADR-0032]]).
- Acceptance Criteria:
  - `tools/vm-bridge/vm-bridge.sh` drives the VM's shell over ssh via tmux
    `send-keys`/`capture-pane` (run/send/keys/read) and offers a human `attach`.
  - `secret?` detects a credential prompt so the agent hands off instead of answering.
  - The bridge is secret-safe: no `--password`/`--token` flag, no `read -s`, no
    `sshpass`, no credential env var. `checkVmBridge` fails closed on any of these.
  - Live evidence: the agent drove the scratch VM and a real `password:` prompt was
    detected (agent exit 42) + handed off to the human, never answered; the receipt
    records it.
- Change Guidance: The checker `experiments/vm-bridge/checkVmBridge.mjs` plus its
  self-test are gated by `vm-bridge-human-assisted-secret-safety` in
  `verify-local-gates` and mapped in the RTM. Authored under the singular-requirement
  directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0032]]
- **Tests:** [[T-045]]
- **RTM statement:** The system shall provide a human-assisted terminal bridge to the golden VM that lets an automation agent drive the VM's interactive shell while a human types any password or token directly on the VM, so a fail-closed gate proves credentials never transit the agent.
- **Code references:**
  - [tools/vm-bridge/vm-bridge.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/vm-bridge/vm-bridge.sh)
  - [experiments/vm-bridge/checkVmBridge.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-bridge/checkVmBridge.mjs)
  - [experiments/vm-bridge/verify-vm-bridge.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-bridge/verify-vm-bridge.selftest.mjs)
  - [experiments/vm-bridge/fixtures/vm-bridge-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/vm-bridge/fixtures/vm-bridge-receipt.json)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0032]] human-in-the-loop secret safety: shared tmux session ON THE VM; agent drives via tmux send-keys/capture-pane over ssh (run/send/keys/read), secret? detects a credential prompt to hand off, attach gives the human a one-line attach; checkVmBridge fails closed unless secret-safe (no --password/read -s/sshpass) and the receipt shows the agent detected but never answered a prompt; PROVEN LIVE -- agent drove the scratch VM, real password: prompt detected (exit 42) + handed off; gate vm-bridge-human-assisted-secret-safety (selftest 4/4).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
