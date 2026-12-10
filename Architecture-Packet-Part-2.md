# labview-benchmark-actor — Architecture Description (part 2 of 8)

### 3.3 Actor / run-result view — addresses [[LBA-REQ-003]], [[LBA-REQ-009]], [[LBA-REQ-107]], [[LBA-REQ-108]], [[LBA-REQ-109]], [[LBA-REQ-110]], [[LBA-REQ-111]], [[LBA-REQ-112]], [[LBA-REQ-116]], [[LBA-REQ-117]], [[LBA-REQ-122]], [[LBA-REQ-123]], [[LBA-REQ-124]], [[LBA-REQ-125]], [[LBA-REQ-126]], [[LBA-REQ-127]], [[LBA-REQ-128]]
- The agentic actor drives a run and emits a **schema-versioned run result**:
  an ordered metric time-series and an ordered set of captured pictures, all on
  one run clock. This schema is the contract between actor and viewer.
- Captured pictures are stored **VM-locally** in mprr's ring buffer
  (long-packet), indexed via short-packet; the run result carries frame `ref`s
  into that local store, never image bytes ([[ADR-0005]], [[LBA-REQ-009]]).
- A desktop capture's frames are ordered by the number in `frame-<n>.png`, never by the file
  name, so the order holds after `frame-99999.png` (8,333.25 s at 12 fps), where ffmpeg goes on
  to `frame-100000.png` ([[LBA-REQ-107]]).
- Run folders live under `labviewBenchmarkActor.captureStorageRoot` (empty: the extension's global
  storage) in `captures/run-<uuid>/`. A capture checks that the root exists, is writable and has
  `captureMinFreeGiB` free before anything starts, and the correlator, clip export and MCP capture tools
  read the same folder ([[LBA-REQ-108]]).
- A desktop or LabVIEW-launch capture streams through RAM first: ffmpeg pipes PNG frames into one
  preallocated `captureRingMiB` ring (admitted only when twice its size is free), each frame gets a short
  packet with its time ([[LBA-REQ-117]]) and its arrival tick, and a drain writes the oldest frame to the run folder and releases its bytes
  only after the write. A frame that does not fit keeps its short packet in `frames.jsonl` but leaves a gap
  in the frame files, which assembly and clips skip at the real frame times, while the dual-packet receipt
  in `capture.json` counts it as a missing long payload; `frames.jsonl` receives
  each packet in frame order as soon as its frame is written or deferred (a bounded number wait in RAM);
  `ring.json` records the ring's peak use and drain rate. Stop waits for the recorder to close before it
  finishes the ring, and fails when ffmpeg ended with an error after Stop asked it to quit, or had to be
  killed, or when its output ended inside a frame ([[LBA-REQ-109]]).
- The ring hands each frame it has written to a TDMS sink (on by default, `captureTdms`). The sink keeps the
  first frame of each second, copies it once and posts it to a worker thread, which decodes the PNG to XRGB
  and appends it to `images-00001.tdms` and its `.tdms_index` in the wei05 layout, journaling each frame it
  has read back so that Stop can rebuild `index.json` if the worker dies before it writes it.
  At most two frames wait; a busy worker skips frames instead of holding ring space, and RAM admission keeps
  256 MiB for the worker. The TDMS series is what a human reviews in Measurement Data Viewer
  (`wovalab.tdms-viewer`); `tdms.json` records what was written and why TDMS stopped, if it did ([[LBA-REQ-110]]).
- Frames are separated into streams by PNG format (size, bit depth, colour type, interlace), read from the
  IHDR the splitter already walks. `frames.jsonl` announces each stream with a short header before its first
  packet; TDMS keeps one frame per second per stream in its own series, `tdms/stream-<n>-<W>x<H>/`, and every
  split starts with a metadata-only segment that sets the stream's number, size and pixel format on group
  `Images`, so a viewer knows each resolution before it reads an image ([[LBA-REQ-111]]).
- A LabVIEW-launch capture's rate is what the host ingests, up to `captureMaxFps` (default 12, at least 1, no
  upper limit): ffmpeg grabs at the maximum and passes through only the frames it grabbed, so the ring, the
  drive and TDMS never carry copies. `capture-meta.json` records the maximum and the Output channel reports
  the achieved rate from the frames' times ([[LBA-REQ-112]]).
- A frame source that stops or stalls is reported while the capture runs. A watch counts the frames the ring
  takes in and looks at the count once a second from the handover: no frame for longer than max(5 s, 10 frame
  periods) marks the source stalled, the next frame marks it running again, and a recorder that exits before
  Stop marks it stopped with its exit code or signal and the end of its stderr. Each stall and exit is one
  warning and an Output line, and `capture-status.json` carries an optional `frameSource` object (state,
  frames, `lastFrameAt`, reason, exit), rewritten at a tick only when it changed, never once per frame. The
  recorder is not restarted; Stop assembles the frames it sent. The GNOME Shell recorder's frames are only
  seen at Stop, so on Wayland only its exit is reported ([[LBA-REQ-116]]).
- TDMS that stops or stalls is in `capture-status.json` too, as an optional `tdms` object (state `writing`,
  `stalled` or `stopped`, the stop code, the reason, the frames written and the capture time of the last one).
  The sink passes the code it stopped with to the extension, which rewrites the capturing beacon at once.
  Frames TDMS could take but does not hand over while none has been committed for more than 20 s
  (`TDMS_STALL_MS`) mark it stalled, with an Output line, and its next commit marks it writing again. The
  ring tells the sink of each frame as it arrives, before its PNG is written, so a PNG write that never
  completes cannot hide a stall. Every capturing beacon, the frame-source rewrites included, reads TDMS as it
  is when written, in the same ordered write chain; a rewrite still queued or loading the builder when Stop
  starts is dropped, and no stall or writing-again line is told once Stop starts. The stop beacon reads TDMS
  after it finished, with the counts and last capture time reconciled with any recovered series, so it
  matches `tdms.json` ([[LBA-REQ-128]]).
- Each frame is timed when ffmpeg grabbed it from the screen, not when its PNG reached the extension, which
  is 0.35 to 0.9 s later at a 12 fps maximum. When its metadata filter has the `direct` option (ffmpeg 4.3 and
  later), ffmpeg runs in the run folder and lists each frame's wall-clock grab time in
  `frame-grab-times.txt` as the frame passes; a stamper gives ring frame k the listed frame k-1's time, and the
  ring puts it in the short packet, the stream header and the file's mtime, so TDMS, `capture.json` and clips
  follow it. The first grab time it cannot trust (not listed yet, not after the previous frame's, ahead of the
  clock or too old) times that frame and every later one by its arrival, so one capture never mixes the two
  clocks. `capture-meta.json` and `capture.json` record `frameClock` (`recorder`, `arrival` with the reason, or
  `recording` on GNOME Wayland). The stall watch still counts arrivals ([[LBA-REQ-117]]).
- The optional DETT-assisted mode is a separate, Windows-only workload capture. LabVIEW must first be ready so
  DETT can connect to its exact VI Server instance; DETT then starts before the workload/capture interval and
  stops after it. The trace therefore does not measure cold LabVIEW startup. The mode reads the VI Server port
  from the target installation's `LabVIEW.ini` before launch, proves process ownership afterwards, reads back
  the profile before Start, and saves one fixed-name `.det`/`.txt` pair under `NITraces` without overwrite. Its profile and process
  safeguards are Proposed in [[ADR-0098]]; the live DETT 26.3 UIA identifiers still need read-only inspection.
- With `labviewBenchmarkActor.ioTrace` also on, NI I/O Trace records the same workload interval ([[ADR-0099]]). A
  source-only helper VI calls only NI's I/O Trace VIs; the LabVIEW CLI `RunVI` operation runs it in the
  proven LabVIEW. Start Tracing logs to `iotrace.nitrace` with a begin marker before the interval, and an end
  marker, Stop Tracing and Close IO Trace follow it. `iotrace.csv` is exported from the reopened capture through
  UI Automation. The runner refuses an existing I/O Trace instance, another LabVIEW process or unexpected
  capture options, which it reads but never writes. Before either launch, including export, it also requires
  this run's explicit safe-start confirmation from the operator or separately authorized setup executor
  ([[LBA-REQ-127]], [[ADR-0099]]); it never launches to discover whether startup preferences are safe. Unexpected
  launch-time capture is reported as a failure, not as recording prevented by a later refusal.


### 3.4 Viewer view — addresses [[LBA-REQ-004]], [[LBA-REQ-005]]
- A single **selected-time** value is the source of truth. The draggable
  vertical cursor writes it; the chart and the picture panel below read it.
- Pictures are indexed by run-relative timestamp for O(log n) nearest-at-or-
  before resolution; the panel shows the indexed frame or an explicit
  "no frame" state.
- The viewer operates over the actor's **own** previous runs (local mprr
  store); there is no cross-VM comparison ([[LBA-REQ-010]], [[ADR-0006]]).


### 3.5 Coordination-transport view — addresses [[LBA-REQ-007]]
- **TCP** carries reliable, ordered coordination (claim / handoff / ack / done /
  progress / note) preserving the GitHub-Discussion collab semantics
  (check-before-publish, one owner per hotspot).
- **UDP** carries presence/liveness (and a coordination time reference); it is
  **not** used for run comparison, since runs are never compared across VMs
  ([[ADR-0006]]).
- Messages are schema-versioned with sender id, timestamp, and session id; a
  late joiner reconstructs session state from the TCP log.
- The bus carries **inter-actor communication only** (claim/handoff/ack/done/
  note); it never carries run data, run/frame metadata, or images — the entire
  mprr ring buffer stays VM-local ([[ADR-0005]], [[LBA-REQ-009]]).


### 3.6 Analysis view — addresses [[LBA-REQ-010]], [[LBA-REQ-011]], [[LBA-REQ-014]], [[LBA-REQ-015]], [[LBA-REQ-032]]
- Resource-usage correlation folds CPU/RAM/disk samples onto the benchmark frame
  timeline on a shared epoch-ms axis and, anchored on a trigger instant, computes
  a pre/post-trigger window (count, mean, min, max, delta) per metric — so a
  run's machine cost is readable against its own frames ([[LBA-REQ-011]]).
- Mesh-stress performance-signature calibration extracts a per-actor signature
  (the repetitive + outlier features of the 42-counter series across repeated
  runs), fits a stress-ladder calibration curve (rung → expected value + tolerance
  band, scored monotone/separable/repeatable), and inverse-reads an observed
  signature to an inferred stress level ([[LBA-REQ-032]]).
- Cross-plane comparison ingests the same mprr short-packet input on each plane
  (LINUX, WIN), stores a plane-local run, and compares a shared `benchmarkId`:
  the deterministic `seriesHash` MUST match across planes (substrate-independent
  correctness); the per-plane screenshot hash is a visual witness ([[LBA-REQ-014]]).
- A VI Analyzer run over the repo VIs is summarized into a deterministic,
  order-independent result (pass/fail/error counts + per-VI findings + a
  `resultHash`), making a static-analysis run a cross-plane-comparable benchmark
  ([[LBA-REQ-015]]).

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

