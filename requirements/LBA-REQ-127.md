# LBA-REQ-127: NI I/O Trace runs only on an exclusive instance with verified options

## Status

Proposed

## Area

Deployment / safety ([[ADR-0099]]; [[ADR-0098]])

## Statement

The extension shall refuse any NI I/O Trace launch without a run-scoped safe-start confirmation,
and refuse recording unless no NI I/O Trace instance runs before the run, no LabVIEW process other than the
launched one runs, and the documented I/O Trace capture options read back as required.

## Rationale

NI allows one I/O Trace instance, and Launch IO Trace launches it only when none runs, so a
running instance belongs to someone else. I/O Trace records the NI API calls of the machine's applications
and slows the application and the whole system. NI's pause-and-dialog error action would block an unattended
run, and Large buffer mode records up to 64 KB of each buffer. Capture on at launch would start before the
interval, and a split log continues in `*.000001.nitrace`, which DRS-REQ-009 refuses as a second `.nitrace`.
NI documents these options only in Tools » Options, changeable while capture is stopped, and Start Tracing has
no input for them. Launch IO Trace has no capture-off input, so a post-launch check cannot prevent recording
or writing to the previous logging destination during startup.

## Acceptance Criteria

- The runner refuses when an I/O Trace process exists before `launch` or a LabVIEW process other than the one
  it launched is running.
- Before every launch, including the export relaunch, require confirmation from the operator or a separately
  authorized setup executor that capture on launch and Log to File were verified off for the current Windows
  account and installed I/O Trace, the application was closed, and preferences have not changed since.
  Confirmation is scoped to this run, expires at its end and is not reusable for another run. Missing,
  invalid or revoked confirmation refuses before the helper's launch call. A default setting is not evidence.
  Preparation is separately authorized: opening an unprepared instance may itself capture. The runner never
  launches to obtain confirmation or writes preferences to prepare the application.
- After Launch IO Trace and before Start Tracing, the runner reads back, without changing them: Start I/O
  Trace with capture on = off; Action to Take on API Error = Continue capturing and ignore error; Buffer Limit
  Per Parameter = Small buffer; Log to File = off; Split Contents Across Multiple Files = off. It cancels the
  Options dialog. A mismatch refuses the run and names the option.
- If capture is unexpectedly active after launch, do not open Options while it is active. Unexpected capture
  or a startup-option mismatch invalidates confirmation; stop/close only the owned instance, do not retry
  automatically, and report failure with possible launch-time capture. Do not claim the refusal prevented
  recording or remove files from a previous logging destination.
- Each refusal (missing/invalid confirmation, existing I/O Trace, other LabVIEW process, unexpected capture,
  option mismatch, failed or timed-out CLI call) has a distinct exit code and one cause line. [[LBA-REQ-124]]'s
  desktop, dialog and no-synthetic-input rules apply.
- The runner never writes I/O Trace options and never stops an I/O Trace or LabVIEW process it did not start.
- `capture-status.json` marks the run `ioTraceActive: true`, so its timings are not taken for untraced ones.

## Verification

Planned ([[T-127]]). Stub run-scoped confirmation, the process list, CLI results and an Options UIA
tree, including a launch that would immediately capture/log. Assert missing or stale confirmation prevents
both initial and export launches, and unexpected capture is reported truthfully with owned-instance cleanup
and no automatic retry. Assert each refusal, no option write, no previous log removal, no foreign process
stopped and the `ioTraceActive` flag. The live I/O Trace UIA identifiers are not yet verified.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-127]]

## CodeRef

docs/architecture/adr/ADR-0099-ni-io-trace-beside-dett.md; docs/requirements/srs.md; docs/testing/test-plan.md

## RTM Status

Planned
