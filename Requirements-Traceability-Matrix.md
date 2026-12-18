# Requirements Traceability Matrix

Requirement to its status and tests, from the same sources as the repository matrix: the specification and `requirements/rtm.csv`.

Related: [[Software-Requirements-Specification]], [[Home]].

| Requirement | Title | Status | Tests |
| --- | --- | --- | --- |
| [[LBA-REQ-001]] | Standalone extraction of hooking and agentic infrastructure | Proven | [[T-001]] |
| [[LBA-REQ-002]] | Install on Codespace or Vagrant golden VM | Proven | [[T-002]] |
| [[LBA-REQ-003]] | Agentic infrastructure drives benchmark runs | Proven | [[T-003]] |
| [[LBA-REQ-004]] | Benchmark time-cursor (draggable vertical line) | Proven | [[T-004]] |
| [[LBA-REQ-005]] | Time-indexed picture shown below the benchmark | Proven | [[T-005]] |
| [[LBA-REQ-006]] | Multi-VM Vagrant benchmarking topology | Proven | [[T-006]] |
| [[LBA-REQ-007]] | TCP/UDP coordination bus (replaces GitHub Discussion) | Proven | [[T-007]] |
| [[LBA-REQ-008]] | Standards-baseline stamp and move-readiness | Proven | [[T-008]] |
| [[LBA-REQ-009]] | VM cleanroom image storage via the mprr ring buffer | Proven | [[T-009]] |
| [[LBA-REQ-010]] | Own-run review, host concentration, and the ollama comparison layer | Proven | [[T-010]], [[T-092]] |
| [[LBA-REQ-011]] | CPU/RAM/disk usage correlation with a pre/post-trigger window | Proven | [[T-011]] |
| [[LBA-REQ-012]] | Version-pinned agent base instructions | Proven | [[T-012]] |
| [[LBA-REQ-013]] | Prioritized, addressable coordination messages | Superseded | [[T-013]] |
| [[LBA-REQ-014]] | Cross-plane benchmark comparison | Proven | [[T-014]] |
| [[LBA-REQ-015]] | VI Analyzer as a cross-plane benchmark | Proven | [[T-015]] |
| [[LBA-REQ-016]] | GitFlow branch governance | Proven | [[T-016]] |
| [[LBA-REQ-017]] | LabVIEW authoring-lane dependency manifest | Proven | [[T-017]] |
| [[LBA-REQ-018]] | Provider-delegated cleanroom AI uplift | Proven | [[T-018]] |
| [[LBA-REQ-019]] | MCP server agent tool surface | Proven | [[T-019]] |
| [[LBA-REQ-020]] | Bidirectional release sign-off | Proven | [[T-020]] |
| [[LBA-REQ-021]] | Test-to-requirement correspondence gate | Proven | [[T-021]] |
| [[LBA-REQ-022]] | Generated traceability matrix | Proven | [[T-022]] |
| [[LBA-REQ-023]] | Actor Corroboration Grid (multi-witness release corroboration) | Proven | [[T-023]] |
| [[LBA-REQ-024]] | Corroboration quorum + graded confidence | Proven | [[T-024]] |
| [[LBA-REQ-025]] | Corroboration provenance + attestation | Proven | [[T-025]] |
| [[LBA-REQ-026]] | Witness independence | Proven | [[T-026]] |
| [[LBA-REQ-027]] | Reviewer station + human sign-off | Proven | [[T-027]] |
| [[LBA-REQ-028]] | Mesh verdict beacon | Proven | [[T-028]] |
| [[LBA-REQ-029]] | MCP orchestration surface | Proven | [[T-029]] |
| [[LBA-REQ-030]] | Pull requests target develop | Proven | [[T-030]] |
| [[LBA-REQ-031]] | Transparency-log inclusion + verify-before-install | Proven | [[T-031]] |
| [[LBA-REQ-032]] | Mesh-stress performance-signature calibration | Proven | [[T-032]] |
| [[LBA-REQ-033]] | Personal golden-VM onboarding for the LabVIEW community | Proven | [[T-033]] |
| [[LBA-REQ-034]] | Governed 26514 information for users | Proven | [[T-034]] |
| [[LBA-REQ-035]] | Generated test report and configuration status accounting | Proven | [[T-035]] |
| [[LBA-REQ-036]] | Resolvable, invariant-complete release procedure | Proven | [[T-036]] |
| [[LBA-REQ-037]] | Continuous five-lens compliance self-audit | Proven | [[T-037]] |
| [[LBA-REQ-038]] | LabVIEW activation confirmation via a headless known-answer probe | Proven | [[T-033]], [[T-038]] |
| [[LBA-REQ-039]] | Mesh-actor registration gated on activation | Proven | [[T-033]], [[T-039]] |
| [[LBA-REQ-040]] | Distributed capacity-weighted parallel workload | Proven | [[T-040]] |
| [[LBA-REQ-041]] | Capability-aware distributed task routing | Proven | [[T-041]] |
| [[LBA-REQ-042]] | Cross-plane LabVIEW liveness | Proven | [[T-042]] |
| [[LBA-REQ-043]] | Cross-plane VI Analyzer determinism | Proven | [[T-043]], [[T-081]] |
| [[LBA-REQ-044]] | Remotely automatable Ubuntu golden base and provisioner | Proven | [[T-033]], [[T-044]] |
| [[LBA-REQ-045]] | Human-assisted VM bridge | Proven | [[T-045]] |
| [[LBA-REQ-046]] | VIPM functionally installs a community package | Proven | [[T-046]] |
| [[LBA-REQ-047]] | Live golden-VM status and idle-time analysis | Proven | [[T-047]] |
| [[LBA-REQ-048]] | Golden-VM Mass Compile benchmark | Proven | [[T-048]] |
| [[LBA-REQ-049]] | Golden-VM provisioner headless-LabVIEW readiness | Proven | [[T-033]], [[T-049]] |
| [[LBA-REQ-050]] | Cross-plane benchmark grid | Proven | [[T-050]] |
| [[LBA-REQ-051]] | Icon-editor Packed Library build benchmark | Proven | [[T-051]] |
| [[LBA-REQ-052]] | g-cli launcher built from Rust + proven on host | Proven | [[T-052]] |
| [[LBA-REQ-053]] | Icon-editor LUnit test benchmark | Proven | [[T-053]] |
| [[LBA-REQ-054]] | Benchmark Observatory (suite-wide coverage + determinism map) | Proven | [[T-054]] |
| [[LBA-REQ-055]] | Handoff Beacon -- capture-status (human-in-the-loop signal) | Proven | [[T-055]] |
| [[LBA-REQ-056]] | Handoff Beacon -- agent->human request (human-step barrier) | Proven | [[T-056]] |
| [[LBA-REQ-057]] | Handoff Beacon -- reviewer visual verdict (signed human PASS/FAIL) | Proven | [[T-057]], [[T-069]] |
| [[LBA-REQ-058]] | Handoff Beacon -- reviewer verdict bus announcement | Proven | [[T-058]], [[T-069]] |
| [[LBA-REQ-059]] | Host<->VM-agent closed loop over the lbabus net TCP bus | Proven | [[T-059]] |
| [[LBA-REQ-060]] | Live-only net coordination -- the receive-log + net poll read side | Proven | [[T-060]] |
| [[LBA-REQ-061]] | Bus transport selection in the extension -- Discussion default, net opt-in | Proven | [[T-061]], [[T-064]] |
| [[LBA-REQ-062]] | MCP coordination tools transport selection -- Discussion default, net opt-in | Proven | [[T-062]] |
| [[LBA-REQ-063]] | post-verdict.mjs transport selection -- Discussion default, net opt-in | Proven | [[T-063]] |
| [[LBA-REQ-064]] | Drop the release-CI GitHub-Discussion verdict announce | Proven | [[T-064]] |
| [[LBA-REQ-065]] | Flip the coordination default to net + graceful no-op when unconfigured | Proven | [[T-065]] |
| [[LBA-REQ-066]] | Collapse the coordination product surface to net-only | Proven | [[T-066]] |
| [[LBA-REQ-067]] | Remove the GitHub-Discussion transport from the lbabus CLI | Proven | [[T-067]] |
| [[LBA-REQ-068]] | Net-only live VM-agent drive (govern the released-CLI closed loop as a committed receipt) | Proven | [[T-068]], [[T-069]] |
| [[LBA-REQ-069]] | Release-with-review drive (bind the net-staged candidate to the signed + announced verdict) | Proven | [[T-069]] |
| [[LBA-REQ-070]] | Composite release decision (bind the machine corroboration gate to the human visual gate over one net-staged candidate) | Proven | [[T-070]] |
| [[LBA-REQ-071]] | Enforce the composite release decision in the extension release workflow | Proven | [[T-071]] |
| [[LBA-REQ-072]] | Cross-plane launch-benchmark parity (identity is the spec, not the series) | Proven | [[T-072]], [[T-073]], [[T-074]], [[T-075]], [[T-076]], [[T-081]], [[T-082]] |
| [[LBA-REQ-073]] | Mesh-run cross-plane fulfillment (the North Star loop) | Proven | [[T-073]], [[T-074]], [[T-075]], [[T-076]], [[T-083]] |
| [[LBA-REQ-074]] | GitHub-native mesh-run dispatch transport (repository_dispatch) | Proven | [[T-074]], [[T-075]], [[T-091]] |
| [[LBA-REQ-075]] | The mesh coverage observatory (fold the mesh-run receipts into a coverage matrix) | Proven | [[T-075]] |
| [[LBA-REQ-076]] | The live fan-out contract (actor-tasking + receipt-collection) | Proven | [[T-076]], [[T-091]] |
| [[LBA-REQ-077]] | The opt-in verified tier (enrolled-actor receipt attestations) | Proven | [[T-077]] |
| [[LBA-REQ-078]] | Transparency-log the mesh-actor attestations (public auditability) | Proven | [[T-078]], [[T-079]] |
| [[LBA-REQ-079]] | The append-only consistency proof (the mesh transparency log only grows) | Proven | [[T-079]] |
| [[LBA-REQ-080]] | The composite mesh-run-attested decision (one verdict to trust a run) | Proven | [[T-080]] |
| [[LBA-REQ-081]] | Cross-plane VI Analyzer performance parity (the second benchmark family) | Proven | [[T-081]], [[T-082]], [[T-083]] |
| [[LBA-REQ-082]] | The benchmark-suite parity observatory (one view over the parity families) | Proven | [[T-082]] |
| [[LBA-REQ-083]] | The mesh carries a second benchmark family (VI Analyzer) | Proven | [[T-083]] |
| [[LBA-REQ-084]] | The stress-discounted cross-plane comparison (discount a result captured on a stressed actor) | Proven | [[T-084]] |
| [[LBA-REQ-085]] | The byte-reproducible extension package (the reviewed .vsix equals the shipped .vsix) | Proven | [[T-085]] |
| [[LBA-REQ-086]] | The cross-plane byte-reproducible extension package (a Windows build equals a Linux build) | Proven | [[T-086]] |
| [[LBA-REQ-087]] | Genuine cross-plane corroboration (a windows-latest + ubuntu-latest witness prove two planes agree) | Proven | [[T-087]] |
| [[LBA-REQ-088]] | Durable genuine cross-plane corroboration attestation (capture the live two-plane proof as a committed receipt) | Proven | [[T-088]], [[T-090]] |
| [[LBA-REQ-089]] | Signed cross-plane corroboration (the enrolled human sign-off over the genuine crossPlane quorum) | Proven | [[T-089]], [[T-090]] |
| [[LBA-REQ-090]] | Genuine cross-plane composite release decision (the fuller 1.0.0 re-seal) | Proven | [[T-090]] |
| [[LBA-REQ-091]] | Run-bound mesh ingestion (bind a live dispatch + the actors' returned receipts) | Proven | [[T-091]], [[T-092]] |
| [[LBA-REQ-092]] | Run-bound cross-plane corroborate + compare (the ingested collection) | Proven | [[T-092]] |
| [[LBA-REQ-093]] | The Node-version-pinned reproducible package (reviewed Node equals shipped Node) | Proven | [[T-093]] |
| [[LBA-REQ-094]] | Extension-contributed compound human tasks | Proven | [[T-094]] |
| [[LBA-REQ-095]] | System-level SemVer, task chronology, and canonical distribution | Proven | [[T-095]] |
| [[LBA-REQ-096]] | Standards scorecard release-risk overlay | Proven | [[T-096]] |
| [[LBA-REQ-097]] | Experiment lifecycle and local continuous KPI | Proven | [[T-097]] |
| [[LBA-REQ-098]] | Signed autonomous actor protocol | Proven | [[T-098]] |
| [[LBA-REQ-099]] | Persistent lbabus autonomous actor service | Proven | [[T-099]] |
| [[LBA-REQ-100]] | Fail-closed autonomous N>=3 controller decision | Proven | [[T-100]] |
| [[LBA-REQ-101]] | Read-only active-capture MCP resources | Planned | [[T-101]] |
| [[LBA-REQ-102]] | Standalone Windows desktop capture | Planned | [[T-102]] |
| [[LBA-REQ-103]] | Obsidian-ready wiki generated from docs | Proven | [[T-103]] |
| [[LBA-REQ-104]] | Fork wiki submissions are verified as data | Proven | [[T-104]] |
| [[LBA-REQ-105]] | Correlated capture of GPU samples, agent cues and clips | Planned | [[T-105]] |
| [[LBA-REQ-106]] | Local-model loop in one command | Planned | [[T-106]] |
| [[LBA-REQ-107]] | Frames keep their numeric order past frame 99,999 | Proven | [[T-107]] |
| [[LBA-REQ-108]] | Captures go to a configured drive that is checked first | Proven | [[T-108]] |
| [[LBA-REQ-109]] | Captures stream through a RAM ring before the drive | Proven | [[T-109]] |
| [[LBA-REQ-110]] | Captures write one frame per second as TDMS for Measurement Data Viewer | Proven | [[T-110]] |
| [[LBA-REQ-111]] | Capture frames are separated into streams, each announced by a short header | Proven | [[T-111]] |
| [[LBA-REQ-112]] | Captures take as many frames as the host ingests, up to a maximum frame rate | Proven | [[T-112]] |
| [[LBA-REQ-113]] | Captures record each GPU's dedicated memory use and temperature | Proven | [[T-113]] |
| [[LBA-REQ-114]] | Correlator markers are added on purpose at the reference line, with a label | Proven | [[T-114]] |
| [[LBA-REQ-115]] | Correlator markers can be listed, removed and restored | Proven | [[T-115]] |
| [[LBA-REQ-116]] | A capture's frame source that stops or stalls is reported | Proven | [[T-116]] |
| [[LBA-REQ-117]] | Each frame is timed when ffmpeg grabbed it | Proven | [[T-109]], [[T-117]] |
| [[LBA-REQ-118]] | DIAdem is detected without starting it or reading its license | Planned | [[T-118]] |
| [[LBA-REQ-119]] | A capture opens in the DIAdem Reviewer Station | Planned | [[T-119]] |
| [[LBA-REQ-120]] | The ecosystem's requirements open in the DIAdem Reviewer Station | Planned | [[T-120]] |
| [[LBA-REQ-121]] | One pinned DIAdem Reviewer Station release is checked before each run | Planned | [[T-121]] |
| [[LBA-REQ-122]] | DETT records the workload interval of an opted-in LabVIEW run | Planned | [[T-122]] |
| [[LBA-REQ-123]] | DETT starts only with the approved profile | Planned | [[T-123]] |
| [[LBA-REQ-124]] | DETT automation proves process and desktop ownership | Planned | [[T-124]] |
| [[LBA-REQ-125]] | Workload failures retain trace evidence and status | Planned | [[T-125]] |
| [[LBA-REQ-126]] | NI I/O Trace records the same workload interval beside DETT | Planned | [[T-126]] |
| [[LBA-REQ-127]] | NI I/O Trace runs only on an exclusive instance with verified options | Planned | [[T-127]] |
| [[LBA-REQ-128]] | A capture's TDMS writer that stops or stalls is in capture-status.json | Proven | [[T-128]] |
| [[LBA-REQ-129]] | The developer is guided to save the traces, which are checked before DIAdem | Planned | [[T-129]] |
| [[LBA-REQ-130]] | Issues are filed only on the four allowlisted repositories | Proven | [[T-130]] |
| [[LBA-REQ-131]] | Every issue is previewed and confirmed, and filed as the VS Code GitHub account | Planned | [[T-131]] |
| [[LBA-REQ-132]] | A finding or report already open is commented on, not filed again | Planned | [[T-132]] |
| [[LBA-REQ-133]] | Public evidence is limited, redacted and previewed, and needs the machine's SBOM | Planned | [[T-133]] |
| [[LBA-REQ-134]] | Findings drafts from the pinned station are chosen and filed one by one | Planned | [[T-134]] |
| [[LBA-REQ-141]] | Post-Stop NI trace inbox attachment | Planned | [[T-141]] |
| [[LBA-REQ-142]] | The machine SBOM is rebuilt at every capture Start and gates filing | Planned | [[T-142]] |
| [[LBA-REQ-143]] | The ecosystem UI page as a read-only MCP resource | Planned | [[T-143]] |

---

Generated from [docs/requirements/rtm.csv](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/rtm.csv) on `develop`. Edit the source in the repository, not this page.

