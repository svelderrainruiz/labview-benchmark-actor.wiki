# labview-benchmark-actor — System Requirements Specification (part 1 of 3)

> Standards baseline: `repo-standards-review` v0.15.0. Requirements follow ISO/IEC/IEEE 29148 §5 (one
> `shall` per requirement, verifiable, traceable). The table has the sections of the `system` scope of
> `rsr/ecosystem-wiki-standard@8`. System requirement IDs are `LBA-SYS-REQ-NNN`. A row's CodeRef names the
> software requirements of the SRS ([[Software-Requirements-Specification]]) that it allocates to the extension.


## Document Control

- System of interest: the LabVIEW Benchmark Actor system. It is made of the VS Code extension, the host it
  captures on (its RAM and its drives), the ffmpeg process it drives, the run folders it writes, and the
  tools that read a capture: Measurement Data Viewer for a person; wei05 and npTDMS for tools and agents.
  From 3.0.0 it also offers the DIAdem Reviewer Station to a DIAdem license holder (LBA-SYS-REQ-011).
- Version: draft 1, written on 2026-12-02 for
  [labview-benchmark-actor-plugins/labview-benchmark-actor#3](https://github.com/labview-benchmark-actor-plugins/labview-benchmark-actor/issues/3), on top of `develop` at `cfbc761`. On 2026-12-05
  LBA-SYS-REQ-011 was added for the operator's grant G25 ([svelderrainruiz/ecosystem-ops#56](https://github.com/svelderrainruiz/ecosystem-ops/issues/56)).
- Owner: the operator.
- Status: Draft. Every row is `specified`. Tests prove the software requirements that LBA-SYS-REQ-001 to
  LBA-SYS-REQ-010 allocate. The software requirements of LBA-SYS-REQ-011, [[LBA-REQ-118]] to [[LBA-REQ-121]], are
  Planned and not built ([[ADR-0097]], Proposed). LBA-SYS-REQ-012 and [[LBA-REQ-122]] to [[LBA-REQ-125]] are Proposed and
  not built ([[ADR-0098]]); ecosystem discussion #25 D16 approved the DETT profile for implementation only.
  LBA-SYS-REQ-013, [[LBA-REQ-126]] and [[LBA-REQ-127]] are Proposed and not built ([[ADR-0099]]).
- Location and publication: this file sits beside the SRS. The wiki generator
  (`.repo-standards-review/wiki_generate.py`) generates only the software and test scopes. Until it
  generates the system scope, the wiki publishes this file as one document page,
  `System-Requirements-Specification`, as `svelderrainruiz/ecosystem` does with its own SyRS.
- Coverage: this draft covers the chain from capture to review, and from 3.0.0 the entry to the DIAdem
  Reviewer Station for DIAdem license holders (G25). The SRS still states some system-level
  obligations (VMs, hosts, the coordination bus, reviewers, sign-off).
  [labview-benchmark-actor-plugins/labview-benchmark-actor#6](https://github.com/labview-benchmark-actor-plugins/labview-benchmark-actor/issues/6) moves them here.


## System Purpose

- Record what a LabVIEW launch or a desktop workload shows on screen on a drive that the operator chooses,
  without slowing the host it measures.
- Let a person review a capture in Measurement Data Viewer, and let tools and agents read the same capture
  from TDMS in the wei05 layout.
- From 3.0.0, let a DIAdem license holder review a capture, and the ecosystem's requirements snapshot, in the
  DIAdem Reviewer Station on their own machine (G25).


## System Scope

- In scope:
  - Capture Desktop and Capture LabVIEW Launch on Windows and on Linux X11. GNOME Wayland recordings have no
    RAM ring and no TDMS.
  - The capture storage root and its checks; the RAM ring and its admission.
  - The run folder: the PNG frames, `frames.jsonl`, `ring.json`, `tdms/` and `tdms.json`.
  - From 3.0.0 (proposed): optional Windows-only DETT recording around an opted-in LabVIEW workload after the
    launched LabVIEW process is ready; this does not measure cold startup.
  - From 3.0.0 (proposed): optional NI I/O Trace recording of the same workload interval beside DETT, through
    NI's I/O Trace VIs ([[ADR-0099]]).
  - The review of a capture's TDMS in Measurement Data Viewer 0.6.0, and its reading by wei05 `pull`.
  - From 3.0.0: the detection of a supported 64-bit DIAdem, the two DIAdem Reviewer Station commands, and the
    pinned station release and its check ([[ADR-0097]]).
- Out of scope:
  - The TDMS image layout itself. wei05 specifies it (`docs/formats/tdms-layout.md` in wei05); this system
    writes it.
  - Measurement Data Viewer itself, which Wovalab publishes. User Guide §3.3 pins the release that this
    system is checked against.
  - The ecosystem's requirements on TDMS readers, such as its first persona, which the ecosystem SyRS holds.
  - DIAdem and its license, which NI publishes and enforces, and the DIAdem Reviewer Station itself, which has
    its own repository, releases and requirements (DRS [[ADR-0016]], [[ADR-0017]]).
  - The building of the ecosystem's requirements snapshot, which the ecosystem SyRS holds (SYS-REQ-067 to
    SYS-REQ-070).
- External environment: a Windows or Linux host with ffmpeg and VS Code, and a capture storage root on a
  local or USB drive. DETT-assisted tracing additionally needs a supported DETT build and an interactive,
  unlocked Windows desktop; I/O Trace recording also needs NI I/O Trace with its LabVIEW VIs and the LabVIEW
  CLI of the launched LabVIEW. For review, Measurement Data Viewer 0.6.0 with **Auto Update** off. For the DIAdem
  Reviewer Station, a Windows host with a 64-bit DIAdem release that the pinned station supports, licensed by
  its holder.


## Stakeholders and Operational Context

| Role | Need | Priority |
| --- | --- | --- |
| Operator | Capture to a drive he chooses, such as D:, without a slow drive slowing the capture or losing frames | M |
| Reviewer (a person) | Open a capture's frames in Measurement Data Viewer and see each frame's resolution | M |
| Tools and agents (wei05, npTDMS, Copilot reviewers, local personas) | Read the same frames from TDMS without a converter of their own | S |
| Maintainer | Every system requirement allocated to tested software requirements | M |
| DIAdem license holder | Open a capture and the ecosystem's requirements in the DIAdem Reviewer Station on their own machine, and see nothing of it without a supported DIAdem | M |


## Assumptions

- ffmpeg writes the capture's frames as a PNG stream to its standard output (`-f image2pipe -c:v png`).
- The free RAM that admission measures when a capture starts stays free for the capture. Other programs can
  take it later.


## Constraints

- Captured frames stay on the capturing host. A run result carries frame references, never image bytes
  ([[LBA-REQ-009]]).
- Frames reach RAM before the drive, in the mprr ring model ([[ADR-0005]], `experiments/mprr-ring/`).
- No release gate needs DIAdem, and a DIAdem license holder's captures and the station's output stay on the
  holder's machine (ecosystem SYS-REQ-072, SYS-REQ-074).


## System Requirements


Verification methods: T (test), I (inspection), D (demonstration), A (analysis).

---

Generated from [docs/requirements/syrs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/syrs.md) on `develop`. Edit the source in the repository, not this page.

