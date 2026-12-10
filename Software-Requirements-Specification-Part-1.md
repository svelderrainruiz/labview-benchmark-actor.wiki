# labview-benchmark-actor — Software Requirements Specification (part 1 of 14)

> Standards baseline: `repo-standards-review` v0.15.0. Requirements follow
> ISO/IEC/IEEE 29148 §5 (requirement quality: verifiable, unambiguous,
> traceable). Requirement IDs are `LBA-REQ-NNN`; acceptance criteria are cited
> by position as `LBA-REQ-NNN.M`.


## Introduction

`labview-benchmark-actor` is a VS Code extension that extracts the hooking and
agentic infrastructure from `vi-history-suite` into a standalone, installable
package for **benchmarking**. It is installed on a **Codespace** or a **Vagrant
golden VM**, drives benchmark runs through its agentic infrastructure, and
presents results through a **time-cursor benchmark viewer**. Multiple Vagrant
VMs coordinate over a **TCP/UDP bus** rather than a GitHub Discussion.

Assumptions and constraints are marked as such; everything else is a normative
requirement. This is planning material — no implementation is claimed.

**System and software requirements:** this SRS holds the extension's software
requirements. What the system around the extension shall do (the host's RAM and
drives, ffmpeg, and the tools that read a capture) is in the
System Requirements Specification ([[System-Requirements-Specification]]). Its `LBA-SYS-REQ` rows name, in
their CodeRef, the `LBA-REQ` rows that they allocate; [[LBA-REQ-108]] to [[LBA-REQ-113]]
and [[LBA-REQ-118]] to [[LBA-REQ-121]] are allocated from it. Older rows that still state system-level obligations move
there under [labview-benchmark-actor-plugins/labview-benchmark-actor#6](https://github.com/labview-benchmark-actor-plugins/labview-benchmark-actor/issues/6).

**Absorbed model (self-owned):** captured pictures are stored via the **mprr**
ring-buffer model — its bounded-RAM dual-packet ring buffer (dual-packet policy
from mprr [[ADR-0024]]) and frozen TDMS-compatible `1.0` replay transport — inside each
VM cleanroom. This model is **absorbed in-repo as dependency-free mirrors** under
`experiments/mprr-ring/`; labview-benchmark-actor owns it and does not track the
external `svelderrainruiz/mprr` repository. The `mprr` name is retained for the local
model (see [[LBA-REQ-009]], [[ADR-0005]], [[ADR-0009]]).

The coordination bus carries **inter-actor communication only** (the
GitHub-Discussion replacement); run data never crosses it. Agents do not compare
runs across VMs — each reviews its own previous runs, and the operator
concentrates runs onto the host for an ollama comparison layer ([[LBA-REQ-010]],
[[ADR-0006]]).

---


## Requirements (governed register)


### Release 3.1.0 ID reservations (not requirement definitions)


Epic [#202](https://github.com/svelderrainruiz/labview-benchmark-actor/issues/202)
reserves these IDs for their owning feature PRs. Their normative statements
and RTM rows are not introduced by the partial collector slice. [[LBA-REQ-141]]
therefore follows the existing reservation range without renumbering it.


| Reserved ID | Owning issue | Area |
| --- | --- | --- |
| [[LBA-REQ-131]] | #204 | Preview, confirmation and identity |
| [[LBA-REQ-132]] | #204 | Fingerprint and deduplication |
| [[LBA-REQ-133]] | #204 | Public evidence safeguards |
| [[LBA-REQ-134]] | #205 | Findings drafts |
| LBA-REQ-135 | #206 | Pinned step catalogue |
| LBA-REQ-136 | #206 | Guided runner |
| LBA-REQ-137 | #207 | Manual capture and step markers |
| LBA-REQ-138 | #208 | Procedure reports and failed-step issues |
| LBA-REQ-139 | #209 | Actor-framework benchmarks |
| LBA-REQ-140 | #210 | Linux CE environment |


Per the `repo-standards-review` requirement directive (ISO/IEC/IEEE 29148:2018
§5.2.5 Singular), each requirement is a single-`shall` row with a measurable Fit
Criterion and a Verification method, validated by
`scripts/requirements_quality_check.py`. The `### LBA-REQ-NNN` sections below
elaborate acceptance detail. Rows are migrated into this governed register
progressively.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.

