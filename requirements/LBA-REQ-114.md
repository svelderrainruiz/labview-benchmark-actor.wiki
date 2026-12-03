# LBA-REQ-114: Correlator markers are added on purpose at the reference line, with a label

## Status

Proven

## Area

Capture / agentic infrastructure (frame correlator markers)

## Statement

The extension shall add a frame-correlator marker only when the user asks for one, at the frame under the reference line, with the label the user typed.

## Rationale

A click on the correlator timeline put a marker where the pointer was, with no label. In the
field a marker was placed with a double left-click, and 1.6.7 wrote two identical markers for it. The
person reviewing a capture wants to place a marker on purpose, at the frame he is looking at, and to name
it. Agent cues already carry a label checked by `validateMarkerLabel` (#10).

## Acceptance Criteria

- The correlator has an **Add marker** button and a label field next to it. The button adds one marker at
  the reference line: `frameIndex` is the frame under the red line, `instantMs` is that frame's `tMs`, and
  `imageGrab` is that frame's image. The marker's `kind` is `user-marker`.
- Enter in the label field adds the marker. M adds one while the field does not have focus. M with Ctrl,
  Cmd or Alt adds nothing.
- The label is trimmed and goes into the marker's `label`, the field agent cues use. It is at most 80
  characters: the host sends the limit (`MAX_MARKER_LABEL_LENGTH`) in the correlator model, and the page
  falls back to 80 when the model has no positive whole number. A longer label is refused and stays in the
  field. The host stores a posted label only after `validateMarkerLabel` accepts it, and writes nothing
  otherwise. An empty field adds a marker without a label.
- The field shows the characters left, and it clears after each marker. The same marker again (same frame,
  kind and label) is not added a second time; the marker already there is selected.
- With the extension host, the page shows the new marker at once and posts `{ type: 'frame-marker', marker,
  add }` with a request number. The host answers every add that has a request number with `{ type:
  'frame-marker-add', add }`, with `failed` and the reason when `capture.json` did not store the marker: it
  could not be read or written, the posted marker is not an object, `validateMarkerLabel` refused the label,
  or `capture.json` already holds an exact twin of it (`isTwinMarker`, on the trimmed label). The page then
  takes the marker off the timeline, the list and the selection, puts its label back into the label field
  when the field is empty, and shows "Could not add marker at frame N (reason); it is not stored." A marker
  removed while its add waits for the answer does not come back when its add fails. A later add or removal
  replaces the message.
- While the label field has focus, every key edits the field only: the arrow keys, Home, End, M, [, ],
  Delete, Backspace and Ctrl+Z do not move the line, add, step or remove. Enter while an input method is
  composing does not add.
- A click, a drag or a double-click on the timeline only moves the reference line. It adds no marker.
  Pressing on the timeline takes the focus out of the label field.
- Markers stored as `user-click` (1.6.7 and develop) are still shown and still readable by Export Clip and
  the MCP tools.

## Verification

`node test/correlated-capture.mjs` (the correlator page in JSDOM), `node
test/extension-activation.mjs` (the host) and the local gate `frame-correlator-markers`, which runs
`frameCorrelatorMarkers.selftest.mjs` and replays the committed real-Chromium receipt of
`frameCorrelatorMarkers.playwright.cjs` ([[T-114]]). Forty-six mutants each fail a check: dropping the
label, not trimming it, refusing 80 characters or accepting 81, a limit not taken from the model, a
fallback limit of 81, a fractional limit, a model limit of 81, a marker one frame late, at the next
frame's instant, with the next frame's image or the first frame's image, kind `user-click`, a click that
adds a marker, a drag that never ends, keys in the label field that reach the timeline, Enter that adds
while composing, M with a modifier, a label field that keeps the focus, no capital M, adding the same
marker twice, a field not cleared, and a host that stores the label unchecked or skips the check; for the
answered add, in the page, an add posted without a request number, an add not kept for its answer, an
answer nobody listens for, a failed add that is ignored, stays on the page or stays in the list, a label
not put back, put back over a label typed meanwhile or without updating the characters left, a failure
not shown, a failed add not marked as never stored (so a removal's failed answer brings it back), and an
add that keeps an old message; in the host, an add not answered, answered without a request number or
for another message, an answer without `failed` or without the request number, a refused label, an exact
twin or a marker that is not an object answered as stored, no twin check, and a twin check on the
untrimmed label.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-114]]

## CodeRef

src/captureMarkers.ts; src/extension.ts; experiments/mprr-capture-ring/frame-correlator.mjs; test/correlated-capture.mjs; test/extension-activation.mjs; experiments/mprr-capture-ring/frameCorrelatorMarkers.selftest.mjs; experiments/mprr-capture-ring/frameCorrelatorMarkers.playwright.cjs; experiments/mprr-capture-ring/fixtures/frame-correlator-markers-playwright-receipt.json

## RTM Status

Proven
