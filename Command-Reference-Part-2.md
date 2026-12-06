# Command Reference (part 2 of 3)

### TDMS for Measurement Data Viewer

With `labviewBenchmarkActor.captureTdms` on (the default), the first frame of each second also goes from the
RAM ring into a TDMS series in the run folder, written by a background thread while the capture runs.

Frames are grouped into **streams**: all frames of one size and PNG format form one stream, numbered from 0 in
the order they first appear. A capture that changes resolution (a display mode change, another monitor) gets
a new stream; a size seen before goes back to its stream. Each stream has its own folder,
`tdms/stream-<n>-<width>x<height>/`, holding:

- `images-00001.tdms` and `images-00001.tdms_index`: a short header segment, then one channel per frame,
  `/'Images'/'Frame_<capture ms>'`, holding its pixels as 32-bit XRGB values. The header sets these
  properties on group `Images`, so a viewer knows the stream's resolution before it reads an image:
  `Stream`, `Width`, `Height`, `PixelFormat` (`XRGB U32 LE (0x00RRGGBB)`) and `SourceFormat` (for example
  `PNG 8-bit RGBA`). A split rolls over to `images-00002.tdms`, which starts with the same header, before it
  would pass 4 GiB.
- `index.json`: each frame's capture time, split, byte offset, width, height and SHA-256, in the layout
  wei05 reads.
- `index.journal.jsonl`, only while the stream is being written: a line per frame read back and per split
  closed. Stop replaces it with `index.json`.

Next to the stream folders:

- `tdms.json`: frames offered, selected, written and skipped (`framesSkippedBusy` while the background thread
  was busy, `framesSkippedBacklog` while PNG frames waited for the drive, `framesSkippedRam` to stay within
  TDMS's RAM), the bytes written, the slowest decode and write, each stream's folder, size, frames, splits,
  bytes, first and last capture time (`firstCaptureMs`, `lastCaptureMs`) and the first split its
  `index.json` lists (`firstSplitPath`), the folder and error of each stream whose `index.json` could not be
  written at Stop, or rebuilt after the background thread died (`unpublished`; its `index.journal.jsonl` stays
  there for a later rebuild), the folder and error of each stream whose last split failed to close at Stop
  (`closeFailures`; that split stays in its `index.json`, since its frames were read back), and why TDMS
  stopped, if it did.
- `frames.jsonl` (in the run folder) holds a stream header (`"record": "stream"` with the stream number,
  width, height, bit depth, colour type, interlace and first frame) just before the first frame of each
  stream, and `ring.json` counts each stream's frames.

To review a capture, install Measurement Data Viewer release 0.6.0 (`wovalab.tdms-viewer`) as the
User Guide §3.3 ([[User-Guide]]) says, with **Auto Update**
off, and open the split path that the Output channel prints for each stream after Stop Capture, one line per
stream with its number and size. That is `images-00001.tdms`, unless a rebuild after a failure left the first
split out. Its tree lists the header properties on group `Images` and one channel per
second of that stream.

TDMS frames are not compressed: a 5760x2160 frame takes about 50 MB, so an hour of capture can take about
180 GB on top of the PNG frames. TDMS needs 256 MiB of free RAM on top of the ring, and the capture refuses
to start without it. If the background thread falls behind, it skips frames, and `framesSkippedBusy` in
`tdms.json` counts them; the PNG capture never waits for it. While PNG frames wait for the drive, TDMS skips
frames and holds back its own writes until they catch up. Each TDMS frame is read back from the drive before
it counts. If the drive would go below
`labviewBenchmarkActor.captureMinFreeGiB`, or a frame cannot be converted, TDMS stops with a warning and the
PNG capture goes on; the Output line names the code it stopped with. `capture-status.json` holds TDMS in a
`tdms` object: `writing`, `stopped` with its code (`TDMS_START` when it could not start) and reason, or `stalled`
when frames keep arriving but none has been written for more than 20 s, until one is, even when a PNG frame
never finishes writing. Its `lastFrameAt` is when the last frame TDMS wrote was captured; after Stop it counts
frames recovered from a journal too ([[LBA-REQ-128]]).
Each frame's journal line is checked against that minimum again just before it is written. If the
background thread dies, Stop rebuilds each stream's `index.json` from its
`index.journal.jsonl`, keeping every frame that was read back and cutting off a frame it was still writing.
If the drive fails a read or a change during that rebuild, it stops and keeps every file for a later one. If
Stop cannot write a stream's `index.json`, the Output channel names the folder and keeps its journal there.
TDMS writes at most 32 streams in a capture; a 33rd resolution stops TDMS with a warning (`TDMS_STREAMS`)
and the PNG capture goes on. The `tdms` folder and each stream folder must be real folders: if a symbolic link
or junction is already at one of those names, TDMS stops at the first frame and writes nothing through it.
If the GPU series cannot be finished, Stop warns and still stops the capture. The Output channel's
`GPU series:` line names `queryFallback` when nvidia-smi rejected `temperature.gpu` and `memory.total` (its
"not a valid field to query" line or exit code 2): the capture then holds utilization, dedicated memory used
and power only, and `gpu.json` keeps nvidia-smi's reason. A timeout or other failure is only a failed sample.
Stop waits at most 120 s for the background thread and 120 s more to read or rebuild the streams and write
`tdms.json`; a thread that is still writing after that is left alone, and only the streams with an
`index.json` count. Until Stop has finished, Capture is refused with "The last LabVIEW capture is still
stopping" and a second Stop says the capture is already stopping. Turn
`captureTdms` off to record PNG frames only.


## Handoff Beacon (agent&#8596;human)

> When the agent asks you to perform a manual step in the reviewer VM (run a VI,
> activate LabVIEW, click Stop), it surfaces as a notification with **Mark step
> done** / **Skip** buttons; these commands do the same from the palette. Your
> answer is written as a machine-readable `op-done` beacon the agent awaits, so it
> resumes without re-asking ([[LBA-REQ-056]], [[ADR-0036]]).

| Command | ID | What it does |
| --- | --- | --- |
| **Mark Handoff Step Done** | `markStepDone` | Answer the agent's pending handoff request as done (writes the op-done beacon the agent awaits); prompts for an optional note. |
| **Skip Handoff Step** | `skipStep` | Decline the agent's pending handoff request (writes an op-done beacon with a `skipped` outcome). |
| **Render Reviewer Verdict** | `renderReviewerVerdict` | Record + Ed25519-sign your visual PASS / CHANGES / FAIL of the release candidate under review, using the enrolled reviewer key (`reviewerId` + `reviewerKeyPath`). Writes a signed reviewer verdict that gates the release. |


## Cross-plane and resource

| Command | ID | What it does |
| --- | --- | --- |
| **Open Cross-Plane Benchmark Trend** | `openCrossPlaneTrend` | Compare the launch trend across the WIN and LINUX planes. |
| **Open Benchmark Resource Profile** | `openResourceProfile` | Show the CPU/RAM/disk resource correlation for a run. |
| **Open Cross-Plane Resource Agreement** | `openCrossPlaneResource` | Show how the two planes agree on resource cost. |


## Mesh-stress analysis

| Command | ID | What it does |
| --- | --- | --- |
| **Open Mesh-Stress Calibration** | `openMeshCalibration` | Render the stress-ladder calibration curve + invariants + inverse-read. |
| **Open Concurrent Mesh Board** | `openMeshBoard` | Render a live board of N simultaneously-stressed actors and their inferred stress. |


## Agent instructions

| Command | ID | What it does |
| --- | --- | --- |
| **Write Agent Instructions** | `writeAgents` | Materialize the extension-embedded `AGENTS.md`. |
| **Show Agent Instructions** | `showAgents` | Open the embedded agent instructions read-only. |
| **Check Agent Instructions** | `checkAgents` | Verify the embedded `AGENTS.md` integrity manifest. |


## Provisioning

| Command | ID | What it does |
| --- | --- | --- |
| **Create Cleanroom Worker VM** | `createCleanroom` | Scaffold a cleanroom worker VM for delegated work. |
| **Bootstrap LabVIEW Authoring Lane (Windows)** | `bootstrapAuthoringLane` | Bootstrap the Windows LabVIEW authoring lane. |


## Release corroboration

| Command | ID | What it does |
| --- | --- | --- |
| **Run Corroboration Grid** | `runCorroborationGrid` | Run the multi-witness Actor Corroboration Grid end-to-end. |
| **Verify Release Provenance** | `verifyReleaseProvenance` | Verify the attestation chain before installing a release. |
| **Run Throughput-to-Disk Ladder** | `runThroughputLadder` | Run the C# `tpd` disk-throughput ladder and record a per-rung MBps receipt for best-effort cross-witness corroboration (no LabVIEW). |

---

Generated from [docs/information-for-users/command-reference.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/information-for-users/command-reference.md) on `develop`. Edit the source in the repository, not this page.

