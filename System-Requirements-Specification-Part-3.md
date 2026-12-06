# labview-benchmark-actor — System Requirements Specification (part 3 of 3)

| ID | Requirement | Rationale | Fit Criterion | Verification | Source | Priority | TestID | TestArtifact | CodeRef | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| LBA-SYS-REQ-013 | The LBA system shall optionally record an NI I/O Trace capture of the same workload interval beside the DETT trace on a supported Windows host. | DRS [[ADR-0014]] expects one `.nitrace` and its export beside the DETT pair, recorded in the same session, and the operator directs that I/O Trace becomes part of the capture alongside DETT. NI documents LabVIEW VIs for I/O Trace, its export only in the UI, one instance at a time, and a system-wide slowdown while it runs ([[ADR-0099]]). | With `labviewBenchmarkActor.ioTrace` and `dettTrace` enabled, the runner starts I/O Trace through NI's I/O Trace VIs in its launched LabVIEW before the workload/capture interval and stops it afterwards, and writes exactly one new `.nitrace` and one `.csv` export under `NITraces`. Every launch, including export, requires a run-scoped confirmation of separately authorized safe-start preparation ([[LBA-REQ-127]]); absent confirmation refuses before launch, not after startup can record. An existing I/O Trace instance, another LabVIEW process or an option mismatch refuses the run; unexpected launch-time capture, missing markers, a failed call or a partial export are explicit in the run status, and the run is marked as traced. Other capture modes and platforms remain unchanged. | T: [[T-125]] to [[T-127]] (planned; LabVIEW CLI, UIA and process probes stubbed in host-free tests). D: operator-approved real, safe workload on the laptop, verdict and counts only; no trace data or paths recorded. | grant G25 ([svelderrainruiz/ecosystem-ops#56](https://github.com/svelderrainruiz/ecosystem-ops/issues/56)); operator direction 2026-12-06 (I/O Trace part of the capture alongside DETT) | M | [[T-125]]; [[T-126]]; [[T-127]] | planned; [[ADR-0099]]; no live UIA identifiers yet | [[LBA-REQ-125]]; [[LBA-REQ-126]]; [[LBA-REQ-127]] | specified |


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
  - from 3.0.0 (proposed): `labviewBenchmarkActor.dettTrace`, the launched LabVIEW process identity and its
    `LabVIEW.ini`, and a workload argument vector with a finite timeout; `labviewBenchmarkActor.ioTrace`, the
    running-process list and NI I/O Trace's capture options, read back only.
- Outputs:
  - the run folder `captures/run-<uuid>/`: the PNG frames, `frames.jsonl`, `ring.json` and `tdms.json`, and
    one TDMS series per stream in `tdms/stream-<n>-<width>x<height>/` (`images-NNNNN.tdms`, its
    `.tdms_index` and `index.json`);
  - `gpu.json` and `gpu.jsonl` in the run folder: each GPU's utilization, dedicated memory used and total,
    power and temperature, and the fields that a GPU or its driver did not give;
  - Output-channel lines that name each stream's TDMS file to open;
  - from 3.0.0 (planned): the context key `labviewBenchmarkActor.diademAvailable`, and the station's output,
    only under the station root and outside every run folder.
  - from 3.0.0 (proposed): `NITraces\dett.det`, its `dett.txt` export, `NITraces\iotrace.nitrace` and its
    `iotrace.csv` export, and trace/workload statuses in the run metadata.
- External systems:
  - Measurement Data Viewer 0.6.0 (`wovalab.tdms-viewer`), whose `.vsix` SHA-256 User Guide §3.3 pins;
  - wei05 (its TDMS layout and `pull`) and npTDMS;
  - the ecosystem (`svelderrainruiz/ecosystem`), whose first persona reads TDMS in the wei05 layout.
  - from 3.0.0 (planned), the ecosystem's releases, which carry the public requirements snapshot;
  - the DIAdem Reviewer Station (labview-benchmark-actor-plugins/diadem-reviewer-station), one release of which
    the VSIX carries, pinned by version and SHA-256 in `drs-pin.json`;
  - DETT, installed on the holder's Windows machine and driven through documented UI Automation controls; LBA
    packages no NI software or licensed content.
  - NI I/O Trace, installed on the same machine and driven only through NI's I/O Trace VIs, run by the LabVIEW
    CLI `RunVI` operation, plus UI Automation of its Options, File » Open and File » Export.
  - DIAdem, 64-bit, installed and licensed by its holder. LBA only detects it.


## Quality and Life Cycle Requirements

- Safety: DETT tracing refuses an unknown process, locked desktop or unrecognized dialog; it does not send
  synthetic input or stop processes it did not start (LBA-SYS-REQ-012, [[LBA-REQ-124]]). I/O Trace recording also
  refuses an existing I/O Trace instance or another LabVIEW process, requires run-scoped safe-start
  confirmation before every launch, and never writes I/O Trace options (LBA-SYS-REQ-013, [[LBA-REQ-127]]).
- Security: captured frames can show anything on the screen, so they stay on the capturing host
  ([[LBA-REQ-009]]). The DIAdem Reviewer Station commands send no capture byte over the network
  (LBA-SYS-REQ-011), and DETT and I/O Trace files remain under the local run folder; MCP reports
  metadata/counts only (LBA-SYS-REQ-012, LBA-SYS-REQ-013, [[LBA-REQ-125]]).
- Reliability: a drive stall costs ring space, not frames (LBA-SYS-REQ-003), and TDMS gives way to the
  capture (LBA-SYS-REQ-005).
- Maintainability: every row except LBA-SYS-REQ-011 to LBA-SYS-REQ-013, whose software requirements
  [[LBA-REQ-118]] to [[LBA-REQ-127]] are Planned ([[ADR-0097]], [[ADR-0098]], [[ADR-0099]]), allocates to software requirements
  that tests verify (CodeRef, TestID).
- Supportability: the Output channel names each stream's TDMS file and the reason a capture or TDMS stopped.

---

Generated from [docs/requirements/syrs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/syrs.md) on `develop`. Edit the source in the repository, not this page.

