# labview-benchmark-actor — Software Requirements Specification

Related: [[Requirements-Traceability-Matrix]], [[Architecture-Packet]], [[Test-Plan]], [[Home]].

> Standards baseline: `repo-standards-review` v0.10.0. Requirements follow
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

**Absorbed model (self-owned):** captured pictures are stored via the **mprr**
ring-buffer model — its bounded-RAM dual-packet ring buffer (dual-packet policy
from mprr ADR-0024) and frozen TDMS-compatible `1.0` replay transport — inside each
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

Per the `repo-standards-review` requirement directive (ISO/IEC/IEEE 29148:2018
§5.2.5 Singular), each requirement is a single-`shall` row with a measurable Fit
Criterion and a Verification method, validated by
`scripts/requirements_quality_check.py`. The `### LBA-REQ-NNN` sections below
elaborate acceptance detail. Rows are migrated into this governed register
progressively.

Each requirement has its own note with its governed row, acceptance detail, and traceability (103 requirements):

- [[LBA-REQ-001]]: Standalone extraction of hooking and agentic infrastructure (Proven)
- [[LBA-REQ-002]]: Install on Codespace or Vagrant golden VM (Proven)
- [[LBA-REQ-003]]: Agentic infrastructure drives benchmark runs (Proven)
- [[LBA-REQ-004]]: Benchmark time-cursor (draggable vertical line) (Proven)
- [[LBA-REQ-005]]: Time-indexed picture shown below the benchmark (Proven)
- [[LBA-REQ-006]]: Multi-VM Vagrant benchmarking topology (Proven)
- [[LBA-REQ-007]]: TCP/UDP coordination bus (replaces GitHub Discussion) (Proven)
- [[LBA-REQ-008]]: Standards-baseline stamp and move-readiness (Proven)
- [[LBA-REQ-009]]: VM cleanroom image storage via the mprr ring buffer (Proven)
- [[LBA-REQ-010]]: Own-run review, host concentration, and the ollama comparison layer (Proven)
- [[LBA-REQ-011]]: CPU/RAM/disk usage correlation with a pre/post-trigger window (Proven)
- [[LBA-REQ-012]]: Version-pinned agent base instructions (Proven)
- [[LBA-REQ-013]]: Prioritized, addressable coordination messages (Superseded)
- [[LBA-REQ-014]]: Cross-plane benchmark comparison (Proven)
- [[LBA-REQ-015]]: VI Analyzer as a cross-plane benchmark (Proven)
- [[LBA-REQ-016]]: GitFlow branch governance (Proven)
- [[LBA-REQ-017]]: LabVIEW authoring-lane dependency manifest (Proven)
- [[LBA-REQ-018]]: Provider-delegated cleanroom AI uplift (Proven)
- [[LBA-REQ-019]]: MCP server agent tool surface (Proven)
- [[LBA-REQ-020]]: Bidirectional release sign-off (Proven)
- [[LBA-REQ-021]]: Test-to-requirement correspondence gate (Proven)
- [[LBA-REQ-022]]: Generated traceability matrix (Proven)
- [[LBA-REQ-023]]: Actor Corroboration Grid (multi-witness release corroboration) (Proven)
- [[LBA-REQ-024]]: Corroboration quorum + graded confidence (Proven)
- [[LBA-REQ-025]]: Corroboration provenance + attestation (Proven)
- [[LBA-REQ-026]]: Witness independence (Proven)
- [[LBA-REQ-027]]: Reviewer station + human sign-off (Proven)
- [[LBA-REQ-028]]: Mesh verdict beacon (Proven)
- [[LBA-REQ-029]]: MCP orchestration surface (Proven)
- [[LBA-REQ-030]]: Pull requests target develop (Proven)
- [[LBA-REQ-031]]: Transparency-log inclusion + verify-before-install (Proven)
- [[LBA-REQ-032]]: Mesh-stress performance-signature calibration (Proven)
- [[LBA-REQ-033]]: Personal golden-VM onboarding for the LabVIEW community (Proven)
- [[LBA-REQ-034]]: Governed 26514 information for users (Proven)
- [[LBA-REQ-035]]: Generated test report and configuration status accounting (Proven)
- [[LBA-REQ-036]]: Resolvable, invariant-complete release procedure (Proven)
- [[LBA-REQ-037]]: Continuous five-lens compliance self-audit (Proven)
- [[LBA-REQ-038]]: LabVIEW activation confirmation via a headless known-answer probe (Proven)
- [[LBA-REQ-039]]: Mesh-actor registration gated on activation (Proven)
- [[LBA-REQ-040]]: Distributed capacity-weighted parallel workload (Proven)
- [[LBA-REQ-041]]: Capability-aware distributed task routing (Proven)
- [[LBA-REQ-042]]: Cross-plane LabVIEW liveness (Proven)
- [[LBA-REQ-043]]: Cross-plane VI Analyzer determinism (Proven)
- [[LBA-REQ-044]]: Remotely automatable Ubuntu golden base and provisioner (Proven)
- [[LBA-REQ-045]]: Human-assisted VM bridge (Proven)
- [[LBA-REQ-046]]: VIPM functionally installs a community package (Proven)
- [[LBA-REQ-047]]: Live golden-VM status and idle-time analysis (Proven)
- [[LBA-REQ-048]]: Golden-VM Mass Compile benchmark (Proven)
- [[LBA-REQ-049]]: Golden-VM provisioner headless-LabVIEW readiness (Proven)
- [[LBA-REQ-050]]: Cross-plane benchmark grid (Proven)
- [[LBA-REQ-051]]: Icon-editor Packed Library build benchmark (Proven)
- [[LBA-REQ-052]]: g-cli launcher built from Rust + proven on host (Proven)
- [[LBA-REQ-053]]: Icon-editor LUnit test benchmark (Proven)
- [[LBA-REQ-054]]: Benchmark Observatory (suite-wide coverage + determinism map) (Proven)
- [[LBA-REQ-055]]: Handoff Beacon -- capture-status (human-in-the-loop signal) (Proven)
- [[LBA-REQ-056]]: Handoff Beacon -- agent->human request (human-step barrier) (Proven)
- [[LBA-REQ-057]]: Handoff Beacon -- reviewer visual verdict (signed human PASS/FAIL) (Proven)
- [[LBA-REQ-058]]: Handoff Beacon -- reviewer verdict bus announcement (Proven)
- [[LBA-REQ-059]]: Host<->VM-agent closed loop over the lbabus net TCP bus (Proven)
- [[LBA-REQ-060]]: Live-only net coordination -- the receive-log + net poll read side (Proven)
- [[LBA-REQ-061]]: Bus transport selection in the extension -- Discussion default, net opt-in (Proven)
- [[LBA-REQ-062]]: MCP coordination tools transport selection -- Discussion default, net opt-in (Proven)
- [[LBA-REQ-063]]: post-verdict.mjs transport selection -- Discussion default, net opt-in (Proven)
- [[LBA-REQ-064]]: Drop the release-CI GitHub-Discussion verdict announce (Proven)
- [[LBA-REQ-065]]: Flip the coordination default to net + graceful no-op when unconfigured (Proven)
- [[LBA-REQ-066]]: Collapse the coordination product surface to net-only (Proven)
- [[LBA-REQ-067]]: Remove the GitHub-Discussion transport from the lbabus CLI (Proven)
- [[LBA-REQ-068]]: Net-only live VM-agent drive (govern the released-CLI closed loop as a committed receipt) (Proven)
- [[LBA-REQ-069]]: Release-with-review drive (bind the net-staged candidate to the signed + announced verdict) (Proven)
- [[LBA-REQ-070]]: Composite release decision (bind the machine corroboration gate to the human visual gate over one net-staged candidate) (Proven)
- [[LBA-REQ-071]]: Enforce the composite release decision in the extension release workflow (Proven)
- [[LBA-REQ-072]]: Cross-plane launch-benchmark parity (identity is the spec, not the series) (Proven)
- [[LBA-REQ-073]]: Mesh-run cross-plane fulfillment (the North Star loop) (Proven)
- [[LBA-REQ-074]]: GitHub-native mesh-run dispatch transport (repository_dispatch) (Proven)
- [[LBA-REQ-075]]: The mesh coverage observatory (fold the mesh-run receipts into a coverage matrix) (Proven)
- [[LBA-REQ-076]]: The live fan-out contract (actor-tasking + receipt-collection) (Proven)
- [[LBA-REQ-077]]: The opt-in verified tier (enrolled-actor receipt attestations) (Proven)
- [[LBA-REQ-078]]: Transparency-log the mesh-actor attestations (public auditability) (Proven)
- [[LBA-REQ-079]]: The append-only consistency proof (the mesh transparency log only grows) (Proven)
- [[LBA-REQ-080]]: The composite mesh-run-attested decision (one verdict to trust a run) (Proven)
- [[LBA-REQ-081]]: Cross-plane VI Analyzer performance parity (the second benchmark family) (Proven)
- [[LBA-REQ-082]]: The benchmark-suite parity observatory (one view over the parity families) (Proven)
- [[LBA-REQ-083]]: The mesh carries a second benchmark family (VI Analyzer) (Proven)
- [[LBA-REQ-084]]: The stress-discounted cross-plane comparison (discount a result captured on a stressed actor) (Proven)
- [[LBA-REQ-085]]: The byte-reproducible extension package (the reviewed .vsix equals the shipped .vsix) (Proven)
- [[LBA-REQ-086]]: The cross-plane byte-reproducible extension package (a Windows build equals a Linux build) (Proven)
- [[LBA-REQ-087]]: Genuine cross-plane corroboration (a windows-latest + ubuntu-latest witness prove two planes agree) (Proven)
- [[LBA-REQ-088]]: Durable genuine cross-plane corroboration attestation (capture the live two-plane proof as a committed receipt) (Proven)
- [[LBA-REQ-089]]: Signed cross-plane corroboration (the enrolled human sign-off over the genuine crossPlane quorum) (Proven)
- [[LBA-REQ-090]]: Genuine cross-plane composite release decision (the fuller 1.0.0 re-seal) (Proven)
- [[LBA-REQ-091]]: Run-bound mesh ingestion (bind a live dispatch + the actors' returned receipts) (Proven)
- [[LBA-REQ-092]]: Run-bound cross-plane corroborate + compare (the ingested collection) (Proven)
- [[LBA-REQ-093]]: The Node-version-pinned reproducible package (reviewed Node equals shipped Node) (Proven)
- [[LBA-REQ-094]]: Extension-contributed compound human tasks (Proven)
- [[LBA-REQ-095]]: System-level SemVer, task chronology, and canonical distribution (Proven)
- [[LBA-REQ-096]]: Standards scorecard release-risk overlay (Proven)
- [[LBA-REQ-097]]: Experiment lifecycle and local continuous KPI (Proven)
- [[LBA-REQ-098]]: Signed autonomous actor protocol (Proven)
- [[LBA-REQ-099]]: Persistent lbabus autonomous actor service (Proven)
- [[LBA-REQ-100]]: Fail-closed autonomous N>=3 controller decision (Proven)
- [[LBA-REQ-101]]: Read-only active-capture MCP resources (Planned)
- [[LBA-REQ-102]]: Standalone Windows desktop capture (Planned)
- [[LBA-REQ-103]]: Obsidian-ready wiki generated from docs (Proven)

## Traceability (requirement → architecture view / test)

| Requirement | Architecture view | Test items |
| --- | --- | --- |
| [[LBA-REQ-001]] | Packaging / boundary | [[T-001]] |
| [[LBA-REQ-002]] | Deployment | [[T-002]] |
| [[LBA-REQ-003]] | Actor / run-result | [[T-003]] |
| [[LBA-REQ-004]] | Viewer (cursor) | [[T-004]] |
| [[LBA-REQ-005]] | Viewer (picture panel) | [[T-005]] |
| [[LBA-REQ-006]] | Multi-VM topology | [[T-006]] |
| [[LBA-REQ-007]] | Coordination transport | [[T-007]] |
| [[LBA-REQ-008]] | CM / move | [[T-008]] |
| [[LBA-REQ-009]] | Storage (mprr ring buffer) | [[T-009]] |
| [[LBA-REQ-010]] | Analysis (concentration + ollama) | [[T-010]] |
| [[LBA-REQ-011]] | Analysis (resource correlation) | [[T-011]] |
| [[LBA-REQ-012]] | Agentic infra (base instructions) | [[T-012]] |
| [[LBA-REQ-013]] | Agentic infra (coordination bus) | [[T-013]] |
| [[LBA-REQ-014]] | Analysis (cross-plane compare) | [[T-014]] |
| [[LBA-REQ-015]] | Analysis (VI Analyzer benchmark) | [[T-015]] |
| [[LBA-REQ-016]] | CM (GitFlow branch governance) | [[T-016]] |
| [[LBA-REQ-017]] | Authoring lane (dependency manifest) | [[T-017]] |
| [[LBA-REQ-018]] | Provider delegation (cleanroom AI uplift) | [[T-018]] |
| [[LBA-REQ-019]] | Agentic infra (MCP tool surface) | [[T-019]] |
| [[LBA-REQ-020]] | CM (bidirectional release sign-off) | [[T-020]] |
| [[LBA-REQ-021]] | Assurance (test-to-requirement correspondence) | [[T-021]] |
| [[LBA-REQ-022]] | Assurance (generated traceability matrix) | [[T-022]] |
| [[LBA-REQ-023]] | Corroboration grid (multi-witness release) | [[T-023]] |
| [[LBA-REQ-024]] | Corroboration grid (quorum + confidence) | [[T-024]] |
| [[LBA-REQ-025]] | Corroboration grid (provenance + attestation) | [[T-025]] |
| [[LBA-REQ-026]] | Corroboration grid (witness independence) | [[T-026]] |
| [[LBA-REQ-027]] | Corroboration grid (reviewer + sign-off) | [[T-027]] |
| [[LBA-REQ-028]] | Corroboration grid (mesh verdict beacon) | [[T-028]] |
| [[LBA-REQ-029]] | Agentic infra (MCP grid surface) | [[T-029]] |
| [[LBA-REQ-030]] | CM (PRs target develop) | [[T-030]] |
| [[LBA-REQ-031]] | Corroboration grid (transparency log + verify-before-install) | [[T-031]] |
| [[LBA-REQ-032]] | Analysis (mesh-stress signature) | [[T-032]] |
| [[LBA-REQ-033]] | Deployment (personal golden-VM onboarding) | [[T-033]] |
| [[LBA-REQ-034]] | CM / assurance (26514 information for users) | [[T-034]] |
| [[LBA-REQ-035]] | Assurance (generated test report + status accounting) | [[T-035]] |
| [[LBA-REQ-036]] | CM (release procedure) | [[T-036]] |
| [[LBA-REQ-037]] | Assurance (continuous compliance self-audit) | [[T-037]] |
| [[LBA-REQ-038]] | Deployment (LabVIEW activation confirmation) | [[T-038]] |
| [[LBA-REQ-039]] | Deployment (mesh-actor registration) | [[T-039]] |
| [[LBA-REQ-040]] | Deployment (distributed parallel workload) | [[T-040]] |
| [[LBA-REQ-041]] | Deployment (capability-aware routing) | [[T-041]] |
| [[LBA-REQ-042]] | Deployment (cross-plane LabVIEW liveness) | [[T-042]] |
| [[LBA-REQ-043]] | Deployment (cross-plane VI Analyzer determinism) | [[T-043]] |
| [[LBA-REQ-044]] | Deployment (provisioner installs LabVIEW + VIPM) | [[T-044]] |
| [[LBA-REQ-045]] | Deployment (human-assisted VM bridge) | [[T-045]] |
| [[LBA-REQ-046]] | Deployment (VIPM functionally installs a community package) | [[T-046]] |
| [[LBA-REQ-047]] | Deployment (live VM status + idle-time analysis) | [[T-047]] |
| [[LBA-REQ-048]] | Deployment (golden-VM Mass Compile benchmark) | [[T-048]] |
| [[LBA-REQ-049]] | Deployment (provisioner headless-LabVIEW readiness) | [[T-049]] |
| [[LBA-REQ-050]] | Deployment (cross-plane benchmark grid) | [[T-050]] |
| [[LBA-REQ-051]] | Deployment (icon-editor Packed Library build) | [[T-051]] |
| [[LBA-REQ-052]] | Deployment (g-cli launcher built from Rust) | [[T-052]] |
| [[LBA-REQ-053]] | Deployment (icon-editor LUnit test) | [[T-053]] |
| [[LBA-REQ-054]] | Deployment (benchmark observatory) | [[T-054]] |
| [[LBA-REQ-055]] | Deployment (handoff beacon) | [[T-055]] |
| [[LBA-REQ-056]] | Deployment (handoff beacon -- agent->human request) | [[T-056]] |
| [[LBA-REQ-057]] | Deployment (handoff beacon -- reviewer visual verdict) | [[T-057]] |
| [[LBA-REQ-058]] | Deployment (handoff beacon -- reviewer verdict bus announcement) | [[T-058]] |
| [[LBA-REQ-059]] | Deployment (host<->VM-agent closed loop over TCP) | [[T-059]] |
| [[LBA-REQ-060]] | Deployment (live-only net coordination read side) | [[T-060]] |
| [[LBA-REQ-061]] | Deployment (extension bus transport selection) | [[T-061]] |
| [[LBA-REQ-062]] | Deployment (MCP tools transport selection) | [[T-062]] |
| [[LBA-REQ-063]] | Deployment (post-verdict transport selection) | [[T-063]] |
| [[LBA-REQ-064]] | Deployment (drop release-CI Discussion announce) | [[T-064]] |
| [[LBA-REQ-065]] | Deployment (flip coordination default to net + graceful no-op) | [[T-065]] |
| [[LBA-REQ-066]] | Deployment (collapse coordination product to net-only) | [[T-066]] |
| [[LBA-REQ-067]] | Deployment (remove CLI Discussion transport) | [[T-067]] |
| [[LBA-REQ-068]] | Deployment (net-only live VM-agent drive) | [[T-068]] |
| [[LBA-REQ-069]] | Deployment (release-with-review drive) | [[T-069]] |
| [[LBA-REQ-070]] | Deployment (composite release decision) | [[T-070]] |
| [[LBA-REQ-071]] | Deployment (enforce composite release decision) | [[T-071]] |
| [[LBA-REQ-072]] | Deployment (cross-plane launch benchmark parity) | [[T-072]] |
| [[LBA-REQ-073]] | Deployment (mesh-run cross-plane fulfillment) | [[T-073]] |
| [[LBA-REQ-074]] | Deployment (GitHub-native mesh-run dispatch) | [[T-074]] |
| [[LBA-REQ-075]] | Deployment (mesh coverage observatory) | [[T-075]] |
| [[LBA-REQ-076]] | Deployment (live fan-out contract) | [[T-076]] |
| [[LBA-REQ-077]] | Deployment (opt-in verified tier) | [[T-077]] |
| [[LBA-REQ-078]] | Deployment (mesh attestation transparency log) | [[T-078]] |
| [[LBA-REQ-079]] | Deployment (mesh log append-only proof) | [[T-079]] |
| [[LBA-REQ-080]] | Deployment (composite mesh-run-attested decision) | [[T-080]] |
| [[LBA-REQ-081]] | Deployment (cross-plane VI Analyzer benchmark parity) | [[T-081]] |
| [[LBA-REQ-082]] | Deployment (benchmark-suite parity observatory) | [[T-082]] |
| [[LBA-REQ-083]] | Deployment (mesh carries VI Analyzer benchmark) | [[T-083]] |
| [[LBA-REQ-084]] | Analysis (stress-discounted comparison) | [[T-084]] |
| [[LBA-REQ-085]] | Packaging / boundary (byte-reproducible .vsix) | [[T-085]] |
| [[LBA-REQ-086]] | Packaging / boundary (cross-plane byte-reproducible .vsix) | [[T-086]] |
| [[LBA-REQ-087]] | Corroboration grid (genuine cross-plane corroboration) | [[T-087]] |
| [[LBA-REQ-088]] | Corroboration grid (durable cross-plane attestation) | [[T-088]] |
| [[LBA-REQ-089]] | Corroboration grid (signed cross-plane corroboration re-seal) | [[T-089]] |
| [[LBA-REQ-090]] | Corroboration grid (genuine cross-plane composite re-seal) | [[T-090]] |
| [[LBA-REQ-091]] | Deployment (run-bound mesh ingestion) | [[T-091]] |
| [[LBA-REQ-092]] | Deployment (run-bound cross-plane corroborate + compare) | [[T-092]] |
| [[LBA-REQ-093]] | Packaging / boundary (Node-version-pinned reproducible .vsix) | [[T-093]] |
| [[LBA-REQ-094]] | Operation / developer experience (extension-contributed compound tasks) | [[T-094]] |
| [[LBA-REQ-095]] | Configuration management / operation / release (system SemVer and canonical distribution) | [[T-095]] |
| [[LBA-REQ-096]] | Assurance / operation / release (standards scorecard release-risk overlay) | [[T-096]] |
| [[LBA-REQ-097]] | Configuration management / assurance / operation (experiment lifecycle and local KPI) | [[T-097]] |
| [[LBA-REQ-098]] | Deployment / security / operation (signed autonomous actor protocol) | [[T-098]] |
| [[LBA-REQ-099]] | Deployment / security / operation (persistent lbabus autonomous actor service) | [[T-099]] |
| [[LBA-REQ-100]] | Coordination / security / operation (autonomous N>=3 controller decision) | [[T-100]] |

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
