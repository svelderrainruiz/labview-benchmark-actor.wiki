# LBA-REQ-109: Captures stream through a RAM ring before the drive

## Status

Proven

## Area

Actor / run-result (capture storage)

## Statement

The extension shall stream every desktop and LabVIEW-launch capture through a fixed-size RAM ring before its frames reach the capture storage root, keeping every frame's time ([[LBA-REQ-117]]) even when the drive falls behind.

## Rationale

Allocated from LBA-SYS-REQ-003 and LBA-SYS-REQ-004 of the SyRS ([[System-Requirements-Specification]]).
ffmpeg wrote each frame straight to the drive, so a drive that stalls (a USB drive at `D:`,
antivirus, a full write cache) stalled ffmpeg and the frame times with it. The mprr design ([[ADR-0005]],
`experiments/mprr-ring`) puts frames in RAM first: one ring of long packets holds the bytes, and a short
packet per frame holds its index and time, so timing survives even when bytes cannot. This is #3 slice 2;
slice 3 drains the same ring into TDMS. The mprr contract pinned by [[ADR-0086]] governs the `capture.json`
record and its dual-packet receipt; its ring constants and 24-byte binary short packet belong to mprr's
timing ring, not to this one, which `captureRingMiB` and the RAM check size and whose short packets are
JSON lines.

## Acceptance Criteria

- Capture Desktop and Capture LabVIEW Launch (Windows and X11) run ffmpeg with
  `-f image2pipe -c:v png pipe:1` (`ffmpegPipeCaptureArgsForPlatform`, src/capturePlatform.ts), so frames
  arrive on its stdout; its stderr is read too, so it cannot fill and stall ffmpeg. The GNOME Wayland
  screencast path is unchanged.
- `labviewBenchmarkActor.captureRingMiB` (whole MiB, 16 through 8192, default 256) sizes one buffer,
  allocated and zero-filled when the capture starts. After the storage check of [[LBA-REQ-108]] and before
  LabVIEW or any process starts, the capture is refused with both numbers when `os.freemem()` is less than
  twice the ring (the ring plus the same again as headroom), or when the setting is out of range; no run
  folder is created and no process starts.
- `PngStreamSplitter` cuts the stream into frames by walking PNG chunk lengths to `IEND`, whatever the
  read sizes, so an `IEND` inside another chunk's data does not end a frame. A stream that stops being PNG
  (a bad signature or chunk length) stops the ring taking frames: the whole frames before the bad bytes,
  even in the same read, are kept and written, and stop fails with the number of frames taken.
- Each frame is copied once into the ring and gets a short packet: `frameIndex`, `file`
  (`frame-%05d.png`), `timingTicks64` (100 ns ticks of a monotonic clock at the arrival of the frame's
  last byte, which orders the frames and times the drain) and `epochMs` (the frame's time: when ffmpeg
  grabbed it, per [[LBA-REQ-117]], or else its arrival on that clock, anchored to the wall clock at start). A
  stream's header carries its first frame's time as `firstEpochMs`.
- A drain writes the oldest frame from the ring (a view; one more copy only when the frame wraps the end
  of the ring) to `<file>.tmp`, sets its mtime to `epochMs` and renames it, so frame assembly reads each
  frame's time from its file. The frame's ring bytes are released only after that write succeeds. A wrap copy that
  finds no RAM fails the drain like a failed write: it is reported once, and Stop says why and how many frames
  held in RAM were not written.
- A frame that does not fit in the free part of the ring is deferred: its bytes are dropped, its short
  packet stays in `frames.jsonl` with `"file": null, "deferred": "ring-full"`, and numbering goes on, so
  the gap is ordered by [[LBA-REQ-107]]. Assembly keeps every frame after the gap at its time, and a
  clip across the gap shows the frame before it until the next frame's time.
- `capture.json` still lists one frame per PNG, with `index` its position, but its dual-packet receipt
  (`dualPacket`) covers every short packet in `frames.jsonl`, in frame order: a frame whose packet has
  `"file": null` is a `missing-long-payload`, so the receipt says `authoritative: false` and
  `degraded-long-deferred` instead of claiming every frame arrived.
- Each short packet is appended to `frames.jsonl` in frame order as soon as its frame is written or
  deferred, so the file grows during the capture and RAM holds only the packets that wait behind a frame
  still being written. At most `captureMetadataBudget` packets (one per 4 KiB of ring, at least 16384)
  may wait, counting those in an append to `frames.jsonl` that has not completed; when the drive falls that far behind, the ring stops taking frames, the frames already in RAM
  are still written, and stop fails saying so.
- Stop asks the recorder to quit and waits for it to close, so every byte it wrote to its stdout is in the
  ring. A recorder still open after 4 s is killed, and after 4 s more killed with `SIGKILL`; one still open
  after that fails stop, after the frames already in the ring are written, saying the last frames may be
  missing. A recorder that Stop had to kill fails stop the same way, saying the frames it had not sent yet
  are missing. An ffmpeg that ends any other way but by quitting with exit code 0 when asked (a nonzero exit
  code or a signal after Stop asked) fails stop too, with its exit code or signal; for ffmpeg both
  failures give the last lines of its stderr. A recorder that exited before Stop was reported when it
  exited, and Stop assembles the frames it sent ([[LBA-REQ-116]]). When the ring fails too, stop names both causes. Output that
  ends inside a frame, with bytes after the last whole PNG when the recorder has closed, fails stop as well,
  naming those bytes and that frame's number, so a cut-off last frame is never assembled as a whole capture;
  a stream the ring has already refused names only that refusal.
- Stop then waits until the drain has written every frame in the ring, finishes `frames.jsonl` (one short
  packet per frame) and writes `ring.json` (schema `labview-benchmark-actor/capture-ring@1`, ring size, peak
  use, frames received, written, deferred and lost, bytes written, truncated tail bytes, drain MB/s and the
  slowest frame write). A drive write that fails is shown once while capturing, and stop fails with the
  number of frames written and the number left in RAM.

## Verification

`node test/extension-activation.mjs`, `node test/branch-coverage.mjs` and
`node experiments/mprr-capture-ring/verify-launch-capture.mjs` ([[T-109]]). Thirty-six mutants each fail a check: releasing
a frame's bytes before its write, not rolling back a deferred frame, not stamping the mtime, stopping
without waiting for the drain, not copying the wrapped part of a frame, skipping the RAM admission, not
finishing the ring at stop, leaving ffmpeg writing files, dropping the frames before a bad byte, letting a
bad stream stop the drain, writing `frames.jsonl` only at stop, dropping the metadata budget, not waiting
after a kill, never sending `SIGKILL`, stopping without waiting for the recorder to close, not counting an
append under way, ignoring ffmpeg's exit, dropping its stderr, letting a recorder that Stop killed pass,
reporting that kill as an exit in `recorderExitFailure` or in Stop, dropping a killed ffmpeg's stderr,
checking the GNOME Shell recorder's exit code, letting output that ends inside a frame pass, also reporting
a stream refused inside a frame as cut off, naming the frame before the cut one,
assembling only the frames before a gap, timing a clip by the frame rate instead of the frames' times, and,
in the dual-packet receipt, leaving out the frames without a PNG, reading none from `frames.jsonl`,
counting written frames or frame 0 from it, numbering by frame number instead of position, not sorting,
and counting a frame twice or as both written and missing.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-109]]

## CodeRef

src/captureRing.ts; src/capturePlatform.ts; src/extension.ts; package.json; test/extension-activation.mjs

## RTM Status

Proven
