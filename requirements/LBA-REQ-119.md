# LBA-REQ-119: A capture opens in the DIAdem Reviewer Station

## Status

Planned

## Area

DIAdem Reviewer Station entry ([[ADR-0097]]; G25)

## Statement

The extension shall offer **Open Capture in DIAdem Reviewer Station** for the latest or a picked capture, which converts the capture with the pinned station into `labviewBenchmarkActor.drsStationRoot` and opens it in DIAdem VIEW, writing nothing inside the capture's run folder.

## Rationale

A license holder reviews a capture's frames, curves and traces on one time base in DIAdem VIEW.
DRS [[ADR-0016]] lets data flow only one way, from LBA's files to the station, which writes only under
`<stationRoot>`. Ecosystem SYS-REQ-074 keeps the captures and the station's output on the holder's machine
(discussion #25, D13; DRS [[ADR-0017]]).

## Acceptance Criteria

- The command offers the latest capture and a pick of the captures under the capture storage root.
- Before the station runs, the pin is checked ([[LBA-REQ-121]]), and `labviewBenchmarkActor.drsStationRoot` must
  be an absolute folder that is neither equal to nor inside a run folder (a folder holding a run marker such
  as `capture.json`, wherever it is). Otherwise the command refuses, as DRS-REQ-014 refuses such a root.
- The extension runs the pinned station's entry command with the run folder and the station root
  (DRS [[ADR-0017]]). The station converts the capture into the station root and opens it in DIAdem VIEW. The
  extension reads back only the exit code and its one line of cause.
- The extension writes nothing inside the run folder: every file in it keeps its name, size and SHA-256, and
  no file is added.
- A refusal or a station failure, such as a non-zero exit, gives a one-line cause and a fix hint in a warning
  and in the Output channel.
- When the station refuses a run because its DETT `.det` and `.txt` pair is missing (the run has no UTC
  offset) or its `.txt` was exported in relative time, the fix hint is the DETT export step: File » Export
  (Ctrl+E) into the same `NITraces` folder, keeping DETT's default time format `HH:mm:ss.fffffff`. It does not
  suggest `--utc-offset`, which the entry command cannot take (#194).
- The command sends no capture byte over the network.

## Verification

Planned. `npm test` with a fake station: a read-only synthetic run folder listed before and
after the run; station roots that are empty, relative, equal to a run folder and inside one; a non-zero exit
with its line of cause; a refusal for a missing DETT pair, whose hint is the export step; and no network call ([[T-119]]). The DIAdem VIEW part is checked by hand on a license
holder's machine and recorded without data, as DRS checks its layouts; no release gate needs DIAdem.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-119]]

## CodeRef

docs/architecture/adr/ADR-0097-diadem-reviewer-station-entry.md; docs/requirements/srs.md; src/drsRuntime.ts; src/extension.ts; package.json; test/drs-runtime.mjs

## RTM Status

Planned
