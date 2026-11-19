# LBA-REQ-004: Benchmark time-cursor (draggable vertical line)

## Status

Proposed

## Area

User Interface

## Statement

The benchmark viewer shall render the metric time-series with a
**draggable vertical cursor** spanning the chart's Y extent; dragging it
left↔right shall select a point on the time (X) axis.

## Rationale



## Acceptance Criteria

- The cursor is draggable with pointer and keyboard (arrow keys step by one
  sample; Home/End jump to run start/end).
- The selected time is displayed numerically and stays within the run's time
  bounds (no selection outside the recorded window).
- Dragging is smooth (the cursor tracks input without a full re-render) and
  the selected time updates continuously during the drag.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The cursor position is the single source of truth for the
linked picture panel ([[LBA-REQ-005]]); keep them bound to one selected-time
value.

## TestID

[[T-004]]

## CodeRef

experiments/viewer-cursor/viewerCursor.mjs; experiments/viewer-cursor/verify-viewer-cursor.mjs; src/extension.ts; media/viewer.js; test/extension-activation.mjs; test/viewer-render.mjs; playwright/viewer-render.mjs; experiments/dashboard-slider/verify-scrubber.mjs; experiments/dashboard-slider/scrubberInteraction.playwright.cjs; experiments/dashboard-slider/mprrSurfaceScrub.playwright.cjs; test/viewer-plain-render.mjs

## RTM Status

Proven
