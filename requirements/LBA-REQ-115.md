# LBA-REQ-115: Correlator markers can be listed, removed and restored

## Status

Proven

## Area

Capture / agentic infrastructure (frame correlator markers)

## Statement

The extension shall let the user remove any marker of a capture, from the frame correlator with Undo or from a capture on disk, and let an agent remove one marker through MCP.

## Rationale

Nothing removed a marker. The host only appended to `capture.json`, so a stray click or a 1.6.7
double-click twin stayed in the capture and in every clip made from it. An agent could add a cue with
`add_capture_marker` but could not take it back (#10).

## Acceptance Criteria

- A list under the timeline shows one row per marker, in time order: frame, time, kind, label and a **×**
  button. Markers at the same instant (the 1.6.7 twins) are separate rows, in stored order. Clicking a
  row or pressing a pin moves the reference line to that marker and selects it; pressing a pin does not
  scrub. Moving the line off the marker clears the selection.
- **×**, Delete and Backspace remove the selected marker at once. The page shows "Removed marker at frame
  N: Undo". **Undo** and Ctrl+Z (Cmd+Z) put back the latest removal first, and go back through every
  removal made since the correlator opened. Ctrl+Shift+Z and Ctrl+Alt+Z do not undo. Until the host has
  answered a removal, the page shows "Removing marker at frame N:" and Undo is disabled. Until it has
  answered an Undo, the page shows "Restoring marker at frame N…" and Undo is disabled.
- **[** and **]** move the reference line to the previous and next marker, from the selected marker or
  from the line.
- The page posts `{ type: 'frame-marker-removed', marker, removal }` with the marker as stored and a
  request number. The host answers every removal that has a request number with `{ type:
  'frame-marker-removal', removal, index }`: the index the marker had in `capture.json`, or `null` when
  none matched (an agent removed it first) or the posted marker is not an object, which leaves nothing to
  undo. When `capture.json` cannot be read or written (it is open in another program, or the folder is
  read-only), the answer also carries `failed` with the reason. The marker is still stored, so the page
  puts it back and shows "Could not remove marker at frame N (reason); it is still stored." with Undo
  disabled. An entry of `capture.json` that is not an object is not a marker and is not listed. Undo
  posts `{ type: 'frame-marker-restored', marker, index, restore }` with that index and a request number,
  so a marker comes back at its place in `capture.json` even after an agent removed another marker through
  MCP. The host answers every Undo that has a request number with `{ type: 'frame-marker-restore',
  restore, index }`: the index `restoreCaptureMarker` put the marker back at, or `null` when `capture.json`
  already holds it or the posted marker is not an object. Only then does the page show the marker again,
  at its place in the list, and select it. When `capture.json` cannot be read or written, the answer also
  carries `failed` with the reason: the marker stays removed, its removal goes back on top of the Undo
  history, and the page shows "Could not restore marker at frame N (reason); it is still removed." with
  Undo enabled while that removal is the one Undo brings back next, so Undo tries again once the file can
  be written. Opened without the extension host, the page puts the marker back at once. A new marker never
  takes the id of a marker whose removal or Undo waits for the answer, or of one that Undo can bring back.
  `removeCaptureMarker`
  removes the first stored marker whose `id`, `kind`, `instantMs` and `frameIndex` all equal the posted
  one, because ids restart in each correlator session. `restoreCaptureMarker` puts it back at that index
  (an index past the end, or one that is not a whole number of at least 0, appends), and refuses a marker
  that is already stored. Both write with `writeCaptureRecord`, keep the other fields of `capture.json`,
  and leave the file byte-identical when nothing matches. The Output line names each marker removed or
  restored, with its full JSON.
- Once every add, removal and Undo is answered, the page shows exactly the markers `capture.json` holds,
  each once. A marker `capture.json` does not hold is not shown and is in the Undo history at most once,
  and a failed Undo loses no marker.
- **LabVIEW Benchmark Actor: Remove Capture Markers…** takes the latest capture, or asks which capture when
  there are several. It lists every marker in a multi-select quick pick in time order (frame from 1, time,
  kind, label, index and id). The later marker of each exact twin pair (`isTwinMarker`) is already
  selected. The chosen markers are removed in one write; cancelling or choosing none writes nothing. If
  the capture's markers changed while the pick was open (an agent added or removed one), the picked
  indexes may name other markers, so nothing is removed and the error asks for the markers to be listed
  again.
- The MCP tool `remove_capture_marker` (`runId`, and exactly one of `id` or `markerIndex`) removes one
  marker and returns it, its index and the count left. An unknown id, an id that several markers have
  (the error names their indexes) or an index out of range is refused, and nothing is written.
- Any marker kind can be removed. Export Clip and `export_capture_clip` use the markers that are left.

## Verification

`node test/correlated-capture.mjs` (the page in JSDOM, with 200 seeded random sequences of
adds, removals and Undos while `capture.json` now and then cannot be written or read, the capture helpers
and the MCP tool), `node test/extension-activation.mjs` (the messages, the command and the Output lines), `node
test/mcp-server.mjs` (the tool list) and the local gate `frame-correlator-markers` ([[T-115]]). Ninety-three
mutants each fail a check: in the page, posting the drawn marker instead of the stored one on removal or
Undo, never removing the first stored marker, no Backspace or no Delete, Undo that appends or restores
the oldest removal first, Ctrl+Z only with a capital Z, Ctrl+Shift+Z or Ctrl+Alt+Z that undo, [ that
goes forward, ] that skips a marker, a list not in time order, a row or a pin that does not select or
that scrubs, a selection that sticks when the line moves, a removed marker that stays selected, an
Undo bar that stays, a new marker that takes the id of a marker in the Undo history or waiting for the
answer, Undo that posts the list's index or ignores the host's, a removal the host matched nothing for
that can be undone, Undo before a removal's answer, an Undo button enabled while waiting or never
enabled, a "Removed" toast while waiting, a removal answer nobody listens for and a removal without a
request number; for the answered Undo, a marker shown before the host answers, an Undo without a request
number, an answer nobody listens for or taken for another Undo, a failed Undo that shows the marker
anyway, drops its removal from the Undo history, cannot be tried again or is not shown, no "Restoring"
toast, an Undo button enabled while an Undo waits or for a removal that is not the next one, Ctrl+Z while
an Undo waits, a new marker that takes the id of a marker waiting to be restored, a restored marker not
selected or without its pin, a removal's failed answer that brings back a marker whose add failed, and a
removal that keeps an old message; in the host, ignoring or not routing a removal or a restore, dropping
the restore index, a removal not answered, answered without a request number or for a restore, an answer
without the index or the request number, an unmatched removal answered with index 0, an Undo not
answered, answered without a request number or for another message, an answer to it without `failed`,
the index or the request number, a restore index not passed on, a write failure answered without
`failed`, a marker that is its own twin, no twin
preselected, a quick pick in stored order, an empty or cancelled choice that writes or fails, never
asking for the capture, an unchecked cancel, and frames counted from 0; in the capture helpers,
matching a marker without its id, kind, instant or frame, a removal that writes when nothing matches,
restoring a marker twice, an unclamped or negative restore index, a shared or unknown id that is not
refused, an index at the end that is accepted, a stale pick list that removes (unchecked in the helper
or not passed by the host), and captures listed oldest first; in the MCP tool, accepting both an id
and an index, an empty id or an unknown argument, not routing the tool, dropping index 0, and
reporting the index as the count left.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-115]]

## CodeRef

src/captureMarkers.ts; src/extension.ts; src/mcp/benchmarkActorMcpServer.ts; src/mcp/runBenchmarkActorMcpServer.ts; experiments/mprr-capture-ring/frame-correlator.mjs; package.json; test/correlated-capture.mjs; test/extension-activation.mjs; test/mcp-server.mjs; experiments/mprr-capture-ring/frameCorrelatorMarkers.playwright.cjs; experiments/mprr-capture-ring/fixtures/frame-correlator-markers-playwright-receipt.json

## RTM Status

Proven
