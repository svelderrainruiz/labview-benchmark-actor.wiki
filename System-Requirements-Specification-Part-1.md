# labview-benchmark-actor — System Requirements Specification (part 1 of 2)

> Standards baseline: `repo-standards-review` v0.15.0. Requirements follow ISO/IEC/IEEE 29148 §5 (one
> `shall` per requirement, verifiable, traceable). The table has the sections of the `system` scope of
> `rsr/ecosystem-wiki-standard@8`. System requirement IDs are `LBA-SYS-REQ-NNN`. A row's CodeRef names the
> software requirements of the SRS ([[Software-Requirements-Specification]]) that it allocates to the extension.


## Document Control

- System of interest: the LabVIEW Benchmark Actor system. It is made of the VS Code extension, the host it
  captures on (its RAM and its drives), the ffmpeg process it drives, the run folders it writes, and the
  tools that read a capture: Measurement Data Viewer for a person; wei05 and npTDMS for tools and agents.
- Version: draft 1, written on 2026-12-02 for
  [labview-benchmark-actor-plugins/labview-benchmark-actor#3](https://github.com/labview-benchmark-actor-plugins/labview-benchmark-actor/issues/3), on top of `develop` at `cfbc761`.
- Owner: the operator.
- Status: Draft. Every row is `specified`. Tests prove the software requirements each row allocates. The
  operator's acceptance run on a release (capture storage on drive D:, review in Measurement Data Viewer
  0.6.0) has not happened yet.
- Location and publication: this file sits beside the SRS. The wiki generator
  (`.repo-standards-review/wiki_generate.py`) generates only the software and test scopes. Until it
  generates the system scope, the wiki publishes this file as one document page,
  `System-Requirements-Specification`, as `svelderrainruiz/ecosystem` does with its own SyRS.
- Coverage: this draft covers the chain from capture to review. The SRS still states some system-level
  obligations (VMs, hosts, the coordination bus, reviewers, sign-off).
  [labview-benchmark-actor-plugins/labview-benchmark-actor#6](https://github.com/labview-benchmark-actor-plugins/labview-benchmark-actor/issues/6) moves them here.


## System Purpose

- Record what a LabVIEW launch or a desktop workload shows on screen on a drive that the operator chooses,
  without slowing the host it measures.
- Let a person review a capture in Measurement Data Viewer, and let tools and agents read the same capture
  from TDMS in the wei05 layout.


## System Scope

- In scope:
  - Capture Desktop and Capture LabVIEW Launch on Windows and on Linux X11. GNOME Wayland recordings have no
    RAM ring and no TDMS.
  - The capture storage root and its checks; the RAM ring and its admission.
  - The run folder: the PNG frames, `frames.jsonl`, `ring.json`, `tdms/` and `tdms.json`.
  - The review of a capture's TDMS in Measurement Data Viewer 0.6.0, and its reading by wei05 `pull`.
- Out of scope:
  - The TDMS image layout itself. wei05 specifies it (`docs/formats/tdms-layout.md` in wei05); this system
    writes it.
  - Measurement Data Viewer itself, which Wovalab publishes. User Guide §3.3 pins the release that this
    system is checked against.
  - The ecosystem's requirements on TDMS readers, such as its first persona, which the ecosystem SyRS holds.
- External environment: a Windows or Linux host with ffmpeg and VS Code, and a capture storage root on a
  local or USB drive. For review, Measurement Data Viewer 0.6.0 with **Auto Update** off.


## Stakeholders and Operational Context

| Role | Need | Priority |
| --- | --- | --- |
| Operator | Capture to a drive he chooses, such as D:, without a slow drive slowing the capture or losing frames | M |
| Reviewer (a person) | Open a capture's frames in Measurement Data Viewer and see each frame's resolution | M |
| Tools and agents (wei05, npTDMS, Copilot reviewers, local personas) | Read the same frames from TDMS without a converter of their own | S |
| Maintainer | Every system requirement allocated to tested software requirements | M |


## Assumptions

- ffmpeg writes the capture's frames as a PNG stream to its standard output (`-f image2pipe -c:v png`).
- The free RAM that admission measures when a capture starts stays free for the capture. Other programs can
  take it later.


## Constraints

- Captured frames stay on the capturing host. A run result carries frame references, never image bytes
  ([[LBA-REQ-009]]).
- Frames reach RAM before the drive, in the mprr ring model ([[ADR-0005]], `experiments/mprr-ring/`).

---

Generated from [docs/requirements/syrs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/syrs.md) on `develop`. Edit the source in the repository, not this page.

