# LBA-REQ-125: Workload failures retain trace evidence and status

## Status

Proposed

## Area

Capture / agentic infrastructure ([[ADR-0098]]; [[ADR-0099]]; [[LBA-REQ-055]])

## Statement

The extension shall run an agent-supplied workload command inside a DETT-assisted capture and
preserve the DETT pair, and the NI I/O Trace capture and export when enabled, when that command fails or
times out.

## Rationale

Agents need a bounded, repeatable way to exercise a LabVIEW workload while preserving partial trace
evidence and receiving the workload and trace outcomes independently.

## Acceptance Criteria

- The command is an argument vector executed without a shell and has a finite timeout.
- A normal exit, timeout, thrown failure or runner error always attempts DETT Stop, Save and Export and, with
  I/O Trace enabled, its end marker, Stop Tracing, Close IO Trace and CSV export, before cleanup. A cleanup,
  save or export failure is reported and never presented as success.
- `capture-status.json` carries the workload outcome (exit code, timeout or error) separately from each
  trace's outcome (`complete`, `overflowed` for DETT, `partial` or `failed` with cause).
- MCP returns only status and counts. It returns no run paths, VI names or trace contents; trace files stay
  under the run folder.

## Verification

Planned ([[T-125]]). Inject normal, non-zero, timed-out and throwing workloads, plus DETT
Stop/Save/Export and I/O Trace stop/close/export failures; assert the cleanup order, output files when
possible, truthful statuses per trace and pathless MCP responses.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-125]]

## CodeRef

docs/architecture/adr/ADR-0098-dett-workload-tracing.md; docs/architecture/adr/ADR-0099-ni-io-trace-beside-dett.md; docs/requirements/srs.md; docs/testing/test-plan.md

## RTM Status

Planned
