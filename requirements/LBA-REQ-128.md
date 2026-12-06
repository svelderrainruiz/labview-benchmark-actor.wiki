# LBA-REQ-128: A capture's TDMS writer that stops or stalls is in capture-status.json

## Status

Proven

## Area

Capture / agentic infrastructure (capture lifecycle, `capture-status.json`)

## Statement

The extension shall record in `capture-status.json` when a capture's TDMS writer stops or commits no frame for longer than its stall threshold while frames still arrive, with the reason, the stop code, the frames written and the time of the last frame written.

## Rationale

TDMS is a copy for review and gives way to the PNG capture ([[LBA-REQ-110]]), so a TDMS stop
never stops the capture: it was named in one warning and an Output line, and its code reached only
`tdms.json` at Stop. An agent polling `capture-status.json` saw a healthy capture. A live capture showed
TDMS commits stalling while frames continued, with no stop event, so nothing at all said that TDMS had
stopped writing ([svelderrainruiz/labview-benchmark-actor#182](https://github.com/svelderrainruiz/labview-benchmark-actor/issues/182)).

## Acceptance Criteria

- `capture-status.json` gets an optional `tdms` object, in the capturing beacons and in the final
  `stopped` or `failed` beacon; the schema id (`capture-status@1`) and the top-level states do not
  change. Its fields are `state` (`writing`, `stalled` or `stopped`), `code` (the code TDMS stopped
  with, as in `tdms.json`, such as `TDMS_LOW_SPACE`, `TDMS_WRITE` or `TDMS_WORKER`; null unless
  stopped), `reason` (why it stopped or stalled; null while writing), `framesWritten` (TDMS frames
  committed), `lastFrameAt` (ISO capture time of the last frame committed, or null), `stallThresholdMs`
  and `updatedAt` (when the status was read). A capture with TDMS off, or on Wayland, has no `tdms`.
- The capturing beacon gets `tdms` (`writing`, 0 frames) as soon as the TDMS sink is created. A sink
  that cannot start is `stopped` with code `TDMS_START` and its error as the reason; its `updatedAt`, as
  a running sink's, is when each beacon read it.
- When TDMS stops during the capture, the sink passes its code to the extension, the Output line reads
  `TDMS: stopped (<code>): <reason>`, the warning is unchanged and the capturing beacon is rewritten
  with `tdms` `stopped`, the code and the reason.
- TDMS is `stalled` when a frame it could take (the first of a new second of its stream) has waited for
  a commit for longer than `stallThresholdMs`, and a later such frame is not handed to its worker (PNG
  backlog, a busy worker or its RAM). Frames are seen as they arrive, before their PNG file is written,
  so a PNG write that never completes does not hide a stall. The first frame of each second of a stream
  to arrive is awaited, with its arrival time, until it or a later frame of that second is offered, or a
  frame of that second is handed over; while the oldest awaited frame has waited for longer than the
  threshold, each later frame that arrives counts as not handed over. A frame of a second TDMS has already
  taken is not awaited: after a pause, the next such frame skipped for the backlog is no stall, and slow
  PNG writes of such frames do not restart the wait of a frame awaited behind them. A frame the ring
  defers because it is full is never offered, so it is not awaited: it counts as not handed over when it
  arrives, and the frame handed over after a pause that follows it is no stall. Only frames the ring holds
  to write are awaited, so the ring's capacity bounds them. A commit while a frame TDMS could take is
  still awaited, or handed over and not answered, does not end the wait: the stall is measured from the
  oldest awaited frame's arrival or from the last commit, whichever is later, not from the next frame to
  arrive. The wait ends only when no frame is awaited or in flight and none was skipped or deferred since
  the last commit. The
  threshold is 20 s (`TDMS_STALL_MS`): 20 periods of TDMS's one
  frame a second, twice the ten a frame source gets ([[LBA-REQ-116]]), since TDMS gives way on purpose and a
  large frame takes a while to decode and write. A stall is told once, with the Output line `TDMS:
  stalled: <reason>, after N frame(s)[, the last at <ISO time>]; the PNG capture goes on` and a rewrite
  of the capturing beacon; the next commit marks it `writing` again with the Output line `TDMS: writing
  again: N frame(s), the last at <ISO time>` and a rewrite. Frames that stop arriving are the frame
  source's stall ([[LBA-REQ-116]]), not TDMS's. The streams share one status: a commit on any stream ends a
  stall. Once Stop has started, neither is told: a commit then (a reply still on its way) still updates
  the status the stop beacon reads.
- Every capturing beacon, including the frame-source rewrites of [[LBA-REQ-116]], reads `tdms` when it is
  written, through the one ordered write chain, so a beacon never holds an older TDMS status than the one
  before it. No capturing beacon is written once Stop has started, or after a failed start: a rewrite
  still queued, or waiting for the beacon builder, when Stop starts is dropped.
- The `stopped` or `failed` beacon reads `tdms` after the sink has finished, so it holds what
  `tdms.json` holds: a stop at Stop (`TDMS_FINISH`, `TDMS_VERIFY`, `TDMS_SUMMARY`) is `stopped` with
  its code, and a stall that lasted until Stop stays `stalled`. Its `framesWritten` and `lastFrameAt`
  describe the series as Stop left them (`lastFrameAt` is `tdms.json` `lastCaptureMs`), so a frame
  recovered from a journal after the worker died counts. The beacon of a start that failed has no
  `tdms`, as it has no `frameSource`.
- The capture-status self-test validates `tdms`: a wrong state, count or time, a stop without a code or
  reason, a stall with a code, or a code or reason while writing is refused.

## Verification

`node test/capture-tdms.mjs` (the sink on a fake worker and clock, and the ring telling
frames as they arrive), `node test/extension-activation.mjs` (captures whose TDMS stops on a palette
frame, cannot start, stalls until Stop, stalls then writes again, commits during Stop, and stops just
before Stop), `node test/branch-coverage.mjs` and the capture-status self-test in the gate
`handoff-capture-status` ([[T-128]]).

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-128]]

## CodeRef

src/captureTdms.ts; src/captureRing.ts; src/extension.ts; experiments/handoff-beacon/captureStatus.mjs; experiments/handoff-beacon/captureStatus.selftest.mjs; test/capture-tdms.mjs; test/extension-activation.mjs; test/branch-coverage.mjs

## RTM Status

Proven
