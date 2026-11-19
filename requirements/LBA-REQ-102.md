# LBA-REQ-102: Standalone Windows desktop capture

## Status

Planned

## Area

Capture / agentic infrastructure ([[ADR-0085]])

## Statement

The system shall record an explicitly requested Windows desktop workload at a bounded operator-selected cadence without locating or launching LabVIEW.

## Rationale



## Acceptance Criteria

- A separate Capture Desktop command requires Windows and the existing ffmpeg readiness checks, not a LabVIEW executable, licence, or launch.
- The operator selects an integer frame interval from 1 through 120 seconds; the default is 60 seconds. Invalid values fail before starting a recorder.
- Session and finalized capture metadata identify `desktop-capture`; cadence is retained with the capture and actual frame timestamps remain authoritative.
- The existing Stop Capture command finalizes either workload with explicit finalizing/stopped/failed lifecycle and bounded read-only MCP evidence.
- The existing Capture LabVIEW Launch command retains its launch guards and 12-fps behavior. No capture mutation is added to MCP.

## Verification

`npm test` covers host-free command registration, cadence validation, metadata, and frame arguments; a disposable Windows desktop proof is required before claiming live qualification.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-102]]

## CodeRef

src/capturePlatform.ts; src/captureSession.ts; src/extension.ts; package.json; test/extension-activation.mjs; test/active-capture-mcp.mjs; docs/architecture/adr/ADR-0085-standalone-desktop-capture.md

## RTM Status

Planned
