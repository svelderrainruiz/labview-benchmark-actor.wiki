# Command Reference (part 2 of 3)

### Where captures are stored

Every capture writes `captures\run-<uuid>\` under `labviewBenchmarkActor.captureStorageRoot`. Leave it
empty to keep captures in the extension's global storage (the folders listed under the local-model loop
below); set an absolute path such as `D:\lba-captures`, or `D:` for the root of drive D:, to record on
another drive. On Windows the path must name its drive or a share (`\\server\share\lba-captures`);
`\lba-captures` is refused because it would follow the current drive. The correlator, Export Clip Between
Markers and the MCP capture tools read the same folder; reload the window after changing it so the MCP
tools follow.

Before LabVIEW is located or any process starts (the mprr VM capture included), a capture checks the root
and refuses with the path and the numbers when:

- the configured folder does not exist (it is never created, so an unplugged drive is reported);
- it cannot be read, for example without permission (the message gives the error code, such as `EACCES`);
- it is a file, or a new file cannot be created in it;
- it has less free space than `labviewBenchmarkActor.captureMinFreeGiB` (default 50 GiB; `0` turns the
  space check off, including on a drive that cannot report its free space);
- the setting is not a path in quotes (for example `null`).

The Output channel logs the folder and its free space when a capture starts.

Each capture also records `labviewBenchmarkActor.runClassification` in its `capture.json` at Start and
logs it as `Run classification: <value>`. Set it in the workspace settings to `labview-icon-editor-test`,
`labview-icon-editor-benchmark`, `actor-framework-test` or `actor-framework-benchmark` for a workspace
whose findings may be filed as public GitHub issues. Only a workspace value counts: a value in User or folder settings is ignored and the capture records `none`.
The default `none` means not for filing. Changing the
setting later does not change a capture already recorded.

Each capture Start also rebuilds the machine SBOM, `%LOCALAPPDATA%\VITechnologies\ecosystem\sbom\machine.cdx.json`,
before anything is launched. List the absolute folders of this machine's icon editor and Actor Framework plugins
copies in `labviewBenchmarkActor.machineSbomCopies` (User settings; machine scope). LBA checks that VIPM is Pro
(`vipm --json about`), runs `vipm sbom <copy>\...\runner_dependencies.vipc --format cyclonedx --schema-version 1.5`
for each copy and combines the results into one CycloneDX 1.5 document. The SBOM never leaves the machine; a filed
issue carries only its SHA-256. The Output channel logs `Machine SBOM: sha256:<digest>`, or
`Machine SBOM: absent (<reason>)` when the list is empty, VIPM is not Pro or the VIPM CLI fails or times out. The
capture still starts, but issue filing is refused until a later Start writes a valid SBOM. Filing for a run also
requires that the file is still the one that run's Start wrote; after a later Start, file from the newer run.

Frames go through RAM before they reach that folder. ffmpeg streams each PNG frame into a ring of
`labviewBenchmarkActor.captureRingMiB` (default 256 MiB, 16 to 8192), and the extension writes frames from the
ring to `frame-<n>.png` while later ones keep arriving, so a drive that pauses uses ring space instead of
stopping the capture. Each frame file's modified time is the frame's time: when ffmpeg grabbed the frame from
the screen, or, with an ffmpeg older than 4.3 or a grab time that cannot be trusted, when the frame arrived
(`capture.json` `meta.frameClock` says which, `recorder` or `arrival`, and why). The capture refuses to
start when less than twice the ring is free in RAM; lower the setting or close other programs.

Three files in the run folder describe the ring and the frame times:

- `frames.jsonl`: one line per frame with its number, file, time (`epochMs`), arrival (`timingTicks64` in
  100 ns ticks) and size. A frame that arrived while the ring was full has `"file": null` and
  `"deferred": "ring-full"`: its time is kept, its picture is not, and there is no `frame-<n>.png` for its number.
  The capture and its clips skip that number: the frame before it stays on screen until the next frame's time.
  `capture.json` then reports the capture as not authoritative (`dualPacket.outcome` is
  `degraded-long-deferred`) and lists that frame as a `missing-long-payload`.
  The file grows while the capture runs: a frame's line is added as soon as the frame is on the drive (or
  deferred), in frame order.
- `ring.json`: the ring size, its peak use, frames received, written, deferred and lost, the drive's write
  rate (`drainMBps`) and the slowest frame write. If `framesDeferred` is above 0, raise `captureRingMiB` or
  use a faster drive.
- `frame-grab-times.txt`: ffmpeg's list of each frame's grab time (`frame:N pts:P`, `P` in microseconds of the
  wall clock, frame N being `frame-<N+1>.png`), which the frame times come from. It is kept as evidence.
  If the Output channel says `frame times: from frame N on, each frame is timed by its arrival`, the frames
  from N on are timed by their arrival instead, for the reason it gives.

If the drive stops accepting frames, a message says so while the capture runs, and stopping reports how
many frames reached the drive and how many were left in RAM. If the drive falls so far behind that the lines
waiting for `frames.jsonl` reach their limit (one per 4 KiB of ring, at least 16384, about 23 minutes at
12 fps), or ffmpeg sends something that is not a PNG frame, the capture stops taking frames, the frames
already in RAM are still written, and stopping reports how many frames were taken.

**Stop Capture** asks ffmpeg to quit and waits for it to close, so the last frames it sent are kept. If it
has not closed after 4 s it is killed, and stopping fails after saving the frames already received, because
the frames ffmpeg had not sent yet are missing; if it still has not closed after 12 s, stopping fails the
same way. If ffmpeg ends with an error (a nonzero exit code or a crash) instead of quitting when asked,
stopping also fails after saving its frames, and shows its exit code and the last lines it printed. If its
output ends partway through a frame, stopping fails after saving the frames before it and names the frame
that was cut off.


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

---

Generated from [docs/information-for-users/command-reference.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/information-for-users/command-reference.md) on `develop`. Edit the source in the repository, not this page.

