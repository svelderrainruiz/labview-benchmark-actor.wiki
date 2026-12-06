# LBA-REQ-126: NI I/O Trace records the same workload interval beside DETT

## Status

Proposed

## Area

Capture / trace recording ([[ADR-0099]]; DRS [[ADR-0014]])

## Statement

On a supported Windows host with `labviewBenchmarkActor.ioTrace` and
`labviewBenchmarkActor.dettTrace` enabled, the extension shall record NI I/O Trace over the same workload
interval as DETT and save one `.nitrace` capture and its `.csv` export under the run folder's `NITraces`
directory.

## Rationale

DRS [[ADR-0014]] expects the I/O Trace capture beside the DETT pair, recorded in the same session.
NI documents the NI I/O Trace VIs (Launch IO Trace, Start Tracing, Log Message, Stop Tracing, Close IO
Trace) but no command line or COM interface, and documents export only in the I/O Trace UI. Start Tracing's
Capture to File keeps every call, while the capture window keeps 1,000 by default.

## Acceptance Criteria

- The runner calls only NI's I/O Trace VIs, from the source-only helper VI `LBA_IOTrace.vi`, which LabVIEW
  CLI `RunVI` runs with `-LabVIEWPath` and `-PortNumber` of the LabVIEW process proven by [[LBA-REQ-124]]. Each
  CLI call has a finite timeout, and the CLI log is written outside `NITraces`. No undocumented I/O Trace
  interface is used, and the VSIX contains no NI VI.
- Start Tracing (Capture to File, file write mode `create`) writes `NITraces\iotrace.nitrace`, and Log
  Message writes a begin marker, before the workload/capture interval starts. After it ends, an end marker,
  Stop Tracing and Close IO Trace follow. The host-clock start and stop are recorded, and the I/O Trace
  interval encloses the workload interval.
- LBA reopens `iotrace.nitrace` in I/O Trace (File » Open) and exports `NITraces\iotrace.csv` (File » Export,
  Comma Delimited) through UI Automation patterns. `NITraces` then holds exactly `dett.det`, `dett.txt`,
  `iotrace.nitrace` and `iotrace.csv`; an existing file is refused, never overwritten.
- The status is `complete` only when every helper call exited 0, the export exists, and both markers appear in
  it; otherwise it is `partial` or `failed` with cause. LBA never reads the `.nitrace`.
- DRS accepts the run folder (DRS-REQ-009) and times the CSV calls (DRS-REQ-008).

## Verification

Planned ([[T-126]]). Host-free tests use a fake CLI and UIA driver and assert the call order, marker
nonce, fixed names, create-mode refusal, CLI log location and status rules. A laptop demonstration uses only an
operator-approved real, safe run and records a verdict and counts. It must also confirm that the installed I/O
Trace's CSV export carries Log Message entries; if it does not, this requirement is revised before
implementation is accepted.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-126]]

## CodeRef

docs/architecture/adr/ADR-0099-ni-io-trace-beside-dett.md; docs/requirements/srs.md; docs/testing/test-plan.md; docs/requirements/syrs.md

## RTM Status

Planned
