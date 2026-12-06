# LBA-REQ-122: DETT records the workload interval of an opted-in LabVIEW run

## Status

Proposed

## Area

Capture / trace recording ([[ADR-0098]]; DRS [[ADR-0014]])

## Statement

On a supported Windows host with `labviewBenchmarkActor.dettTrace` enabled, the extension shall
record the workload interval of an opted-in LabVIEW run with DETT and save one `.det` trace and its `.txt`
export under the run folder's `NITraces` directory.

## Rationale

DETT has no documented automation API, and [[ADR-0014]] requires traces to be paired, time-aligned,
kept with the run and accepted without silently overwriting evidence. DETT cannot connect until the target's
VI Server is available, so this trace covers the workload interval after LabVIEW is ready, not cold startup.

## Acceptance Criteria

- LabVIEW's VI Server is available and owned by the launched LabVIEW process; DETT connects to its exact
  application instance, starts tracing, and reports the active state before LBA starts the workload/capture
  interval.
- The workload/capture interval ends before DETT stops. The host-clock trace start and stop are recorded in
  capture metadata, and the trace interval encloses the workload interval.
- With `ioTrace` off, the newly created `NITraces` directory contains exactly `dett.det` and `dett.txt`.
  With `ioTrace` also enabled, it additionally contains `iotrace.nitrace` and `iotrace.csv` ([[LBA-REQ-126]]).
  An existing file is refused, never overwritten. The DETT export uses absolute time, Tab delimiter and
  the DRS-required columns.
- DRS accepts the run folder under DRS-REQ-009. The trace is explicitly not evidence of LabVIEW cold-start
  duration.

## Verification

Planned ([[T-122]]). Host-free tests use a UIA driver stub and assert operation order, output names,
metadata timing and overwrite refusal. A laptop demonstration uses only an operator-approved real, safe run;
it records a verdict and counts only, with no paths, screenshots, trace contents or VI names.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-122]]

## CodeRef

docs/architecture/adr/ADR-0098-dett-workload-tracing.md; docs/requirements/srs.md; docs/testing/test-plan.md; docs/requirements/syrs.md

## RTM Status

Planned
