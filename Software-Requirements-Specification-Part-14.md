# labview-benchmark-actor — Software Requirements Specification (part 14 of 14)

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
| [[LBA-REQ-101]] | Agentic infrastructure (read-only active-capture MCP resources) | [[T-101]] |
| [[LBA-REQ-102]] | Agentic infrastructure (standalone Windows desktop capture) | [[T-102]] |
| [[LBA-REQ-103]] | Configuration management / assurance (Obsidian-ready wiki) | [[T-103]] |
| [[LBA-REQ-104]] | Configuration management / assurance (fork wiki submissions verified as data) | [[T-104]] |
| [[LBA-REQ-105]] | Agentic infrastructure (correlated capture of GPU samples, cues and clips) | [[T-105]] |
| [[LBA-REQ-106]] | Agentic infrastructure (local-model loop) | [[T-106]] |
| [[LBA-REQ-107]] | Actor / run-result (numeric frame order) | [[T-107]] |
| [[LBA-REQ-108]] | Actor / run-result (configured capture storage) | [[T-108]] |
| [[LBA-REQ-109]] | Actor / run-result (RAM capture ring) | [[T-109]] |
| [[LBA-REQ-110]] | Actor / run-result (capture TDMS for Measurement Data Viewer) | [[T-110]] |
| [[LBA-REQ-111]] | Actor / run-result (frame streams and headers) | [[T-111]] |
| [[LBA-REQ-112]] | Actor / run-result (host-ingested frame rate) | [[T-112]] |
| [[LBA-REQ-113]] | Agentic infrastructure (GPU memory and temperature) | [[T-113]] |
| [[LBA-REQ-114]] | Agentic infrastructure (intentional correlator markers) | [[T-114]] |
| [[LBA-REQ-115]] | Agentic infrastructure (marker list, removal and restore) | [[T-115]] |
| [[LBA-REQ-116]] | Actor / run-result (frame-source stop/stall status) | [[T-116]] |
| [[LBA-REQ-117]] | Actor / run-result (recorder frame-grab timing) | [[T-117]] |
| [[LBA-REQ-118]] | DIAdem Reviewer Station entry (DIAdem detection) | [[T-118]] |
| [[LBA-REQ-119]] | DIAdem Reviewer Station entry (open capture) | [[T-119]] |
| [[LBA-REQ-120]] | DIAdem Reviewer Station entry (ecosystem requirements) | [[T-120]] |
| [[LBA-REQ-121]] | DIAdem Reviewer Station entry (pinned station release) | [[T-121]] |
| [[LBA-REQ-122]] | Actor / run-result (DETT workload interval) | [[T-122]] |
| [[LBA-REQ-123]] | Actor / run-result (approved DETT profile) | [[T-123]] |
| [[LBA-REQ-124]] | Actor / run-result (DETT process and desktop ownership) | [[T-124]] |
| [[LBA-REQ-125]] | Actor / run-result (workload failure and trace preservation) | [[T-125]] |
| [[LBA-REQ-126]] | Actor / run-result (NI I/O Trace beside DETT) | [[T-126]] |
| [[LBA-REQ-127]] | Actor / run-result (NI I/O Trace instance, process and options) | [[T-127]] |
| [[LBA-REQ-128]] | Actor / run-result (TDMS stop/stall status) | [[T-128]] |
| [[LBA-REQ-129]] | DIAdem Reviewer Station entry (trace guide and check) | [[T-129]] |
| [[LBA-REQ-130]] | Issue-filing boundary (exact four-repository write targets) | [[T-130]] |
| [[LBA-REQ-131]] | Issue filing (preview, confirmation and VS Code identity) | [[T-131]] |
| [[LBA-REQ-132]] | Issue filing (fingerprint dedup) | [[T-132]] |
| [[LBA-REQ-133]] | Issue filing (public evidence, redaction and machine SBOM) | [[T-133]] |
| [[LBA-REQ-134]] | Issue filing (findings drafts from the pinned station) | [[T-134]] |
| [[LBA-REQ-141]] | Trace inbox boundary (partial; collection transaction and Windows lifecycle, native acceptance pending) | [[T-141]] |
| [[LBA-REQ-142]] | Issue filing (machine SBOM at capture Start) | [[T-142]] |
| [[LBA-REQ-143]] | The ecosystem UI page as a read-only MCP resource | [[T-143]] |

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.

