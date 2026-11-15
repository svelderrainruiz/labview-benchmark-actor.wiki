# LBA-REQ-068: Net-only live VM-agent drive (govern the released-CLI closed loop as a committed receipt)

## Governed requirement

- **Requirement:** The system shall record, as a committed fail-closed receipt, that the host drove the reviewer VM's Copilot agent to run the RELEASED net-only `lbabus` (collab-cli 0.15.0, pulled from the immutable `collab-cli-v0.15.0` release) and the VM reported task-correlated results back over the `lbabus net` TCP bus -- the sole coordination path, since the released CLI rejects the retired `init`/`post`/`poll`/`wait`/`delta` Discussion commands -- so a fail-closed gate proves the end-to-end net-only drive loop is reproducible off any GitHub-Discussion dependency.
- **Rationale:** [[LBA-REQ-059]] proved the read-back CORRELATION while the CLI still shipped the Discussion transport; the off-Discussions migration then completed ([[LBA-REQ-060]]..067) and collab-cli 0.15.0 shipped net-only, and the host drove the VM to install + validate that released binary over net -- proven live but ungoverned (receipts in /tmp).
- **Fit criterion:** A pure rg-free verifier (`net-only-live-drive.mjs`: schema + digest + build + validate) seals the real drives (senderId WIN) + the released-CLI net-only proof (collab-cli-v0.15.0 rejects init/post/poll/wait/delta, observed on the VM) into a committed receipt; the digest + verdict re-derive deterministically at gate time.
- **Verification:** `node reviewer-workstation/net-only-live-drive.selftest.mjs` (7/7) + the committed receipt (digest re-derivation via the verifier main); gated by `net-only-live-drive`.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0049]] -- net-only live VM-agent drive, off GitHub Discussions -- productized)
- Statement: The system shall record, as a committed fail-closed receipt, that the host drove the reviewer VM's
  Copilot agent to run the RELEASED net-only `lbabus` (collab-cli 0.15.0, pulled from the immutable
  `collab-cli-v0.15.0` GitHub Release) and the VM reported task-correlated results back over the `lbabus net`
  TCP bus -- the sole coordination path, since the released CLI rejects the retired
  `init`/`post`/`poll`/`wait`/`delta` Discussion commands -- so a fail-closed gate proves the end-to-end
  net-only drive loop is reproducible off any GitHub-Discussion dependency.
- Rationale: [[LBA-REQ-059]] ([[ADR-0039]]) proved the host<->VM-agent read-back CORRELATION, but while the CLI still
  shipped a GitHub-Discussion transport (the VM ran lbabus 0.13.0). The off-Discussions migration then completed
  ([[LBA-REQ-060]]..067) and collab-cli 0.15.0 shipped net-only (`collab-cli-v0.15.0`); the host drove the reviewer
  VM to INSTALL + VALIDATE that released binary over `net` (install, benchmark re-drive 2604.2 ms/5 PASS, and
  the WIN 0.15.0 sign-off). That capability was proven live but ungoverned -- the receipts lived in `/tmp`.
- Acceptance Criteria:
  - A committed receipt (`reviewer-workstation/net-only-live-drive-receipt.json`, schema
    `net-only-live-drive-receipt@1`) seals >=1 drive from the reviewer VM (senderId `WIN`, matched) over `net`
    plus the released-CLI net-only proof (`releaseTag: collab-cli-v0.15.0`; `init`/`post`/`poll`/`wait`/`delta`
    recorded rejected; an observed `unknown command` on the VM).
  - The verifier (`net-only-live-drive.mjs`) re-derives the digest + verdict DETERMINISTICALLY (no VM / network)
    and FAILS CLOSED on a drive that did not close the loop (a non-`WIN` sender, a disallowed net type, an
    unmatched reply), an incomplete net-only proof, a forged verdict, or a tampered digest (selftest 7/7).
  - Comms-only holds ([[ADR-0003]]): each VM reply is a one-line status only, never run data.
- Change Guidance: the verifier + selftest + receipt live under `reviewer-workstation/`
  (`net-only-live-drive.mjs` / `.selftest.mjs` / `net-only-live-drive-receipt.json`); gate `net-only-live-drive`
  in `verify-local-gates`. Refreshing to a future release = re-run the drives (`drive-agent-closed-loop.sh` +
  `await-agent-reply.mjs`) against the new binary + rebuild the receipt with the new `releaseTag`. Authored
  under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0049]]
- **Tests:** [[T-068]]
- **RTM statement:** The system shall record, as a committed fail-closed receipt, that the host drove the reviewer VM's Copilot agent to run the RELEASED net-only lbabus (collab-cli 0.15.0, pulled from the immutable collab-cli-v0.15.0 release) and the VM reported task-correlated results back over the lbabus net TCP bus -- the sole coordination path, since the released CLI rejects the retired init/post/poll/wait/delta Discussion commands -- so a fail-closed gate proves the end-to-end net-only drive loop is reproducible off any GitHub-Discussion dependency.
- **Code references:**
  - [reviewer-workstation/net-only-live-drive.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/net-only-live-drive.mjs)
  - [reviewer-workstation/net-only-live-drive.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/net-only-live-drive.selftest.mjs)
  - [reviewer-workstation/net-only-live-drive-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/net-only-live-drive-receipt.json)
  - [reviewer-workstation/drive-agent-closed-loop.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/drive-agent-closed-loop.sh)
  - [reviewer-workstation/await-agent-reply.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/await-agent-reply.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0049]] net-only live VM-agent drive: builds on the read-back mechanism of [[LBA-REQ-059]]/ADR-0039 but proves the loop with the RELEASED net-only binary (collab-cli-v0.15.0) installed on the reviewer VM. The committed net-only-live-drive-receipt@1 seals 3 real drives from the VM (senderId WIN, matched over lbabus net TCP): net-only install, benchmark re-drive (launch-to-ready 2604.2 ms/5 samples PASS), and the WIN 0.15.0 release sign-off (version=0.15.0, post=unknown command exit 1, PASS); plus the net-only CLI proof (collab-cli-v0.15.0 rejects init/post/poll/wait/delta). The verifier (net-only-live-drive.mjs) re-derives the digest + verdict deterministically + fails closed on a non-WIN/unmatched drive, an incomplete net-only proof, a forged verdict, or a tampered digest; selftest 7/7; gate net-only-live-drive. Comms-only ([[ADR-0003]]): each reply is a one-line status.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
