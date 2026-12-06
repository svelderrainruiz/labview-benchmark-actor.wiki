# LBA-REQ-123: DETT starts only with the approved profile

## Status

Proposed

## Area

Capture / trace recording ([[ADR-0098]]; DRS [[ADR-0014]])

## Statement

Before starting a DETT trace, the extension shall configure and read back the approved capture
profile and export options.

## Rationale

DETT defaults include event types beyond the requested set and retain only 100,000 events by
default, discarding the oldest. Profile read-back and Stop Tracing on capacity prevent silent omissions.

## Acceptance Criteria

- The proposed profile selects Errors (Show all), Memory Allocations (threshold 1,000 bytes), Queues and
  Notifiers, Reference Leaks, User-Defined Trace Events and VI Execution.
- Event Structures and User Events are deselected; VIs is set to Show all.
- Maximum Events is 1,000,000, When Exceed Limit is Stop Tracing, and logging is off.
- The General options are Absolute time and Tab delimiter.
- No trace starts unless every profile value reads back as required. Ecosystem discussion #25 D16 approved
  this profile for implementation on 2026-12-06; a live trace needs its own authorization.

## Verification

Planned ([[T-123]]). Replay a names-and-IDs-only UIA tree through a fake driver; assert every value,
default correction, read-back failure and fail-closed path. The live UI identifiers are not yet verified.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-123]]

## CodeRef

docs/architecture/adr/ADR-0098-dett-workload-tracing.md; docs/requirements/srs.md; docs/testing/test-plan.md

## RTM Status

Planned
