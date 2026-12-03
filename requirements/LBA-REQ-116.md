# LBA-REQ-116: A capture's frame source that stops or stalls is reported

## Status

Proven

## Area

Capture / agentic infrastructure (capture lifecycle, `capture-status.json`)

## Statement

The extension shall tell the user and record in `capture-status.json` when a capture's frame source stops or stops delivering frames, with the reason, the time of the last frame and the frame count.

## Rationale

An ffmpeg that exited during a capture was named only in the Output channel. The status bar
still said capturing, `capture-status.json` still said `capturing`, and an agent or a person waiting on
the capture learned it at Stop, if at all. A recorder that stays open but sends no frames said nothing
(#17, upstream [svelderrainruiz/labview-benchmark-actor#146](https://github.com/svelderrainruiz/labview-benchmark-actor/issues/146)).

## Acceptance Criteria

- The frame source is the recorder that feeds the capture: ffmpeg on the RAM-ring path (Windows
  `gdigrab`, Xorg `x11grab`, Capture Desktop) or the GNOME Shell recorder on Ubuntu Wayland. Frames are
  counted as the ring takes them in from ffmpeg's stdout. The GNOME Shell recorder writes a video that
  Stop extracts frames from ([[LBA-REQ-112]]), so no frame is seen while it runs: on Wayland only an exit is
  reported, and `frames`, `lastFrameAt` and `stallThresholdMs` stay null.
- A recorder that exits before Stop asks it to (any exit code or signal) stops the frame source. The
  Output channel says `capture frame source stopped: <recorder> exited with exit code N|signal S during
  the capture, after N frame(s), the last at <ISO time>; it is not restarted.`, followed by the last 10
  non-blank lines of its stderr. The user gets one warning that says the same and to Stop the capture to
  keep the frames taken so far. The GNOME Shell recorder's stderr is now kept for this as well.
- The recorder is not restarted. Stop assembles the frames it sent, and does not fail because it exited
  before Stop (this amends [[LBA-REQ-109]], whose other failures still fail Stop: an exit after Stop asked, a
  kill, a drive or ring failure, a cut-off last frame).
- On the ffmpeg ring path a watchdog looks at the frame count once a second (`FRAME_SOURCE_TICK_MS`),
  from the moment the capture is handed over until the recorder exits or Stop. No frame for longer than
  the threshold, the larger of 5 s (`FRAME_SOURCE_STALL_FLOOR_MS`) and 10 frame periods
  (`FRAME_SOURCE_STALL_PERIODS`, a period being 1 / `captureMaxFps` for a launch and
  `desktopCaptureIntervalSeconds` for Capture Desktop) rounded up to a millisecond, marks the source
  stalled: one warning and the Output line `capture frame source stalled: no frame for more than <s> s,
  after N frame(s), the last at <ISO time>` (or `, before any frame`). The time is measured from the last
  frame, or from the handover when no frame came. The capture goes on. The first frame after that marks
  the source running again, with the Output line `capture frame source running again: N frame(s), the
  last at <ISO time>` and no warning. Each stall warns once; a later stall warns again.
- `capture-status.json` gets an optional `frameSource` object, in the capturing beacons and in the
  final `stopped` or `failed` beacon; the top-level states do not change. Its fields are `state`
  (`running`, `stalled` or `stopped`), `frames` (the frame count, or null), `lastFrameAt` (ISO time of
  the last frame, or null), `stallThresholdMs` (or null), `stalls` (how many times it stalled),
  `reason` (null while running), `exitCode`, `signal` and `stderrTail` (null unless it exited) and
  `updatedAt`. The capturing beacon is rewritten at the handover, at each stall, resume and exit, and at a
  tick when the frame count changed: at most once a tick, never once per frame. The beacon of a start
  that failed has no `frameSource`.
- The watchdog timer is cleared when the recorder exits, at Stop and when the start fails, and no report
  follows Stop.

## Verification

`node test/frame-source-watch.mjs` (the watchdog on a fake clock and timer), `node
test/extension-activation.mjs` (fake ffmpeg and GNOME Shell recorders that stall, die and exit at Stop)
and the capture-status self-test in the gate `handoff-capture-status` ([[T-116]]). Thirty-seven mutants each
fail a check: ignoring the 5 s floor, nine frame periods instead of ten, a stall at exactly the threshold,
timing the stall from the creation or the handover instead of the last frame, a repeated stall warning, a
stall never cleared or cleared without a frame, a status written per frame or every tick, a frame count off
by one, `lastFrameAt` set to the handover, an exit reported twice or after Stop, a timer left running after
an exit, at Stop or after a failed start, eleven stderr lines, a signal reported as an exit code, no
warning, a beacon without `frameSource` (capturing, stopped, failed, or in the staged builder), frames not
counted, the exit not watched, the watch never started, an exit before Stop failing Stop, an exit at Stop
passing Stop, a Wayland recorder timed, a desktop capture timed at the maximum frame rate or a launch at
the desktop interval, the GNOME Shell recorder's stderr dropped, and the self-test accepting a wrong
state, a stall without a reason or a null `frameSource`.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-116]]

## CodeRef

src/frameSourceWatch.ts; src/extension.ts; src/captureRing.ts; experiments/handoff-beacon/captureStatus.mjs; experiments/handoff-beacon/captureStatus.selftest.mjs; package.json; test/frame-source-watch.mjs; test/extension-activation.mjs

## RTM Status

Proven
