# labview-benchmark-actor — System Requirements Specification (part 3 of 3)

## External Interfaces

- Inputs:
  - ffmpeg's PNG stream on its standard output;
  - the output of one-shot `nvidia-smi --query-gpu` calls (the NVIDIA driver);
  - the settings `labviewBenchmarkActor.captureStorageRoot`, `captureMinFreeGiB`, `captureRingMiB`,
    `captureTdms` and `captureMaxFps`;
  - from 3.0.0 (planned): the 64-bit registration of the `DIAdem.ToCommand` ProgID and the DIAdem version it
    names; the settings `labviewBenchmarkActor.drsStationRoot` and `requirementsSnapshot`; and an
    `ecosystem-requirements@1` snapshot, either a local file or the `ecosystem-requirements.json` asset of the
    latest ecosystem release with its `SHA256SUMS`.
- Outputs:
  - the run folder `captures/run-<uuid>/`: the PNG frames, `frames.jsonl`, `ring.json` and `tdms.json`, and
    one TDMS series per stream in `tdms/stream-<n>-<width>x<height>/` (`images-NNNNN.tdms`, its
    `.tdms_index` and `index.json`);
  - `gpu.json` and `gpu.jsonl` in the run folder: each GPU's utilization, dedicated memory used and total,
    power and temperature, and the fields that a GPU or its driver did not give;
  - Output-channel lines that name each stream's TDMS file to open;
  - from 3.0.0 (planned): the context key `labviewBenchmarkActor.diademAvailable`, and the station's output,
    only under the station root and outside every run folder.
- External systems:
  - Measurement Data Viewer 0.6.0 (`wovalab.tdms-viewer`), whose `.vsix` SHA-256 User Guide §3.3 pins;
  - wei05 (its TDMS layout and `pull`) and npTDMS;
  - the ecosystem (`svelderrainruiz/ecosystem`), whose first persona reads TDMS in the wei05 layout.
  - from 3.0.0 (planned), the ecosystem's releases, which carry the public requirements snapshot;
  - the DIAdem Reviewer Station (labview-benchmark-actor-plugins/diadem-reviewer-station), one release of which
    the VSIX carries, pinned by version and SHA-256 in `drs-pin.json`;
  - DIAdem, 64-bit, installed and licensed by its holder. LBA only detects it.


## Quality and Life Cycle Requirements

- Safety: no requirement in this draft.
- Security: captured frames can show anything on the screen, so they stay on the capturing host
  ([[LBA-REQ-009]]). The DIAdem Reviewer Station commands send no capture byte over the network
  (LBA-SYS-REQ-011).
- Reliability: a drive stall costs ring space, not frames (LBA-SYS-REQ-003), and TDMS gives way to the
  capture (LBA-SYS-REQ-005).
- Maintainability: every row except LBA-SYS-REQ-011, whose software requirements [[LBA-REQ-118]] to [[LBA-REQ-121]] are
  Planned ([[ADR-0097]]), allocates to software requirements that tests verify (CodeRef, TestID).
- Supportability: the Output channel names each stream's TDMS file and the reason a capture or TDMS stopped.

---

Generated from [docs/requirements/syrs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/syrs.md) on `develop`. Edit the source in the repository, not this page.

