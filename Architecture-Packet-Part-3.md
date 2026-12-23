# labview-benchmark-actor — Architecture Description (part 3 of 8)

### 3.7 Agentic-infrastructure view — addresses [[LBA-REQ-012]], [[LBA-REQ-013]], [[LBA-REQ-018]], [[LBA-REQ-019]], [[LBA-REQ-101]], [[LBA-REQ-102]], [[LBA-REQ-105]], [[LBA-REQ-106]], [[LBA-REQ-113]], [[LBA-REQ-114]], [[LBA-REQ-115]]
- The `lbabus` binary embeds version-pinned agent base instructions and exposes
  them via `lbabus agents` (print / --out / --check), so every session on a given
  version shares byte-identical, hardenable base instructions ([[LBA-REQ-012]]).
- The bus carries a priority tier (P0>P1>P2>P3) and an explicit addressee as
  additive flat-scalar fields that keep the Discussion-era collab-message schema, with
  `--to-me` / `--min-priority` reader filters, so triage never breaks older
  clients ([[LBA-REQ-013]]).
- Uplift / documentation tasks are delegated to a capability-matched cleanroom AI
  provider over the bus; the provider seam is agnostic (ollama / copilot-cli /
  codex / mock), outcomes are gated deterministically, and a receipt is announced
  as an [[ADR-0003]] `DONE` frame ([[LBA-REQ-018]], [[ADR-0011]]).
- The actor exposes its tools (host capabilities, benchmark series, bus
  poll / post) to a coding agent through a Model Context Protocol server
  ([[LBA-REQ-019]], [[ADR-0012]]).
- A standalone Node client exposes permitted tools from the same stdio server to a local
  Ollama chat model, without an editor or additional listener ([[LBA-REQ-019]], [[ADR-0092]]).
- The same server, started by an MCP client that can pass only a command and its arguments,
  takes the settings the extension passes in the environment as command-line switches
  (capture root, lbabus executable, ffmpeg, bus hosts and log, UI root), and its `initialize`
  answer carries instructions for the client model that end with one sentence per setting
  the launch lacks ([[LBA-REQ-019]], [[ADR-0012]]).
- The MCP server preserves those four core tools and exposes active capture as
  bounded, read-only pathless resources: opaque run identity, explicit lifecycle,
  ordered frame/sample metadata, and frame bytes only on a requested validated
  resource read ([[LBA-REQ-101]], [[ADR-0084]]).
- A capture also records nvidia-smi GPU samples at their own timestamps, agent cues placed
  through the same nearest-frame grab as a user click, and clips between two markers encoded
  inside the capture; MCP returns only markers and receipts, never pixels ([[LBA-REQ-105]], [[ADR-0095]]).
- Each GPU sample also holds the card's dedicated memory total beside the memory used, and the card's
  temperature as the NVIDIA driver reports it. An nvidia-smi that rejects those two fields falls back to
  the base query for the rest of the capture, and `gpu.json` names the fields and the reason; each GPU
  lists the fields it never reported. The correlator shows dedicated memory with its share of the total
  and the temperature as its own curve ([[LBA-REQ-113]]).
- In the correlator, markers are added on purpose: **Add marker**, Enter in the label field or M puts one
  `user-marker` at the frame under the reference line, with a label checked by `validateMarkerLabel`, the
  check agent cues use. A click on the timeline only scrubs. The page shows the marker at once and posts
  `frame-marker` with a request number; the host answers with `frame-marker-add`, with `failed` when
  `capture.json` did not store the marker (unreadable or unwritable, a refused label, or an exact twin),
  and the page then takes the marker off and puts its label back ([[LBA-REQ-114]]).
- Markers are removed with Undo instead of a confirmation. The page posts `frame-marker-removed` and
  `frame-marker-restored`, each with a request number; the host matches the stored marker by `id`, `kind`,
  `instantMs` and `frameIndex` and writes `capture.json` only when one matches. It answers each removal
  with `frame-marker-removal`, the index the marker had in `capture.json` (or `failed` when the file could
  not be written, and the page puts the marker back), and Undo restores the marker at that index, so an
  agent's edit in between does not reorder the file. It answers each Undo with `frame-marker-restore` and
  the index it restored the marker at; the page shows the marker again only then, and on `failed` keeps
  it removed and its removal on top of the Undo history, so Undo can try again and no marker is lost.
  **Remove Capture Markers…** removes markers from a capture
  on disk, and the MCP tool `remove_capture_marker` is the agent's counterpart of `add_capture_marker`
  ([[LBA-REQ-115]]).
- `node out/mcp/localModelLoop.js` runs that capture, one streamed prompt to a local Ollama model
  through the bridge, the loop and GPU cues and the clip in one command without an editor, and prints
  one metadata-only receipt ([[LBA-REQ-106]], [[ADR-0095]]).
- Its reference mode (`--reference openwebui`, #139) first streams the same prompt to an Open WebUI
  model in the same capture, with the idle local GPU as the control, and adds a reference-vs-local
  comparison block; the API token stays in `src/mcp/openWebUiReference.ts` and is sent only as a
  bearer header ([[LBA-REQ-106]]).


### 3.8 Configuration-management & assurance view — addresses [[LBA-REQ-016]], [[LBA-REQ-017]], [[LBA-REQ-020]], [[LBA-REQ-021]], [[LBA-REQ-022]], [[LBA-REQ-030]], [[LBA-REQ-034]], [[LBA-REQ-035]], [[LBA-REQ-036]], [[LBA-REQ-037]], [[LBA-REQ-103]], [[LBA-REQ-104]]
- GitFlow branch governance (`main` protected + `develop` integration;
  feature / release / hotfix; SemVer tags on main; coverage retained on the
  release path) satisfies the repo-standards-review CM gate without weakening the
  CI-owned protected-main publish authority ([[LBA-REQ-016]], [[ADR-0010]]).
- Every LabVIEW authoring-lane dependency is a version-pinned entry in a governed
  dependency manifest, so the authoring build is reproducible ([[LBA-REQ-017]]).
- A shared-component release is blocked until both the WIN and LINUX planes record
  an agreed sign-off for that exact version ([[LBA-REQ-020]]).
- Traceability is enforced as a 42010 correspondence graph: every governed test
  corresponds to ≥1 requirement (fail-closed), with the ADR↔requirement and
  requirement↔view rules promoted to fail-closed as the registers reconcile
  ([[LBA-REQ-021]], [[ADR-0013]]).
- The bounded ISO/IEC/IEEE 26514 information-for-users product set is kept complete
  and command-covering by a fail-closed gate — a required item missing or a
  contributed command left undocumented blocks the build — under an explicit
  conformance boundary ([[LBA-REQ-034]], [[ADR-0024]]).
- The requirement traceability matrix (`docs/requirements/traceability-matrix.md`)
  is generated from the canonical sources rather than hand-maintained, so the
  requirement → view → decision → test view stays current by construction
  ([[LBA-REQ-022]], [[ADR-0013]]).
- The executed **test report** (ISO/IEC/IEEE 29119-3) and the **configuration
  status accounting** record (ISO 10007 / ISO/IEC/IEEE 12207) are generated from
  the verification apparatus into `docs/testing/test-report.md`, so the recorded
  outcomes and controlled state cannot drift from the gates, correspondence rules,
  requirements, and decisions they describe ([[LBA-REQ-035]], [[ADR-0025]]).
- The signed, corroborated **release procedure** (ISO/IEC/IEEE 15289 procedure;
  12207 / ISO 10007 release process) is a first-class information item
  (`docs/release/release-procedure.md`) whose cited workflows, scripts, and
  release invariants are kept resolvable by a fail-closed gate, so the procedure
  cannot rot away from the apparatus it directs ([[LBA-REQ-036]], [[ADR-0026]]).
- The repository **self-audits** its five-lens standards posture (REQ/ARCH/TEST/
  CM/DOC) at clause-evidence granularity and generates a scorecard
  (`docs/compliance/compliance-posture.md`); a fail-closed gate asserts 25/25 at
  target, so full standards compliance is verified continuously and cannot
  silently regress ([[LBA-REQ-037]], [[ADR-0027]]).


### 3.9 Corroboration-grid view — addresses [[LBA-REQ-023]], [[LBA-REQ-024]], [[LBA-REQ-025]], [[LBA-REQ-026]], [[LBA-REQ-027]], [[LBA-REQ-028]], [[LBA-REQ-029]], [[LBA-REQ-031]], [[LBA-REQ-087]], [[LBA-REQ-088]], [[LBA-REQ-089]], [[LBA-REQ-090]]

The Actor Corroboration Grid ([[ADR-0014]]) corroborates a component release across
independent, heterogeneous witnesses. Each witness — initially a Codespace-Linux node,
the VirtualBox-Linux cleanroom, and the Windows plane — builds `lbabus` from the same
source@commit, self-certifies via the shared gate-suite, renders the deterministic
viewer, and emits a signed receipt bundle. A majority (≥2 of 3) must agree on the
OS-independent anchors (viewer `seriesHash`, `lbabus` version + `sourceCommit`,
gate-suite `verdict`) — the Linux subset additionally on the pinned `pngSha256` and the
Ubuntu codename — for the quorum to permit the release; a sub-majority blocks it and
opens a divergence issue ([[LBA-REQ-023]], [[ADR-0014]]). The quorum arithmetic (a graded majority
over tiered anchors, [[LBA-REQ-024]], [[ADR-0015]]), the signed provenance chain verified before
consumption ([[LBA-REQ-025]], [[ADR-0016]]), and the enforced witness independence (distinct enrolled
environments, [[LBA-REQ-026]], [[ADR-0017]]) refine this view. The reviewer station and human sign-off
([[LBA-REQ-027]], [[ADR-0018]]), the mesh verdict beacon ([[LBA-REQ-028]], [[ADR-0019]]), and the agent-facing
MCP orchestration surface ([[LBA-REQ-029]], [[ADR-0020]]) complete it. Provenance is published to a signed,
append-only Merkle transparency log (RFC 6962) and the reviewer station verifies a release's corroboration
chain is attested and logged before installing it (verify-before-install, [[LBA-REQ-031]], [[ADR-0022]]).


### 3.10 DIAdem Reviewer Station entry view — addresses [[LBA-REQ-118]], [[LBA-REQ-119]], [[LBA-REQ-120]], [[LBA-REQ-121]], [[LBA-REQ-129]]

Planned for 3.0.0 under the operator's grant G25 ([[ADR-0097]], Proposed; nothing is built yet). On Windows the
extension detects an installed 64-bit DIAdem release that the pinned DIAdem Reviewer Station (DRS) supports,
without starting DIAdem or reading its license, and sets `labviewBenchmarkActor.diademAvailable` ([[LBA-REQ-118]]).
Only then does it show two commands. One opens a capture in the station, which converts it into
`labviewBenchmarkActor.drsStationRoot` and shows it in DIAdem VIEW; LBA writes nothing into the run folder
([[LBA-REQ-119]]). The other opens an `ecosystem-requirements@1` snapshot in the station's Ecosystem Review
([[LBA-REQ-120]]). The VSIX carries one DRS release, pinned by version and SHA-256 in `drs-pin.json` and checked
before each run ([[LBA-REQ-121]]). Data flows one way, from LBA to DRS (DRS [[ADR-0016]]). DRS is not one of the §3.9
reviewer stations, and no gate needs DIAdem.

When a capture stops on Windows, LBA creates the run's `NITraces` folder and guides the developer to save the
manual DETT and NI I/O Trace files there, including the NI I/O Trace call history setting to make before the
next capture. While the guide is open, each stable set of trace files is checked with the pinned station's
read-only trace check (`drs-trace-check@1`, DRS-REQ-024), and Open Capture in DIAdem checks the run first: a
`fail` keeps DIAdem closed, a `warn` asks, and a `pass` or a run without traces opens. Only the verdict, the
aggregates and the findings with their fixes are shown. A pinned station without the check says so and opens
as before ([[LBA-REQ-129]], [[ADR-0100]]).


### 3.11 Issue-filing boundary view — addresses [[LBA-REQ-130]]

`GitHubIssueWriter` (`src/githubIssueWriter.ts`, [[ADR-0101]]) is the common issue
and comment writer for future filing callers (#204, #205, #208). One fixed
four-repository allowlist compares the complete case-folded owner/name.
Every call checks its current target and resolves it with `GET /repos/...`;
a different resolved `full_name`, even another allowed repo, or any failed
resolution sends no write. Only then is one POST sent to the fixed issue or
comment endpoint. GET and POST both prohibit redirects; writes are not retried.
The injected fetch-compatible transport will carry the caller's signed-in
identity later. No cached preview approval, UI, auth or evidence policy is
implemented in this slice. Read-only clients remain unrestricted by this
write policy, including reads of `ni/actor-framework`.


### 3.12 Trace inbox boundary view — addresses [[LBA-REQ-141]]

The #215 partial slice provides pure DRS-parity any-name family/manifest
validation (one DETT `.txt`, one NI I/O Trace XML family) in
`src/traceInbox.ts` and capture-clock boundary hooks in `src/captureOffsets.ts`.
Windows interactive Start/Stop observations travel together through
`capture-meta.json`, assembly and the capture builder; trace-check expectations
never substitute the review host's timezone. Legacy missing metadata stays absent.
`src/traceCollect.ts` exports the Windows collection transaction
([[ADR-0103]]): one Windows
PowerShell 5.1 `Add-Type` helper holds handle-relative, reparse-refusing paths
and read-share-only sources, stages and verifies on the run volume, rechecks
the inbox, publishes `NITraces` without replacement and writes a run-local
receipt. `src/traceLifecycle.ts` calls it from the Windows capture lifecycle
([[ADR-0104]]) when
`%USERPROFILE%\NITraces` exists at Start: Start reserves the empty inbox
across windows and reloads, Stop records `pending` before the stopped run is
advertised, the post-Stop guide gives the stop order and **Traces saved**
collects once (a refusal stays pending with **Retry collection**; **Abandon
traces** needs a reason), and a copied run queues one check of the run copy.
Pending runs cannot be checked or opened in DIAdem; an abandoned run opens only
after the operator confirms incomplete evidence. Without the inbox, the
[[ADR-0100]] manual save is unchanged. [[ADR-0102]] names the
Windows safe-handle/no-replace primitives, the durable lifecycle boundary
for #206/#207/#208, and the remaining native/release gates. LBA 3.1.0 bundles
DRS v0.3.0 (#216); Linux routes are unchanged.

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

