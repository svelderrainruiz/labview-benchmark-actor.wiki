# LBA-REQ-004: Benchmark time-cursor (draggable vertical line)

## Specification

- Status: Proposed
- Area: User Interface
- Statement: The benchmark viewer shall render the metric time-series with a
  **draggable vertical cursor** spanning the chart's Y extent; dragging it
  left↔right shall select a point on the time (X) axis.
- Acceptance Criteria:
  - The cursor is draggable with pointer and keyboard (arrow keys step by one
    sample; Home/End jump to run start/end).
  - The selected time is displayed numerically and stays within the run's time
    bounds (no selection outside the recorded window).
  - Dragging is smooth (the cursor tracks input without a full re-render) and
    the selected time updates continuously during the drag.
- Change Guidance: The cursor position is the single source of truth for the
  linked picture panel ([[LBA-REQ-005]]); keep them bound to one selected-time
  value.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.4 Viewer in [[Architecture-Packet]]
- **Decisions:** [[ADR-0002]]
- **Tests:** [[T-004]]
- **RTM statement:** The benchmark viewer shall render a draggable vertical time cursor that selects a point on the time axis.
- **Code references:**
  - [experiments/viewer-cursor/viewerCursor.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/viewer-cursor/viewerCursor.mjs)
  - [experiments/viewer-cursor/verify-viewer-cursor.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/viewer-cursor/verify-viewer-cursor.mjs)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [media/viewer.js](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/media/viewer.js)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [test/viewer-render.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/viewer-render.mjs)
  - [playwright/viewer-render.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/playwright/viewer-render.mjs)
  - [experiments/dashboard-slider/verify-scrubber.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/dashboard-slider/verify-scrubber.mjs)
  - [experiments/dashboard-slider/scrubberInteraction.playwright.cjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/dashboard-slider/scrubberInteraction.playwright.cjs)
  - [experiments/dashboard-slider/mprrSurfaceScrub.playwright.cjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/dashboard-slider/mprrSurfaceScrub.playwright.cjs)
  - [test/viewer-plain-render.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/viewer-plain-render.mjs)

### RTM notes

PROVEN from the pure logic up to a REAL browser engine. (1) Cursor LOGIC deterministic 5/5 (verify-viewer-cursor: pointer + keyboard map to an in-bounds sample, Home/End jump to run start/end, a left-to-right drag updates the selected time, no operation selects outside the run window) -- gated by verify-local-gates. (2) The webview surface is wired CSP-safe: the openViewer command builds a strict-CSP nonce webview loading media/viewer.js which imports the shipped viewerCursor core VERBATIM (no duplicated snap math); verify-local-gates #25 + the activation test assert the manifest command + CSP-safe HTML. (3) RENDER + interaction proven in a real DOM (jsdom, test/viewer-render.mjs, npm test) AND in a REAL headless Chromium (playwright/viewer-render.mjs, maintainer): the shipped media/viewer.js renders the metric SVG (polyline + cursor line + selected dot), a real POINTER DRAG across the chart snaps the cursor to a late sample and moves the cursor line, and ArrowRight/End/Home move it over the run window, with no console errors (viewer-render-browser-receipt.json). Chromium is the same engine the VS Code extension-host webview renders in, so the render + drag are proven in the webview's actual engine (the live extension-host panel adds only the surrounding VS Code chrome, not the render). The .vsix bundles media/viewer.js + media/viewerCursor.mjs.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
