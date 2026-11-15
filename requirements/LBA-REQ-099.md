# LBA-REQ-099: Persistent lbabus autonomous actor service

## Governed requirement

- **Requirement:** The system shall run each autonomous actor as a persistent cross-platform `lbabus` service that durably admits one fixed local workload per signed nonce, stores bounded artifacts in guest-local content-addressed storage, and retries cached actor-signed outcomes without re-execution.
- **Rationale:** A signed protocol alone does not own live delivery, restart state, one-task concurrency, constrained subprocess invocation, or response loss; SSH-per-task would retain the host as the execution plane.
- **Fit criterion:** Linux uses the Node 24 service/daemon with systemd; Windows uses a native Windows PowerShell 5 daemon, Startup persistence, fixed-path Git OpenSSL Ed25519, and a fixed PowerShell LabVIEWCLI workload. Both bind the same `bus-msg@1` metadata and signed protocol without request-derived commands.
- **Verification:** `node scripts/lba.mjs actor-service-check` runs 31 protocol/service/daemon/PowerShell cases, including canonical JSON and digest parity with `attest.mjs`; live Windows evidence proves reboot persistence, enrolled request verification, fixed LabVIEW result `3`, and an actor-signed response accepted by `validateActorResponse`; gated by `mesh-autonomous-actor-service`.

## Specification

- Status: Proven
- Area: Deployment / security / operation ([[ADR-0082]])
- Statement: The system shall run each autonomous actor as a persistent cross-platform `lbabus` service that
  durably admits one fixed local workload per signed nonce, stores bounded artifacts in guest-local content-addressed
  storage, and retries cached actor-signed outcomes without re-execution.
- Rationale: The signed protocol needs an actor-owned process that survives duplicate delivery, response loss, and
  restart while preventing request-controlled command execution and concurrent LabVIEW workloads.
- Acceptance Criteria:
  - The daemon launches `lbabus net listen --log` and accepts only `bus-msg@1` `CLAIM` frames whose sender and task
    metadata bind to the signed request.
  - Nonce, signed outcome, and active-task state are atomically persisted; restart does not execute an accepted
    request twice and turns an interrupted active task into a signed bounded failure.
  - Exactly one fixed local adapter executes at a time without a shell or request-derived argv; another valid request
    receives an actor-signed `BUSY` outcome.
  - The actor requires its configured candidate commit, tree, and bundle SHA-256 to equal the signed request.
  - Results are at most 64 KiB; each artifact is at most 16 MiB and stored guest-locally by SHA-256 while only bounded
    metadata crosses the bus.
  - The receive-log cursor advances only after `lbabus net send --message-file` succeeds; retries return the cached
    actor-signed outcome without re-executing.
  - Linux actors run the service under pinned Node 24; Windows actors run only native Windows PowerShell 5 for the
    daemon and fixed LabVIEWCLI workload, using fixed-path OpenSSL solely for protocol-compatible Ed25519 operations.
  - Windows canonical JSON and SHA-256 output match `attest.mjs`, the actor key remains guest-local, inbound `lbabus`
    is narrowly firewall-scoped to the configured port, and Startup persistence survives reboot and interactive logon.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** none recorded in [[Architecture-Packet]]
- **Decisions:** [[ADR-0082]]
- **Tests:** [[T-099]]
- **RTM statement:** The system shall run each autonomous actor as a persistent cross-platform lbabus service that durably admits one fixed local workload per signed nonce, stores bounded artifacts in guest-local content-addressed storage, and retries cached actor-signed outcomes without re-execution.
- **Code references:**
  - [experiments/mesh-fulfillment/autonomousActorService.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorService.mjs)
  - [experiments/mesh-fulfillment/autonomousActorService.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorService.selftest.mjs)
  - [experiments/mesh-fulfillment/autonomousActorDaemon.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorDaemon.mjs)
  - [experiments/mesh-fulfillment/autonomousActorDaemon.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorDaemon.selftest.mjs)
  - [experiments/mesh-fulfillment/autonomousActorDaemon.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorDaemon.ps1)
  - [experiments/mesh-fulfillment/autonomousActorPowerShell.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorPowerShell.selftest.mjs)
  - [experiments/mesh-fulfillment/runLabviewKnownAnswer.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/runLabviewKnownAnswer.ps1)
  - [experiments/mesh-fulfillment/autonomousActorProtocol.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mesh-fulfillment/autonomousActorProtocol.mjs)
  - [scripts/provision-autonomous-linux-actor.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/provision-autonomous-linux-actor.sh)
  - [scripts/provision-autonomous-windows-actor.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/provision-autonomous-windows-actor.ps1)
  - [scripts/lba.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/lba.mjs)
  - [tools/collab-cli/Net.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Net.cs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0082]]

### RTM notes

[[ADR-0082]]: Linux uses the dependency-free Node 24 daemon under systemd; Windows uses native Windows PowerShell 5 under the activated user's Startup session, with fixed-path OpenSSL for Ed25519 and no Node guest runtime. Both own lbabus listen/send, strict CLAIM binding, exact candidate admission, durable replay state, bounded outcomes, and fixed request-independent workloads. The 31-case actor-service-check includes PowerShell canonical JSON/SHA-256 parity. Live Windows proof survives reboot, accepts an enrolled signed request, returns LabVIEW result 3, and validates the actor-signed response. Gate mesh-autonomous-actor-service.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
