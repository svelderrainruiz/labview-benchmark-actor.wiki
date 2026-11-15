# LBA-REQ-055: Handoff Beacon -- capture-status (human-in-the-loop signal)

## Governed requirement

- **Requirement:** The system shall emit a machine-readable capture-status beacon for each LabVIEW-launch capture (capturing -> stopped/failed), so a fail-closed gate proves the rich stop payload (wroteToDisk, peak write throughput + its frame, per-disk breakdown) is correctly derived and an agent can await a human-in-the-loop step.
- **Rationale:** The reviewer/agentic flow has human-in-the-loop steps (run a VI, then Stop the capture); without a signal the agent guesses or re-asks. A capture-status beacon makes the human's Stop an awaited, machine-observable event that also carries a pointer straight to the evidence.
- **Fit criterion:** `captureStatus.mjs` derives the lifecycle beacon. The extension records the current Windows seat with ffmpeg `gdigrab` or the current Ubuntu Xorg seat with `x11grab` at 12 FPS; Ubuntu resolves the full desktop dimensions with `xdpyinfo`, requires `DISPLAY`, samples `/proc` CPU/RAM and disk throughput/utilization, and labels the record `LINUX` / `ffmpeg-x11grab`.
- **Verification:** Run the capture-status self-test plus `node test/capture-platform.mjs`; gated by `handoff-capture-status` and `ubuntu-native-labview-capture`. Live Ubuntu review must retain real full-size non-blank launch frames before verdict.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0035]] -- the Handoff Beacon Protocol)
- Statement: The system shall emit a machine-readable capture-status beacon for each
  LabVIEW-launch capture (capturing -> stopped/failed), so a fail-closed gate proves the rich
  stop payload (wroteToDisk, peak write throughput + its frame, per-disk breakdown) is
  correctly derived and an agent can await a human-in-the-loop step.
- Rationale: The reviewer VM exists because some steps need a human -- run a VI, then click
  Stop. Those steps are invisible to the agent except through chat, so it guesses or re-asks.
  A capture-status beacon turns the human's Stop into an AWAITED, machine-observable event and
  carries a pointer straight to the evidence (the peak-write frame), so human assistance is
  leveraged efficiently. This is the first instance of the Handoff Beacon Protocol ([[ADR-0035]]).
- Acceptance Criteria:
  - `buildCaptureStatus` derives, from the capture's resource samples, `wroteToDisk` (a
    per-disk write rate above a threshold for a minimum number of samples), the peak write
    MB/s + the disk + the frame index where it peaked, and a per-physical-disk write/read peak
    breakdown; `buildCapturingStatus` / `buildFailedStatus` cover the other lifecycle states.
  - The extension writes `capture-status.json` into the run dir at capture START and STOP (or
    FAILED on assembly error), best-effort (never perturbing the capture).
  - `Capture LabVIEW Launch` records the current Windows graphical seat with ffmpeg `gdigrab`
    or the operator-visible Ubuntu desktop at 12 FPS. Xorg uses ffmpeg `x11grab` against the inherited
    active `DISPLAY`. Wayland keeps a persistent GJS/D-Bus client connected to GNOME Shell's native
    recorder, launches LabVIEW in the inherited visible session for operator interaction, finalizes the
    video on Stop, then extracts 12-FPS PNG frames before assembly. It resolves the LabVIEW 2026 Linux
    executable, samples CPU/RAM/disk activity from `/proc`, and labels the assembled record `LINUX` with
    source `ffmpeg-x11grab` or `gnome-shell-screencast`.
  - `reviewer-workstation/await-handoff.sh` runs the guest poll ONCE and blocks until the
    beacon resolves (stopped|failed) or a timeout, printing the resolved payload -- the one
    sanctioned poll in the agentic flow.
  - `validateCaptureStatus` fails closed on a wrong schema, an unknown state, or a stopped/
    failed beacon missing its payload.
  - On STOP the Frame Correlator opens on the beacon's peak-write frame (derived via
    `peakFrameIndexOf` / `readPeakFrameIndex`, clamped into range by `clampFrameIndex` and
    carried into the correlator model by `buildCorrelatorModel`), so the human + agent land on
    the evidence rather than scrubbing from frame 0.
- Change Guidance: The `experiments/handoff-beacon/` payload builder and `src/capturePlatform.ts`
  plus self-tests are gated by `handoff-capture-status` and `ubuntu-native-labview-capture` in
  `verify-local-gates` and mapped in the RTM; the builder is staged
  into `media/` and loaded by `src/extension.ts`. The protocol extends ([[ADR-0035]]) with an
  agent->human request beacon, a keyless-signed reviewer verdict beacon, and a bus post; each
  ships as its own governed slice. Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0035]]
- **Tests:** [[T-055]]
- **RTM statement:** The system shall emit a machine-readable capture-status beacon for each LabVIEW-launch capture (capturing -> stopped/failed), so a fail-closed gate proves the rich stop payload (wroteToDisk, peak write throughput + its frame, per-disk breakdown) is correctly derived and an agent can await a human-in-the-loop step.
- **Code references:**
  - [experiments/handoff-beacon/captureStatus.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/captureStatus.mjs)
  - [experiments/handoff-beacon/captureStatus.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/captureStatus.selftest.mjs)
  - [reviewer-workstation/await-handoff.sh](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/await-handoff.sh)
  - [reviewer-workstation/await-handoff.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/await-handoff.ps1)
  - [src/capturePlatform.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/capturePlatform.ts)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [test/capture-platform.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/capture-platform.mjs)
  - [test/extension-activation.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/test/extension-activation.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0035]] Handoff Beacon Protocol: captureStatus derives the lifecycle beacon. Native capture records the current Windows seat with ffmpeg gdigrab, Ubuntu Xorg with ffmpeg x11grab, or Ubuntu Wayland through a persistent GNOME Shell screencast client. Wayland launches LabVIEW in the inherited operator-visible session, allows deliberate interaction, and Stop finalizes the video then extracts 12-FPS PNG evidence before assembly. Linux samples /proc CPU/RAM/disk and labels LINUX with the actual source.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
