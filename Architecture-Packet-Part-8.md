# labview-benchmark-actor — Architecture Description (part 8 of 8)

| AD | Decision | Rationale | Traces to |
| --- | --- | --- | --- |
| AD-95 | Gate autonomous actor execution with enrolled requester signatures, short-lived nonces, plane/workload/candidate binding, replay refusal, one-task concurrency, plus actor-signed request-bound outcomes over the existing bounded net-only bus frame | The mesh contracts bind dispatch through fulfillment, but SSH/hypervisor-driven live runners cannot prove the actor authorized the task or prevent replay/rebinding; a persistent production actor needs a fail-closed execution protocol before service and VM lifecycle wiring ([[ADR-0081]]) | [[LBA-REQ-098]] |
| AD-96 | Run a persistent cross-platform actor daemon around the signed protocol: strict `bus-msg@1` CLAIM binding, atomic nonce/outcome/active state, exact local candidate admission, one fixed shell-free workload, bounded guest-local CAS, cursor-after-send delivery, and cached signed retry over `lbabus net listen/send` | The protocol did not own delivery, restart, constrained execution, or response loss; host SSH per task would preserve the wrong execution boundary, while the actor-owned service makes accepted work exactly-once and signed response delivery retryable ([[ADR-0082]]) | [[LBA-REQ-099]] |
| AD-97 | Reduce one signed cross-plane autonomous actor dispatch and its complete N>=3 response set to a portable fail-closed consume decision: revalidate enrolled requester/actor signatures, unique actor-specific task responses, plane/request/exact-candidate binding, SUCCESS, and the fixed known answer before consumption | The persistent service owns execution and delivery, but the live N=3 controller decision was assembled manually; a governed reducer prevents missing, duplicate, forged, wrong-task, wrong-answer, or candidate-drifted responses from being consumed ([[ADR-0083]]) | [[LBA-REQ-100]] |
| AD-98 | Expose active capture lifecycle and ordered evidence through bounded, pathless MCP resources; return frame bytes only through explicit, validated resource reads, and keep reads side-effect-free | ProjectBuddy needs live frame/event access while the Actor's MCP server is a separate process; Global Storage paths are host-specific and capture bytes must not enter default metadata or the coordination bus ([[ADR-0084]]) | [[LBA-REQ-101]] |


| AD-99 | Record an explicitly requested Windows desktop workload at an operator-selected bounded cadence without LabVIEW discovery or launch; retain existing capture control and read-only evidence ownership | The synthetic task must not require NI activation or silently overrun its local inference queue ([[ADR-0085]]) | [[LBA-REQ-102]] |
| AD-100 | Pin the absorbed mprr contract (constants, packet layout, record shapes) to the shared contract that mprr publishes at a tagged release; the implementation stays self-owned | One versioned upstream source instead of hand-copied values; existing identifiers stay valid as aliases | [[LBA-REQ-009]] |
| AD-101 | Generate the repository wiki as an Obsidian vault from `docs/` with the shared repo-standards-review generator and publish it from `develop`, verified against the generator after every publish | One source of truth; the wiki cannot drift, opens as an Obsidian vault and follows the ecosystem wiki standard ([[ADR-0090]], which supersedes [[ADR-0089]]) | [[LBA-REQ-103]] |


## 5. Risks and open questions

- `[Resolved ADR-0003]` Bus wire format — length-prefixed JSON over TCP.
- `[Resolved ADR-0004]` UDP presence/liveness + advisory coordination time
  (no cross-VM comparison).
- `[Open]` Picture capture *source* and cadence per target (host vs container
  vs LabVIEW render). **Storage is resolved ([[ADR-0005]]): the VM-local mprr ring
  buffer**, and the benchmark-frame → mprr-long-packet mapping is now
  **confirmed by a headless live capture** (20/20 frames, one long-packet
  payload per `frameId`, `driftClass=none`; see
  `experiments/mprr-live-capture/`). The remaining open is the capture
  source/cadence per target.
- `[Risk]` Extraction scope creep — the moved-module manifest (AD-1) must be
  bounded before implementation to avoid dragging `vi-history-suite` internals.


## 6. Decision records

Detailed decisions are recorded as ADRs in adr/ ([[ADR-Index]]):

| ADR | Resolves | Owner |
| --- | --- | --- |
| [[ADR-0001]] | Run-result schema (metrics + time-indexed pictures on one clock) | WIN |
| [[ADR-0002]] | Viewer single selected-time source of truth | WIN |
| [[ADR-0005]] | Image/frame storage via mprr ring buffer in the VM cleanroom (no image transport) | WIN |
| [[ADR-0006]] | Run concentration to the host + ollama comparison (no cross-VM) | WIN |
| [[ADR-0003]] | Coordination-bus wire format (length-prefixed JSON over TCP) | LINUX |
| [[ADR-0004]] | UDP presence/liveness + advisory coordination time (no cross-VM comparison) | LINUX |
| [[ADR-0084]] | Pathless, bounded, read-only MCP resources for active-capture evidence | LINUX |
| [[ADR-0085]] | Standalone Windows desktop capture with explicit bounded cadence | LINUX |
| [[ADR-0086]] | Pin the absorbed mprr contract to mprr's published shared contract | LINUX |
| [[ADR-0087]] | Re-certify the standards baseline at repo-standards-review v0.4.1 through the RSR consumer kit | LINUX |
| [[ADR-0088]] | lbabus lives in its own repository; the extension vendors a pinned release | LINUX |
| [[ADR-0089]] | Generate the repository wiki as an Obsidian vault from docs/ | LINUX |
| [[ADR-0090]] | Generate the repository wiki with the shared repo-standards-review generator | LINUX |
| [[ADR-0091]] | Verify fork wiki submissions as data | LINUX |
| [[ADR-0093]] | Publish only the digest of the reviewer infrastructure receipt | LINUX |
| [[ADR-0094]] | Drive a Hyper-V reviewer guest from a Windows host with the same protocol | WIN |
| [[ADR-0095]] | Correlate GPU samples, agent cues and clips on the capture's time base; clips stay local | LINUX |
| [[ADR-0096]] | Offline Windows Sandbox as the release review station | WIN |
| [[ADR-0097]] | Reach the DIAdem Reviewer Station from LBA 3.0.0 for DIAdem license holders | WIN |
| [[ADR-0098]] | Optional DETT tracing of an instrumented LabVIEW workload | WIN |
| [[ADR-0099]] | Record an NI I/O Trace capture beside the DETT trace | WIN |
| [[ADR-0100]] | Guide the manual trace save and check the traces before DIAdem | WIN |
| [[ADR-0101]] | One exact four-repository issue/comment write boundary | WIN |
| [[ADR-0102]] | Trace inbox planning and the safe collection boundary | WIN |
| [[ADR-0103]] | Windows post-Stop trace collection transaction | WIN |
| [[ADR-0104]] | Post-Stop trace collection lifecycle in the Windows manual runner | WIN |
| [[ADR-0007]] | Image-derived timing binds to the pixel-decoded binary strip (cross-platform) | WIN |
| [[ADR-0008]] | Interactive host-Ollama drive + mirrored build-coordination over `lbabus` | WIN |
| [[ADR-0009]] | Absorb the mprr ring/timing model as self-owned (retire the external `svelderrainruiz/mprr`) | WIN |
| [[ADR-0010]] | GitFlow branch governance (`main` protected + `develop` integration) | LINUX |
| [[ADR-0011]] | AI-provider uplift delegated to cleanroom actors over the bus | LINUX |
| [[ADR-0012]] | The actor's tools exposed to agents via a Model Context Protocol server | LINUX |
| [[ADR-0013]] | Enforced ISO/IEC/IEEE 42010 correspondence graph as the traceability architecture | LINUX |
| [[ADR-0014]] | Actor Corroboration Grid: multi-witness release corroboration | LINUX |
| [[ADR-0015]] | Corroboration quorum + graded confidence | LINUX |
| [[ADR-0016]] | Provenance and attestation for the corroboration grid | LINUX |
| [[ADR-0017]] | Witness independence for the corroboration grid | LINUX |
| [[ADR-0018]] | Reviewer station for the corroboration grid | LINUX |
| [[ADR-0019]] | Mesh integration for the corroboration grid | LINUX |
| [[ADR-0020]] | MCP orchestration surface for the corroboration grid | LINUX |
| [[ADR-0021]] | Pull requests target develop, not main | LINUX |
| [[ADR-0022]] | Signed Merkle transparency log + verify-before-install | LINUX |
| [[ADR-0023]] | Personal golden-VM onboarding (Ubuntu + LabVIEW CE) for the community | LINUX |
| [[ADR-0024]] | Govern 26514 information for users as a fail-closed requirement | LINUX |

Remaining open items: the picture-capture *source*/cadence (storage itself is
resolved by [[ADR-0005]]) and the extraction-scope `[Risk]` (the bounded
moved-module manifest).

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

