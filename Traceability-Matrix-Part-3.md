# Traceability matrix — labview-benchmark-actor (part 3 of 3)

| Requirement | Title | Status | Architecture view | Decisions | Test | Code refs |
| --- | --- | --- | --- | --- | --- | --- |
| [[LBA-REQ-101]] | Read-only active-capture MCP resources | Planned | §3.7 Agentic-infrastructure | [[ADR-0084]] | [[T-101]] | 8 |
| [[LBA-REQ-102]] | Standalone Windows desktop capture | Planned | §3.7 Agentic-infrastructure | [[ADR-0085]] | [[T-102]] | 7 |
| [[LBA-REQ-103]] | Obsidian-ready wiki generated from docs | Proven | §3.8 Configuration-management & assurance | [[ADR-0089]], [[ADR-0090]] | [[T-103]] | 5 |
| [[LBA-REQ-104]] | Fork wiki submissions are verified as data | Proven | §3.8 Configuration-management & assurance | [[ADR-0091]] | [[T-104]] | 6 |
| [[LBA-REQ-105]] | Correlated capture of GPU samples, agent cues and clips | Planned | §3.7 Agentic-infrastructure | [[ADR-0095]] | [[T-105]] | 15 |
| [[LBA-REQ-106]] | Local-model loop in one command | Planned | §3.7 Agentic-infrastructure | [[ADR-0095]] | [[T-106]] | 14 |
| [[LBA-REQ-107]] | Frames keep their numeric order past frame 99,999 | Proven | §3.3 Actor / run-result | — | [[T-107]] | 3 |
| [[LBA-REQ-108]] | Captures go to a configured drive that is checked first | Proven | §3.3 Actor / run-result | — | [[T-108]] | 6 |
| [[LBA-REQ-109]] | Captures stream through a RAM ring before the drive | Proven | §3.3 Actor / run-result | — | [[T-109]] | 5 |
| [[LBA-REQ-110]] | Captures write one frame per second as TDMS for Measurement Data Viewer | Proven | §3.3 Actor / run-result | — | [[T-110]] | 8 |
| [[LBA-REQ-111]] | Capture frames are separated into streams, each announced by a short header | Proven | §3.3 Actor / run-result | — | [[T-111]] | 7 |
| [[LBA-REQ-112]] | Captures take as many frames as the host ingests, up to a maximum frame rate | Proven | §3.3 Actor / run-result | — | [[T-112]] | 7 |
| [[LBA-REQ-113]] | Captures record each GPU's dedicated memory use and temperature | Proven | §3.7 Agentic-infrastructure | — | [[T-113]] | 6 |
| [[LBA-REQ-114]] | Correlator markers are added on purpose at the reference line, with a label | Proven | §3.7 Agentic-infrastructure | — | [[T-114]] | 8 |
| [[LBA-REQ-115]] | Correlator markers can be listed, removed and restored | Proven | §3.7 Agentic-infrastructure | — | [[T-115]] | 11 |
| [[LBA-REQ-116]] | A capture's frame source that stops or stalls is reported | Proven | §3.3 Actor / run-result | — | [[T-116]] | 8 |
| [[LBA-REQ-117]] | Each frame is timed when ffmpeg grabbed it | Proven | §3.3 Actor / run-result | — | [[T-117]] | 15 |
| [[LBA-REQ-118]] | DIAdem is detected without starting it or reading its license | Planned | §3.10 DIAdem Reviewer Station entry | [[ADR-0097]] | [[T-118]] | 6 |
| [[LBA-REQ-119]] | A capture opens in the DIAdem Reviewer Station | Planned | §3.10 DIAdem Reviewer Station entry | [[ADR-0097]], [[ADR-0100]] | [[T-119]] | 6 |
| [[LBA-REQ-120]] | The ecosystem's requirements open in the DIAdem Reviewer Station | Planned | §3.10 DIAdem Reviewer Station entry | [[ADR-0097]] | [[T-120]] | 6 |
| [[LBA-REQ-121]] | One pinned DIAdem Reviewer Station release is checked before each run | Planned | §3.10 DIAdem Reviewer Station entry | [[ADR-0097]] | [[T-121]] | 7 |
| [[LBA-REQ-122]] | DETT records the workload interval of an opted-in LabVIEW run | Planned | §3.3 Actor / run-result | [[ADR-0098]] | [[T-122]] | 4 |
| [[LBA-REQ-123]] | DETT starts only with the approved profile | Planned | §3.3 Actor / run-result | [[ADR-0098]] | [[T-123]] | 3 |
| [[LBA-REQ-124]] | DETT automation proves process and desktop ownership | Planned | §3.3 Actor / run-result | [[ADR-0098]] | [[T-124]] | 3 |
| [[LBA-REQ-125]] | Workload failures retain trace evidence and status | Planned | §3.3 Actor / run-result | [[ADR-0098]], [[ADR-0099]] | [[T-125]] | 4 |
| [[LBA-REQ-126]] | NI I/O Trace records the same workload interval beside DETT | Planned | §3.3 Actor / run-result | [[ADR-0099]] | [[T-126]] | 4 |
| [[LBA-REQ-127]] | NI I/O Trace runs only on an exclusive instance with verified options | Planned | §3.3 Actor / run-result | [[ADR-0099]] | [[T-127]] | 3 |
| [[LBA-REQ-128]] | A capture's TDMS writer that stops or stalls is in capture-status.json | Proven | §3.3 Actor / run-result | — | [[T-128]] | 8 |
| [[LBA-REQ-129]] | The developer is guided to save the traces, which are checked before DIAdem | Planned | §3.10 DIAdem Reviewer Station entry | [[ADR-0100]] | [[T-129]] | 9 |
| [[LBA-REQ-130]] | Issues are filed only on the four allowlisted repositories | Proven | §3.11 Issue-filing boundary | [[ADR-0101]] | [[T-130]] | 4 |
| [[LBA-REQ-131]] | Every issue is previewed and confirmed, and filed as the VS Code GitHub account | Planned | §3.13 Issue-filing pipeline | [[ADR-0105]] | [[T-131]] | 5 |
| [[LBA-REQ-132]] | A finding or report already open is commented on, not filed again | Planned | §3.13 Issue-filing pipeline | [[ADR-0105]] | [[T-132]] | 5 |
| [[LBA-REQ-133]] | Public evidence is limited, redacted and previewed, and needs the machine's SBOM | Planned | §3.13 Issue-filing pipeline | [[ADR-0105]] | [[T-133]] | 4 |
| [[LBA-REQ-134]] | Findings drafts from the pinned station are chosen and filed one by one | Planned | §3.14 Findings-draft | — | [[T-134]] | 7 |
| [[LBA-REQ-141]] | Post-Stop NI trace inbox attachment | Planned | §3.12 Trace inbox boundary | [[ADR-0102]], [[ADR-0103]], [[ADR-0104]] | [[T-141]] | 18 |
| [[LBA-REQ-142]] | The machine SBOM is rebuilt at every capture Start and gates filing | Planned | §3.13 Issue-filing pipeline | — | [[T-142]] | 6 |
| [[LBA-REQ-143]] | The ecosystem UI page as a read-only MCP resource | Planned | §3.14 Ecosystem UI page resource | [[ADR-0106]] | [[T-143]] | 6 |


_Generated for 137 requirements._

---

Generated from [docs/requirements/traceability-matrix.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/traceability-matrix.md) on `develop`. Edit the source in the repository, not this page.

