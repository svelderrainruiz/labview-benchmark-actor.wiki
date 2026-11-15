# LBA-REQ-012: Version-pinned agent base instructions

## Specification

- Status: Proposed
- Area: Agentic infrastructure (extends [[LBA-REQ-001]], [[LBA-REQ-003]])
- Statement: The system shall embed a canonical agent base-instructions document
  (`AGENTS.md`) in the `lbabus` binary and expose it via `lbabus agents`
  (print / `--out <path>` / `--check <path>`), so that every session using a
  given `lbabus` version shares byte-identical base instructions that can be
  hardened version-over-version.
- Acceptance Criteria:
  - The instructions are embedded in the versioned binary; `lbabus agents`
    prints them with a `sha256`-stamped, version-tagged header.
  - `--out <path>` materializes them to a known file location; `--check <path>`
    exits non-zero when a local copy has drifted from the embedded canonical.
  - The `ci-agents` release-harness stage gates the embed round-trip and the
    drift detection, so every published version's instructions are verified.
- Change Guidance: Iterate the source in `tools/collab-cli/agents/AGENTS.md` and
  cut a new release; do not hand-edit materialized copies.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.7 Agentic-infrastructure in [[Architecture-Packet]]
- **Decisions:** none recorded
- **Tests:** [[T-012]]
- **RTM statement:** The system shall embed version-pinned agent base instructions in the lbabus binary and expose them via the lbabus agents command (print, --out, --check) so every session on a given version shares byte-identical, hardenable base instructions.
- **Code references:**
  - [tools/collab-cli/agents/AGENTS.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/agents/AGENTS.md)
  - [tools/collab-cli/Agents.cs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/Agents.cs)
  - [tools/collab-cli/ci/Dockerfile (ci-agents)](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/ci/Dockerfile)
  - [tools/collab-cli/ci/verify-linux.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/ci/verify-linux.sh)
  - [tools/collab-cli/ci/verify-windows.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/tools/collab-cli/ci/verify-windows.ps1)

### RTM notes

Embedded resource round-trips (--out then --check exit 0) and drift is detected (--check exit 3); gated by the ci-agents Dockerfile stage in the release harness. Verified locally on Windows and in the Linux container.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
