# Command Reference (part 1 of 3)

> Every **LabVIEW Benchmark Actor** command contributed to the VS Code Command
> Palette, grouped by task. Aligns to **ISO/IEC/IEEE 26514:2022 §5** (reference
> information). This surface is kept **complete** by the `information-for-users-26514`
> gate, which fails closed if a contributed command is missing here.
> Command IDs are prefixed `labviewBenchmarkActor.`.


## Host and coordination bus

| Command | ID | What it does |
| --- | --- | --- |
| **Show Host Capabilities** | `showCapabilities` | Report what the actor sees on this host (local only). |
| **Poll Coordination Bus** | `pollBus` | Read recent messages from the `lbabus` coordination bus. |
| **Post Coordination Note** | `postNote` | Post an inter-actor note to the bus (communication only; never run data). |


## Benchmark capture and review

| Command | ID | What it does |
| --- | --- | --- |
| **Capture LabVIEW Launch** | `captureLaunch` | Record the operator-visible actor desktop while LabVIEW launches: Windows uses ffmpeg `gdigrab`; Ubuntu Xorg uses `x11grab`; Ubuntu Wayland keeps a persistent `gjs` client connected to GNOME Shell's native recorder, so LabVIEW opens on the visible desktop and operators can interact with it to introduce benchmark variations. Stop finalizes the Wayland video and extracts PNG evidence at exactly 12 FPS before assembly. Linux also records CPU/RAM plus `/proc/diskstats` throughput/utilization samples. **Requires `ffmpeg`**; Ubuntu Wayland requires `gjs`, while Xorg requires `xdpyinfo` from `x11-utils` (the maintained VM provisioner installs all of them). Set `labviewBenchmarkActor.labviewPath` only when the normal LabVIEW path is not correct. Stop from the status bar to assemble the evidence and open the correlator. |
| **Capture LabVIEW Launch (mprr, cross-platform VM)** | `captureLaunchMprr` | Benchmark a separate target VirtualBox VM through the mprr visual ring (SSH-trigger + VBox-VNC capture). Use this when the target LabVIEW desktop is not the current Windows or Ubuntu graphical session. Configure `mprrSshPort`/`mprrVncPort`/`mprrVncPassword`/`mprrIterations`. |
| **Capture Desktop** | `captureDesktop` | Record a standalone Windows desktop without locating or launching LabVIEW. Requires ffmpeg; `desktopCaptureIntervalSeconds` selects an integer frame interval from 1 through 120 seconds (default 60). The shared stop command finalizes `desktop-capture` evidence with the actual cadence and timestamps. |
| **Stop LabVIEW Capture** | `stopCapture` | Stop the active LabVIEW or desktop capture and assemble its record. A recorder that exits or stops sending frames during the capture is reported then, in a warning, the Output and `frameSource` in `capture-status.json`; it is not restarted, and Stop keeps the frames it sent. |
| **Export Clip Between Markers** | `exportClip` | Encode the latest capture's frames between two markers (default the latest two; an exact twin of a marker counts once) or two frame indices into an H.264 MP4 under that capture's `clips/` folder, at real time, with an optional `x,y,w,h` crop. Writes a receipt with the SHA-256; nothing leaves the machine. Requires ffmpeg (`ffmpegPath`). Captures record NVIDIA GPU samples when `nvidia-smi` is present: utilization, dedicated memory used and total, power and the card's temperature as the driver reports it; `gpuCueThresholdPct` (default 10) sets the utilization cue. |
| **Open Benchmark Frame Correlator** | `openFrameCorrelator` | Scrub a time cursor across the metric curves + the captured screenshot at each frame. A click or drag on the timeline, or the arrow keys, Home and End, move the reference line; a click never adds a marker. **Add marker** (or Enter in the label field, or M) adds one `user-marker` at the frame under the line, with the label typed (at most 80 characters; the field shows the characters left). The list under the timeline shows every marker in time order: click a row or a pin to go to it, **×**, Delete or Backspace to remove it, **Undo** or Ctrl+Z to put it back (the marker comes back once `capture.json` holds it again; when the file cannot be read or written, the page says so, the marker stays removed and **Undo** tries again), and **[** or **]** for the previous or next marker. A marker `capture.json` could not store leaves the timeline again, with its label back in the label field and a message saying why. While the label field has focus, every key types into it. Each NVIDIA GPU shows utilization, dedicated memory as "MiB of <total>" with its share, power, and the card's temperature in °C as its own curve; a value the GPU never reported, or that its driver would not sample, says so instead of a curve. |
| **Remove Capture Markers…** | `removeCaptureMarkers` | Remove markers from a capture on disk. Takes the latest capture, or asks which one when there are several. Lists every marker (frame, time, kind, label) in a multi-select list; the exact twins that 1.6.7 wrote are already selected. Removes the chosen markers in one write and names each one in the Output channel. Any marker kind can be removed. |
| **Open Benchmark Viewer** | `openViewer` | Open the time-cursor benchmark viewer on the shipped series. |
| **Open Benchmark Run** | `openBenchmarkRun` | Render one captured LabVIEW-launch run. |
| **Open Benchmark Trend** | `openBenchmarkTrend` | Render the multi-run launch trend. |


### DIAdem Reviewer Station

| Command | ID | What it does |
| --- | --- | --- |
| **Open Capture in DIAdem Reviewer Station** | `openCaptureInDIAdem` | Open the latest completed capture, or choose one when several exist, in the pinned station. A programmatic call may pass `"latest"` or a run ID to open it without the picker. |
| **Review Ecosystem Requirements in DIAdem** | `reviewEcosystemRequirementsInDIAdem` | Open a local or verified public requirements snapshot in the pinned station. |
| **Check Traces for Capture** | `checkTracesForCapture` | Check the saved DETT and NI I/O Trace files of the latest completed capture, or of one you choose, with the pinned station's read-only trace check. A programmatic call may pass `"latest"` or a run ID. |
| **File Findings from Run** | `fileFindingsFromRun` | Let the pinned station draft the findings of the latest completed capture, or of one you choose, pick which to file and where, and file each after its own preview and confirmation. Needs a run classification recorded at Start, a review of the run opened with **Open Capture in DIAdem Reviewer Station** (its station root is reused), and the machine SBOM. A programmatic call may pass `"latest"` or a run ID. |

The first two commands are hidden unless activation detects a supported 64-bit Windows DIAdem
registration. **Check Traces for Capture** shows on Windows and needs no DIAdem. Install Node.js
24 or newer on PATH, then reload the window after changing prerequisites. Detection reads
metadata only: it starts no DIAdem and checks no license. DIAdem and NI License Manager enforce
the holder's license.

Set `labviewBenchmarkActor.drsStationRoot` in User Settings to an absolute output folder
outside every capture. It must not be the captures folder itself, even before the first
capture completes. A running capture stays protected if the storage setting changes.
The extension also refuses copied or historical capture folders identified by their capture
files, including incomplete metadata/status-only, TDMS-summary-only and frame-only captures, and when an ancestor
of the proposed output folder holds those files. A capture's TDMS stream-series layout
or ownership markers also protect its boundary when its top-level summary is missing.
Ordinary station TDMS files do not identify a capture.
Unresolved directory links are refused even when their targets do not exist yet.
The capture is read-only; all station output stays on this machine. Neither command sends
capture data over the network. An open succeeds only on the station's exact one-line
confirmation; extra whitespace or output is refused.

The station puts the capture's NI traces on its time base from the run folder's `NITraces`
folder. For a Desktop Execution Trace Toolkit (DETT) trace it needs the `.det` and its `.txt`
export: after saving the `.det` there with its default name, choose **File » Export** (Ctrl+E)
in DETT and save the `.txt` next to it, keeping DETT's default time format `HH:mm:ss.fffffff`
(a 24-hour time of day). See NI's
[Saving or Exporting Trace Data](https://www.ni.com/docs/en-US/bundle/labview-desktop-execution-trace-toolkit/page/saving-or-exporting-trace-data.html).
A run refused for a missing pair says so, with this step as its fix.

When a capture stops on Windows, LBA creates the run's `NITraces` folder and shows **Save your
traces**, with **Copy NITraces path**, **Reveal in File Explorer**, **Show steps** and **Check
traces**. Show steps lists the save steps above, then saving the NI I/O Trace `.nitrace` and its
comma-delimited export (**File » Export**) in the same folder. It also lists a step for before
each capture: NI I/O Trace keeps only its most recent calls, so with capture stopped, open
**Tools » Options** in NI I/O Trace and raise **Call history depth** above the calls the capture
will make, or turn on logging to a file (see "Capture Options" in the NI I/O Trace help). Traces
are optional.

While the guide is open, LBA checks the saved traces with the pinned station's read-only trace
check once their files stop changing. **Open Capture in DIAdem Reviewer Station** runs the same
check first:

- A `fail` keeps DIAdem closed and shows each failing finding with its fix.
- A `warn` asks, showing each finding with its fix. Choose **Open anyway** to open the capture.
- A `pass`, or a run without traces, opens without asking.
- A check that cannot run asks the same way, with its cause.

The Output channel and the **Traces** status bar item show the verdict, the trace kinds found, their
counts and spans, and each finding with its fix; click the item to check again. They show no path
or trace content. A pinned station release without the trace check says "The pinned station cannot
check traces", and DIAdem opens the capture as before.

Set `labviewBenchmarkActor.requirementsSnapshot` to an absolute local file path, or leave
it empty for `ecosystem-requirements.json` from the latest public ecosystem release. Public
downloads are anonymous, limited to 16 MiB each, and checked against that release's
`SHA256SUMS` before being cached. The schema identifier must be `ecosystem-requirements@1`;
DRS validates the full snapshot. A failed download never falls back silently to stale data.
Cache publication never replaces an existing entry; a competing entry must match the checksum.
The two path settings are machine-scoped and are not workspace overrides.
On Windows, both must name a drive or UNC share; a path rooted only on the current drive is refused.

The published VSIX must carry the immutable DRS archive and its pin. The extension verifies
the archive before extracting it atomically into its global-storage `drs-packages` cache,
then verifies the complete installed tree immediately before every invocation, including the pinned
metadata detector. Requirements snapshot downloads finish before this verification.
Extra files, directories or links and changed cached files are refused, not repaired
silently. Remove only the affected content-addressed package from that cache
and reinstall the published VSIX when instructed; do not remove the station root or captures.
A development checkout without the published pin does not enable these commands.
`npm run watch` first compiles and stages the runtime assets, including the ZIP decoder,
before starting the TypeScript watcher.

---

Generated from [docs/information-for-users/command-reference.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/information-for-users/command-reference.md) on `develop`. Edit the source in the repository, not this page.

