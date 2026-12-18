# Architecture Decision Records — labview-benchmark-actor (part 3 of 3)

| [[ADR-0085]] | Record a standalone Windows desktop workload at an explicit bounded cadence without LabVIEW discovery or launch, preserving existing capture defaults and read-only MCP ownership. | LINUX | Proposed | [[LBA-REQ-102]] |
| [[ADR-0086]] | Pin the absorbed mprr contract to mprr's published shared contract (implementation stays self-owned) | LINUX | Accepted | [[LBA-REQ-003]], [[LBA-REQ-005]], [[LBA-REQ-009]] |
| [[ADR-0087]] | Re-certify the standards baseline at repo-standards-review v0.4.1 through the RSR consumer kit (amends [[ADR-0079]]) | LINUX | Accepted | [[LBA-REQ-008]], [[LBA-REQ-096]] |
| [[ADR-0088]] | lbabus lives in its own repository; the extension vendors a pinned release | LINUX | Accepted | [[LBA-REQ-007]], [[LBA-REQ-013]] |
| [[ADR-0089]] | Generate the repository wiki as an Obsidian vault from docs/ | LINUX | Superseded | [[LBA-REQ-103]] |
| [[ADR-0090]] | Generate the repository wiki with the shared repo-standards-review generator | LINUX | Accepted | [[LBA-REQ-103]] |
| [[ADR-0091]] | Verify fork wiki submissions as data | LINUX | Accepted | [[LBA-REQ-104]] |
| [[ADR-0092]] | Let a local Ollama model call the bundled MCP server | WIN | Accepted | [[LBA-REQ-019]] |
| [[ADR-0093]] | Publish only the digest of the reviewer infrastructure receipt | LINUX | Accepted | [[LBA-REQ-057]], [[LBA-REQ-071]] |
| [[ADR-0094]] | Drive a Hyper-V reviewer guest from a Windows host with the same protocol | WIN | Accepted | [[LBA-REQ-057]], [[LBA-REQ-069]] |
| [[ADR-0095]] | Correlate GPU samples, agent cues and clips on the capture's time base; clips stay local | LINUX | Accepted | [[LBA-REQ-105]], [[LBA-REQ-106]] |
| [[ADR-0096]] | Offline Windows Sandbox as the release review station | WIN | Accepted | [[LBA-REQ-057]], [[LBA-REQ-059]], [[LBA-REQ-069]] |
| [[ADR-0097]] | Reach the DIAdem Reviewer Station from LBA 3.0.0 for DIAdem license holders | WIN | Proposed | [[LBA-REQ-118]], [[LBA-REQ-119]], [[LBA-REQ-120]], [[LBA-REQ-121]] |
| [[ADR-0098]] | Optional DETT tracing of an instrumented LabVIEW workload | WIN | Proposed | [[LBA-REQ-122]], [[LBA-REQ-123]], [[LBA-REQ-124]], [[LBA-REQ-125]], LBA-SYS-REQ-012 |
| [[ADR-0099]] | Record an NI I/O Trace capture beside the DETT trace | WIN | Proposed | [[LBA-REQ-125]], [[LBA-REQ-126]], [[LBA-REQ-127]], LBA-SYS-REQ-013 |
| [[ADR-0100]] | Guide the manual trace save and check the traces before DIAdem | WIN | Proposed | [[LBA-REQ-129]], [[LBA-REQ-119]] |
| [[ADR-0101]] | One exact four-repository issue/comment write boundary | WIN | Proposed | [[LBA-REQ-130]] |
| [[ADR-0102]] | Trace inbox planning and the safe collection boundary | WIN | Proposed | [[LBA-REQ-141]] |
| [[ADR-0103]] | Windows post-Stop trace collection transaction | WIN | Proposed | [[LBA-REQ-141]] |
| [[ADR-0104]] | Post-Stop trace collection lifecycle in the Windows manual runner | WIN | Proposed | [[LBA-REQ-141]] |
| [[ADR-0105]] | One previewed, confirmed, deduplicated and redacted issue-filing pipeline | WIN | Proposed | [[LBA-REQ-131]], [[LBA-REQ-132]], [[LBA-REQ-133]] |
| [[ADR-0106]] | One read-only MCP resource for the ecosystem UI page | WIN | Proposed | [[LBA-REQ-143]] |


Numbering is split by owner to avoid collisions: WIN takes 0001–0002 (+0005, 0006, 0007, 0008, 0009),
LINUX takes 0003–0004 (+0010, 0011, 0012, 0013, 0014, 0015, 0016, 0017, 0018, 0019, 0020, 0021, 0022, 0023, 0024). Add new ADRs by extending your own range.

---

Generated from [docs/architecture/adr/README.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/README.md) on `develop`. Edit the source in the repository, not this page.

