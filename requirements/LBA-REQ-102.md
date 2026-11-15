# LBA-REQ-102: Standalone Windows desktop capture

## Governed requirement

- **Requirement:** The system shall record an explicitly requested Windows desktop workload at a bounded operator-selected cadence without locating or launching LabVIEW.
- **Rationale:** A standalone synthetic UI live proof must not depend on NI activation or inherit an unreviewable 12-fps inference queue.
- **Fit criterion:** A separate Capture Desktop command records `desktop-capture` with an integer interval of 1 through 120 seconds (default 60), emits the existing pathless lifecycle/resources, and uses the existing stop/finalization path; Capture LabVIEW Launch retains its 12-fps behavior.
- **Verification:** Host-free activation, argument, cadence, and lifecycle fixtures in `npm test`; Windows desktop execution remains a separate live-proof gate.

## Specification

- Status: Planned
- Area: Capture / agentic infrastructure ([[ADR-0085]])
- Statement: The system shall record an explicitly requested Windows desktop workload at a bounded operator-selected cadence without locating or launching LabVIEW.
- Acceptance Criteria:
  - A separate Capture Desktop command requires Windows and the existing ffmpeg readiness checks, not a LabVIEW executable, licence, or launch.
  - The operator selects an integer frame interval from 1 through 120 seconds; the default is 60 seconds. Invalid values fail before starting a recorder.
  - Session and finalized capture metadata identify `desktop-capture`; cadence is retained with the capture and actual frame timestamps remain authoritative.
  - The existing Stop Capture command finalizes either workload with explicit finalizing/stopped/failed lifecycle and bounded read-only MCP evidence.
  - The existing Capture LabVIEW Launch command retains its launch guards and 12-fps behavior. No capture mutation is added to MCP.
- Verification: `npm test` covers host-free command registration, cadence validation, metadata, and frame arguments; a disposable Windows desktop proof is required before claiming live qualification.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Planned (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.7 Agentic-infrastructure in [[Architecture-Packet]]
- **Decisions:** [[ADR-0085]]
- **Tests:** [[T-102]]
- **RTM statement:** The system shall record an explicitly requested Windows desktop workload at a bounded operator-selected cadence without locating or launching LabVIEW.
- **Code references:**
  - [src/capturePlatform.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/capturePlatform.ts)
  - [src/captureSession.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/captureSession.ts)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [package.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/package.json)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [test/active-capture-mcp.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/active-capture-mcp.mjs)
  - [[ADR-0085]]

### RTM notes

[[ADR-0085]]: a separate Windows desktop command records desktop-capture at an operator-selected 1..120-second interval, preserving LabVIEW launch behavior and read-only MCP ownership. Host-free tests precede disposable Windows live proof.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
