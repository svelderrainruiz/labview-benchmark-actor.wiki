# LBA-REQ-112: Captures take as many frames as the host ingests, up to a maximum frame rate

## Status

Proven

## Area

Actor / run-result (capture rate)

## Statement

The extension shall take as many frames of a LabVIEW-launch capture as the host ingests, up to the maximum frame rate set in `labviewBenchmarkActor.captureMaxFps`, and write no copy of a frame to reach that rate.

## Rationale

Allocated from LBA-SYS-REQ-009 of the SyRS ([[System-Requirements-Specification]]). Capture LabVIEW Launch asked ffmpeg
for exactly 12 fps. ffmpeg's image2pipe output is constant-rate by default, so when `gdigrab` or `x11grab`
delivered fewer frames, ffmpeg wrote copies to make up 12 fps. Those copies cost the RAM ring
([[LBA-REQ-109]]), the drive and TDMS ([[LBA-REQ-110]]) and carried no information. The operator asked that a
capture take what the host can ingest, up to a maximum that he can lower so the capture does not starve
the workload it measures (#8). A real `gdigrab` run in Windows Sandbox
(`test/fixtures/capture-fps/sandbox-fps-probe.json`) shows both effects: at a 30 fps maximum the
constant-rate default wrote 300 frames from 147 grabbed, while passthrough wrote 159 of the 160 grabbed
with no copy (15.85 fps achieved); fractional maximums of 12.5 and 1.3 were met at 12.50 and 1.30 fps.

## Acceptance Criteria

- `labviewBenchmarkActor.captureMaxFps` (number, default 12) accepts any finite number of at least 1
  (`MIN_CAPTURE_MAX_FPS`) with no upper limit, fractions included (operator steer on #8: "1 to max"). A
  maximum above what the host ingests lets the host set the rate; the ceiling of 30 fps
  (`MAX_CAPTURE_FPS`) belongs only to the #134 local-model loop's desktop rate. Any other value, including
  text, a boolean, a value below 1, NaN or infinity, makes Capture LabVIEW Launch fail with
  `labviewBenchmarkActor.captureMaxFps must be a number of frames per second of at least 1, such as 12, 12.5 or 1.3`
  before it makes a run folder or starts a process.
- On Windows and Xorg, ffmpeg grabs with `-framerate <maximum>` and writes only the frames that the grabber
  delivered: `-fps_mode passthrough` when `ffmpeg -version` names release 5.1 or later (with or without
  an `n` prefix, on any line), and `-vsync passthrough` for an older release or a version line without a
  release number. Capture Desktop takes the same option, and its rate stays one frame every
  `desktopCaptureIntervalSeconds`.
- On GNOME Wayland the recorder takes a whole frame rate, so it records at the maximum rounded up (13 for
  12.5, 2 for 1.3); its rate is a signed 32-bit integer, so a maximum past 2,147,483,647 asks the recorder
  for 2,147,483,647, while the selection below and the capture's metadata keep the configured maximum. A
  maximum past 2,147,483,647 selects nothing: the recorder records no faster than that, so Stop keeps every
  recorded frame; selecting at 1e308 would make `t*<maximum>` infinite after about 1.8 seconds and drop
  every later frame. GNOME records only when the screen changes, so a recording can be slower than the
  maximum or have gaps. Stop selects the recording's frames and never resamples them: it keeps the first
  frame in each 1/maximum slot of the recording's own timestamps, with the slots centred on multiples of
  1/maximum (`select` on `round(t*<maximum>)`, so a recording at the maximum keeps every frame even when
  its timestamps jitter), and writes them with the passthrough option, so no frame is a copy and a gap
  stays a gap. ffmpeg runs in the run folder and lists each frame it keeps in `wayland-frame-times.txt`,
  with its timestamp as an integer `pts` in microseconds (`settb=1/1000000`); Stop reads that list,
  removes it, and gives each frame, in number order, its listed time after the start. The time comes from
  `pts`, not the printed `pts_time`: ffmpeg 4.4 prints `pts_time` to six significant digits, so past 1,000
  seconds the times lose their milliseconds and past 10,000 seconds frames 83 ms apart can share one. A
  configured `labviewBenchmarkActor.ffmpegPath` with a folder in it (`./tools/ffmpeg`) is made absolute
  against the extension host's working directory when the capture starts, so it still names ffmpeg in the
  run folder; a bare name (`ffmpeg`) is left for `PATH`. A frame with no time (`NOPTS`), or a number of
  frames other than the number of times, fails the capture. Taking the frames with `fps=<maximum>`
  instead, as before PR #11,
  added copies whenever the recording was slower than the maximum, and timing them by position reported
  the maximum as the rate achieved.
  Centred slots keep at most one frame per slot, so a recording of T seconds gives at most T x maximum + 1
  frames, the same bound as slots that start at multiples of 1/maximum (`floor`). The last frame can come
  up to half a slot before its slot's centre, so over a short recording the rate achieved reads slightly
  above the maximum: 12.61 for 12.5 and 12.1 for 12 over 4 seconds of a 30 fps recording.
  In Windows Sandbox, a real ffmpeg (9.1, the gyan.dev essentials build) ran these arguments on 4-second
  synthetic recordings (`test/fixtures/capture-fps/wayland-probe.json`). Of a steady 30 fps recording it
  kept all 120 frames at a maximum of 60 or 30, 51 at 12.5 and 49 at 12. Of a 30 fps recording with no
  frame between 1 and 2 seconds, it kept all 89 at 60 and 39 at 12.5, with the gap kept (1.1 seconds).
  Of recordings at 12 and 13 fps whose timestamps are jittered by up to 6 ms, at a maximum equal to
  their rate, it kept every frame (48 of 48 and 52 of 52), where `floor` slots keep 43 and 41. ffprobe
  found those recordings 5.989 and 5.01 ms off their regular grid, so the jitter survived encoding
  (`-enc_time_base 1:90000`). Every
  kept frame was a distinct image with its own listed time, and the times matched the slot rule.
- `capture-meta.json` records the maximum as `framesPerSecond`, which `capture.json` keeps as `fps`. The
  Output channel names the maximum and the passthrough option when the capture starts, and when it stops
  the rate achieved, (frames - 1) * 1000 / (last `tMs` - first `tMs`) with two decimals ("rate unknown"
  below two frames or with no time between them), beside the maximum. The start message tells the
  operator the capture takes up to the maximum, as many frames as the computer takes in.

## Verification

`node test/capture-platform.mjs` and `node test/extension-activation.mjs` ([[T-112]]).
Fifty-eight mutants each fail a check: refusing a maximum of exactly 1, dropping the minimum, putting
back a ceiling of 30, reading a recorded launch maximum through the local-model loop's 30 fps limit or
the loop's rate without it, accepting only whole numbers, accepting infinity or NaN, a default other than
12, picking `-fps_mode` for 5.0 or `-vsync` for 6.x, ignoring an `n` prefix or a banner before the
version line, always using either option, dropping the option from the pipe, the extension skipping
the version probe or the validation, reading no version text, counting the rate over a zero interval or
over every frame instead of every interval, rounding GNOME's rate down or not validating it, asking the
recorder for a rate past its signed 32-bit range or capping it one too high, selecting Wayland frames
past the recorder's top, or not selecting at it, or bypassing the selection only where `t*<maximum>`
overflows, a fixed
`-framerate 12` or an unvalidated one, not recording the maximum, a GNOME recorder at the default rate,
taking Wayland frames at 12 or timing them by position, ordering them by name, running ffmpeg outside the
run folder, keeping the list of times, not comparing the number of frames with the number of times, a
fixed `-vsync` or no passthrough option in the Wayland step, resampling with `fps=<maximum>`, keeping
frames 1/maximum apart instead of one per slot, slots that are not centred, dropping the passthrough
option or the list of times from the extraction arguments, not validating its maximum, accepting a frame
with no time or reading only the first time, listing the times without `settb` or reading them as 90 kHz
ticks, counting a `-version` probe that timed out as not started or any failed probe as started, leaving
a configured relative `ffmpegPath` relative or making a bare one absolute, and leaving the maximum, the
option or the achieved rate out of the Output or the start message.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-112]]

## CodeRef

src/capturePlatform.ts; src/captureHost.ts; src/extension.ts; package.json; test/capture-platform.mjs; test/extension-activation.mjs; test/fixtures/capture-fps/wayland-probe.mjs

## RTM Status

Proven
