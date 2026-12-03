# LBA-REQ-117: Each frame is timed when ffmpeg grabbed it

## Status

Proven

## Area

Actor / run-result (capture timing)

## Statement

The extension shall time each frame that ffmpeg records for a desktop or LabVIEW-launch capture by when ffmpeg grabbed it and, from the first grab time it cannot trust, by each frame's arrival for the rest of the capture, recording which clock it used and why.

## Rationale

A frame was timed when its PNG finished arriving on ffmpeg's stdout ([[LBA-REQ-109]] kept "every
frame's arrival time"). ffmpeg holds several frames between grabbing the screen and writing a PNG, and
encoding a large desktop as PNG is slow, so every frame, every marker and every frame-to-resource
alignment was late by the depth of that pipeline. The operator's 1.6.7 capture with a Desktop Execution
Trace Toolkit trace (Windows, gdigrab, two monitors, 12 fps maximum, 2,273 frames over 189.28 s) showed a
DETT event's redraw first in a frame 566.7 ms later at p50 (868.2 ms at p95, 903.9 ms at most), and a new
second on the taskbar clock 539.7 ms after the second boundary (630.3 ms at p95). A painted clock in the
offline Windows Sandbox put the arrival 685 ms after the screen at p50. gdigrab and x11grab already stamp
each frame with the wall clock when they grab it (`av_gettime()`, in microseconds), as the GPU series is
timed by its source's `timestamp` column, not by its arrival (#19).

## Acceptance Criteria

- Support: Capture Desktop and Capture LabVIEW Launch on Windows and Xorg run
  `<ffmpeg> -hide_banner -h filter=metadata` (`ffmpegMetadataFilterHelpText`, src/captureHost.ts) at the
  start, and list grab times only when it lists the metadata filter's `direct` option
  (`ffmpegFrameGrabTimesSupported`, src/capturePlatform.ts; ffmpeg 4.3 added it). Otherwise ffmpeg gets
  the arguments it had and every frame is timed by its arrival, for the reason `this ffmpeg cannot list
  the time it grabs each frame (its metadata filter has no direct option, which ffmpeg 4.3 added)`, or,
  when the probe printed nothing within its 5 s (a first start can take longer while a new binary is
  scanned), `ffmpeg did not say whether it can list the time it grabs each frame (-hide_banner -h
  filter=metadata printed nothing within 5 s)`.
- Arguments: with support, `ffmpegPipeCaptureArgsForPlatform` adds `-copyts -vf
  settb=1/1000000,metadata=mode=add:key=lba_frame:value=1,metadata=mode=print:key=lba_frame:direct=1:file=frame-grab-times.txt
  -enc_time_base 1/1000000` after the passthrough option and before `-f image2pipe`; without support the
  arguments are what they were, byte for byte. `-copyts` keeps the grabber's wall-clock timestamps, the
  filter prints each frame's timestamp as it passes, and `-enc_time_base` keeps two frames grabbed in the
  same 1/maximum slot from logging "non monotonically increasing dts". ffmpeg runs in the run folder, so
  `frame-grab-times.txt` (`FRAME_GRAB_TIMES_FILE`) lands there and the filter needs no path escaping; a
  configured `ffmpegPath` with a folder in it is already made absolute ([[LBA-REQ-112]]).
- The list: `FrameGrabTimesReader` (src/frameGrabTimes.ts) reads `frame-grab-times.txt` from where it
  stopped, keeps a partial last line for the next read, takes the `frame:N pts:P` lines and skips the
  others, ignores a line longer than 1 KiB, and keeps no entry for a frame already passed, so its memory
  stays bounded however long the capture. `P` is the grab time in integer microseconds; the printed
  `pts_time` has too few digits and is not read, and a `NOPTS` time is not a time.
- Trust: `FrameGrabStamper` times ring frame k (from 1) by the listed frame k-1's `P` / 1000 when, as the
  frame arrives, that time is listed, finite, later than the previous frame's time (gdigrab and x11grab read
  the wall clock in microseconds before each copy of the screen, so two frames never share one, and a time
  equal to the previous frame's is refused as `the frame's grab time equals the previous frame's`), at most
  50 ms (`FRAME_GRAB_MAX_AHEAD_MS`) after the wall clock and at most 60 s (`FRAME_GRAB_MAX_AGE_MS`) plus
  two frame periods before it (`frameGrabMaxAgeMs`; a period is 1 /
  `captureMaxFps` for a launch and `desktopCaptureIntervalSeconds` for Capture Desktop, whose encoder
  hands a frame back only when the next one is grabbed). The first frame that fails, or a list that cannot
  be read, times that frame and every later frame of the capture by its arrival, so a capture never mixes
  the two clocks, and the Output channel says once `frame times: from frame N on, each frame is timed by
  its arrival instead of by when ffmpeg grabbed it, because <reason> (LBA-REQ-117)`. The start's Output
  names the clock and the list, or the reason for arrival times.
- Ring: `CaptureRing`'s `frameTime` option gives each frame's time. `publish()` puts it in the frame's
  short packet as `epochMs` and in a new stream's header as `firstEpochMs`, so the file's mtime, the TDMS
  time ([[LBA-REQ-110]]), `capture.json` `tMs` and the rate achieved ([[LBA-REQ-112]]) follow it, while
  `timingTicks64` stays the arrival tick that orders the frames and times the drain ([[LBA-REQ-109]]). A
  `frameTime` that throws or gives a number that is not finite leaves that frame its arrival.
- Record: at Stop, after the ring has written every frame and before assembly, `capture-meta.json`, and
  through it `capture.json` `meta`, gets `frameClock`: `recorder` for grab times; `arrival` with
  `frameClockReason` and, after a fallback, the first such frame as `frameClockFallbackFrame`; or
  `recording` on GNOME Wayland, whose frames Stop already times by the recording's own timestamps after
  the start ([[LBA-REQ-112]]). `frame-grab-times.txt` stays in the run folder as evidence.
- Unchanged: the GNOME Wayland path, resource and GPU sample times, the local-model capture loop, whose
  ffmpeg writes its frames itself, and the frame-source watchdog of [[LBA-REQ-116]], which still counts
  frames as they arrive.

## Verification

`node test/frame-grab-times.mjs` (the reader on 16-byte reads, and the stamper on a fake
clock), `node test/capture-platform.mjs` (the arguments and the support check) and `node
test/extension-activation.mjs` (the ring's `frameTime`, and a fake ffmpeg that lists grab times in its
working directory, lists none, lists one ahead of the clock, lists ones over a minute old for Capture
Desktop, cannot list them, or prints no help) ([[T-117]]). `experiments/mprr-capture-ring/frame-clock`
captured a painted clock for 20 s at a 12 fps maximum with a real gdigrab (ffmpeg 8.1.2, 3050x1668) in the
offline Windows Sandbox, through the extension's compiled argument builder, ring and stamper: all 239
frames were timed by their grab and decoded, frame time − painted time had a p50 of −8.2 ms and a p95 of
its absolute value of 25.2 ms (−29.1 to 14.8 ms), against an arrival lag of 830 ms at p50 (610.2 to 952.7
ms) in the same run, each mtime was its frame time, and ffmpeg logged no "non monotonically increasing
dts" (9 times in 10 s without `-enc_time_base`) and quit with exit 0 at Stop. Sixty-nine mutants each
fail a check: in the reader, a line matched other than from its start, a time with a fraction taken, a gap
in the list not seen, lines kept once passed, a closed list read, the end of the file never reached, the
offset never advanced, a line split between two reads lost, an overlong line's tail taken as a line, never
ended or kept whole, and the file left open; in the stamper, frame k timed by listed frame k, the time
read in seconds, a frame with no time taken, an equal time taken or said to be earlier, the order
unchecked, the previous time forgotten, no slack
ahead of the clock, 500 ms of it or a time exactly 50 ms ahead refused, the age unchecked, two minutes of
it, its option or its two frame periods ignored or a time exactly at the limit refused, a clock at zero,
the fallback not kept, the list left open after it or at close, a throwing Output handler let through,
the frame that falls back timed 0 and a state without its reason; in the arguments, any `direct` or one
on the first line only taken as support, grab times by default or without the passthrough option, no
`-copyts`, `direct=0`, a millisecond encoder or filter time base, the options after `-f image2pipe` and
the list under another name; the help of another filter asked or not read; in the ring, the option
dropped, the next frame's time asked, the header or the packet left at the arrival, and a time that is
not a number kept or a throw let through; and in the extension, support ignored or assumed, the help's
answer not kept, an ffmpeg that printed no help said to have no `direct` option or the reverse, ffmpeg
run outside the run folder, the ring not timed, the age without its frame periods, a silent fallback, no
start line for either clock, the clock not recorded, the list left open at Stop, Wayland recorded as
arrival, arrival without its reason, grab times recorded as arrival and a fallback without its frame.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-117]]

## CodeRef

src/frameGrabTimes.ts; src/capturePlatform.ts; src/captureHost.ts; src/captureRing.ts; src/extension.ts; src/captureAssemble.ts; package.json; test/frame-grab-times.mjs; test/capture-platform.mjs; test/extension-activation.mjs; experiments/mprr-capture-ring/frame-clock/frame-clock-probe.mjs; experiments/mprr-capture-ring/frame-clock/clock.cs; experiments/mprr-capture-ring/frame-clock/Invoke-FrameClockProbe.ps1; experiments/dett-timing/crosscheck.mjs; experiments/dett-timing/selftest.mjs

## RTM Status

Proven
