# LBA-REQ-129: The developer is guided to save the traces, which are checked before DIAdem

## Status

Planned

## Area

DIAdem Reviewer Station entry ([[ADR-0100]]; [[ADR-0097]])

## Statement

The extension shall guide the developer, when a capture stops, to save the manual DETT and NI I/O Trace files into the run's `NITraces` folder, check them with the pinned station's read-only trace check, and gate **Open Capture in DIAdem Reviewer Station** on the check's verdict.

## Rationale

DETT and NI I/O Trace are still saved by hand; automated tracing ([[LBA-REQ-122]] to [[LBA-REQ-127]])
stays Planned. Both 3.0.0 release checks went wrong at this step: the traces were saved in the wrong
places and nothing said where they belonged (#191, #193), and a missing DETT `.txt` export surfaced only
when the station's entry refused the run (#194). The station's read-only trace check, `drs-trace-check@1`
(DRS-REQ-024), judges a run's traces, so LBA guides the save and asks the station before DIAdem opens
(#196).

## Acceptance Criteria

- When a capture stops on Windows, the extension creates the run's `NITraces` folder and shows a "Save
  your traces" guide with Copy NITraces path, Reveal in File Explorer, Show steps and Check traces. It
  shows again after each action until it is dismissed, another capture starts or the extension
  deactivates.
- Show steps lists a step for before each capture (in NI I/O Trace, with capture stopped, raise Call
  history depth in Tools » Options above the calls the capture will make, or turn on logging to a file,
  citing "Capture Options" in the NI I/O Trace help), the DETT steps (save the `.det` into `NITraces` with
  its default name, then File » Export, Ctrl+E, the `.txt` with an absolute time of day and the Tab
  delimiter) and the NI I/O Trace steps (save the `.nitrace`, then File » Export the comma-delimited export,
  into the same folder). It links NI's page on saving or exporting DETT trace data.
- While the guide is open, the extension lists the trace files in `NITraces`. A set whose names, sizes and
  write times have not changed for 2 s (30 s while a `.det` lacks its `.txt` or a `.nitrace` its export) is
  checked once. Any change starts the wait again and makes the set due again, so a file saved again in place,
  or a set removed and saved back, is checked again; checks never overlap.
- Every check of a run (automatic, from the guide, the status bar item, **Check Traces for Capture** or the
  gate before DIAdem) runs one at a time, keyed by the run folder's real path (through a junction or symbolic
  link, lower-cased on Windows; the absolute path if it cannot be resolved), so every spelling of the run is one
  run. A request while a check of the run is running waits for it, then
  gets one fresh check, shared by every request that waited, so the gate judges the files after its request.
  The Output channel and the status bar take only the result of the most recently started check.
- A check runs the verified pinned station's `tools/check-traces.ps1 -RunFolder <run folder>`, with
  `-ExpectUtcOffset` as one argument from a valid matching pair of capture-recorded UTC offsets when
  present ([[ADR-0102]]). Missing historical offsets are not inferred from the review host; partial,
  invalid or changed offsets yield a check error. Only one stdout line in the `drs-trace-check@1` shape, whose verdict matches its
  findings, with an empty stderr is accepted.
- **Check Traces for Capture** (Windows) checks the latest or a picked run, or the run ID or `"latest"` that
  a programmatic call passes. When `labviewBenchmarkActor.captureStorageRoot` is not an absolute folder path,
  it says so by the setting's name, never with the rejected value.
- **Open Capture in DIAdem Reviewer Station** checks the chosen run first. A `fail` keeps DIAdem closed and
  shows each failing finding with its fix. A `warn` other than the lone `no-traces` finding asks in a modal
  that shows each finding with its fix, and opens only on Open anyway. A `pass`, or a `warn` whose only
  finding is `no-traces`, opens without asking and says that traces are optional. A check that cannot run
  asks the same way, with its cause.
- The verdict that opens DIAdem is bound to the files present at launch. Each check records the identity of
  the set it read: every file under `NITraces`, subfolders included, by sorted relative name with its size
  and write time. Before DIAdem starts, after Open anyway or a verdict that opens, the identity is read again;
  if it changed, or a newer check of the run started, the run is checked again through the same queue and the
  rule above applies to the new verdict (a `fail` blocks, a `pass` or the lone `no-traces` warn opens, any
  other `warn` asks again). This guard runs again after the station's preparation (station root validation and
  the pinned package's hash verification), immediately before the station starts, with nothing awaited between
  it and the launch; when it declines, nothing is started. After five such checks in a row, counted over both
  runs of the guard, DIAdem is not started and the developer is asked to open the capture again once the traces
  are saved.
- A pinned station without `tools/check-traces.ps1` (DRS v0.1.0) is named ("The pinned station cannot check
  traces"), the guide still shows, and DIAdem opens as before.
- The Output channel and a status bar item get the verdict, the trace kinds found, the aggregates and each
  finding with its fix; the item checks the run again when clicked. No path or trace content is shown or
  logged: in the cause of a check that cannot run, the run folder and the station paths (matched without regard
  to case, with whatever follows them after `\` or `/`) and every other drive or UNC path (`\\host\share` or
  `//host/share`) are redacted, a quoted one whole and an unquoted one up to the end of its clause (the next
  quote, `;`, `|` or line end), including paths with spaces. A URL such as `https://host/page` stays. A quote
  closes a quoted path only when whitespace, `,`, `;`, `:`, `.`, `)`, `|` or the end of the text follows it (so
  `O'Brien` stays inside the path), and a quoted path that never closes is redacted to the end of its line. A
  cause longer than 2,000 characters is cut there and marked ` (truncated)` before a single linear scan redacts it.

## Verification

Planned. `node test/drs-runtime.mjs` (the result's validation, the gate, the text, the UTC
offset, the folder watcher on a fake clock, and the station call on a package fixture with and without
`tools/check-traces.ps1`) and `node test/extension-activation.mjs` (the guide's actions and automatic check,
the gate for `fail`, `warn`, `pass`, no traces, a station that cannot check and a check that cannot run, and
Check Traces for Capture), with a fake station check that follows `drs-trace-check@1` ([[T-129]]).
`node test/drs-trace-check-real.mjs` (#195) runs the real `tools/check-traces.ps1` from the pinned DRS v0.3.0
(#216) archive through `checkDrsTraces` on synthetic `run-<uuid>` folders: no traces is a `warn` with only
`no-traces`, two `.det` files a `fail` with the `nitraces` `two-traces` finding, `-ExpectUtcOffset:-05:00` is
accepted, a folder not named `run-<uuid>` is refused with a cause naming no path, a run with capture UTC
offsets, a text-only DETT export and a decimal-comma NI I/O Trace XML split set is a `pass` dated by the capture
offset, and no run folder changes.
The repeated stage 6 capture on 3.0.1 is the demonstration on the laptop, recorded as a verdict only.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-129]]

## CodeRef

docs/architecture/adr/ADR-0100-guided-trace-save-and-check.md; docs/requirements/srs.md; src/traceCheck.ts; src/drsRuntime.ts; src/extension.ts; package.json; test/drs-runtime.mjs; test/drs-trace-check-real.mjs; test/extension-activation.mjs

## RTM Status

Planned
