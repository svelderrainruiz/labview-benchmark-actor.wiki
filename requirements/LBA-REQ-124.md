# LBA-REQ-124: DETT automation proves process and desktop ownership

## Status

Proposed

## Area

Deployment / safety ([[ADR-0098]])

## Statement

The extension shall refuse DETT tracing unless it can prove that the configured LabVIEW VI Server
and DETT processes belong to this run and that the Windows session can be safely driven.

## Rationale

A listening TCP port does not identify its LabVIEW owner, and UI automation must not control an
unrelated process or operate against an unknown dialog.

## Acceptance Criteria

- The runner reads the launched LabVIEW version's `LabVIEW.ini` for the VI Server port; it does not hard-code
  3363. The port is unused before launch and is owned by the launched LabVIEW PID afterwards.
- The runner selects the exact application instance in DETT; it does not rely on automatic selection. It
  refuses when the instance is absent after refresh and a bounded wait.
- It refuses an already-running DETT, an unsupported DETT version (initial support: 26.3), a disabled or
  inaccessible VI Server, a locked or non-interactive session, or an unknown dialog. Each refusal has a
  distinct exit code and one cause line.
- It uses UI Automation patterns only, never synthetic keystrokes or mouse input. It never stops a process
  it did not start and never saves, discards or closes LabVIEW files.

## Verification

Planned ([[T-124]]). Stub process, port-owner and desktop probes to test every refusal and the
admitted case; assert no process outside the run is stopped and no input is synthesized.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-124]]

## CodeRef

docs/architecture/adr/ADR-0098-dett-workload-tracing.md; docs/requirements/srs.md; docs/testing/test-plan.md

## RTM Status

Planned
