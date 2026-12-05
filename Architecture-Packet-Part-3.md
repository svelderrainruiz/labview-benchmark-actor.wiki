# labview-benchmark-actor — Architecture Description (part 3 of 7)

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


### 3.10 DIAdem Reviewer Station entry view — addresses [[LBA-REQ-118]], [[LBA-REQ-119]], [[LBA-REQ-120]], [[LBA-REQ-121]]

Planned for 3.0.0 under the operator's grant G25 ([[ADR-0097]], Proposed; nothing is built yet). On Windows the
extension detects an installed 64-bit DIAdem release that the pinned DIAdem Reviewer Station (DRS) supports,
without starting DIAdem or reading its license, and sets `labviewBenchmarkActor.diademAvailable` ([[LBA-REQ-118]]).
Only then does it show two commands. One opens a capture in the station, which converts it into
`labviewBenchmarkActor.drsStationRoot` and shows it in DIAdem VIEW; LBA writes nothing into the run folder
([[LBA-REQ-119]]). The other opens an `ecosystem-requirements@1` snapshot in the station's Ecosystem Review
([[LBA-REQ-120]]). The VSIX carries one DRS release, pinned by version and SHA-256 in `drs-pin.json` and checked
before each run ([[LBA-REQ-121]]). Data flows one way, from LBA to DRS (DRS [[ADR-0016]]). DRS is not one of the §3.9
reviewer stations, and no gate needs DIAdem.


## 4. Architecture decisions (42010 §5.7)

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

