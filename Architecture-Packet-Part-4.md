# labview-benchmark-actor — Architecture Description (part 4 of 8)

### 3.13 Issue-filing pipeline view — addresses [[LBA-REQ-131]], [[LBA-REQ-132]], [[LBA-REQ-133]], [[LBA-REQ-142]]

`fileWithConfirmation` (`src/issueFiling.ts`, [[ADR-0105]]) is the one pipeline
for #205 findings and #208 manual-test reports. In order, with zero GitHub
requests before step 4: (1) refuse a run not declared an icon editor or
actor-framework test or benchmark run, any attachment (#221 HOLD) and a bad
kind, fingerprint or title, and any evidence outside decision 7's structured
fields; (2) require the machine's SBOM digest (operator
decision 10 Dec) from `machineSbomProvider` (`src/machineSbom.ts`,
[[LBA-REQ-142]]), bound to the run's recorded digest, which hashes the CycloneDX 1.5 file that every capture Start
rebuilds with `vipm sbom` from each copy's `runner_dependencies.vipc`; (3) redact paths and user names and append
`LBA machine SBOM:` and `LBA fingerprint:`; (4) list the target's open issues
for that fingerprint line, failing closed; (5) freeze the preview and ask once;
(6) re-check the account and the duplicate listing, then comment on the duplicate or create the issue
with the kind's labels through `GitHubIssueWriter` (§3.11). The VS Code side
(`src/issueFilingVsCode.ts`) supplies the `github` session (`public_repo`)
bound to one account, a read-only preview document, a non-modal
`Review complete` step and then a modal. **File Findings from Run** (§3.14)
is its first caller.


### 3.14 Ecosystem UI page resource view — addresses [[LBA-REQ-143]]

`createEcosystemUiPageProvider` (`src/mcp/ecosystemUiPage.ts`, [[ADR-0106]])
lists one read-only resource, `lba-ecosystem://ui/page` (`text/html`), only
while the folder of the `labviewBenchmarkActor.ecosystemUiRoot` setting
holds the ecosystem-ui package (`src/page.ts` and
`examples/reference-reading.ts`). The stdio server loads the two files in its
own process and returns the page the first renders for the reading the
second exports; it writes nothing. The folder reaches the server only
through the stdio process environment (`LBA_ECOSYSTEM_UI_ROOT`, set by
`busEnvFromConfig`), never through an MCP argument. The stdio entry folds the
provider into `resources/list` and `resources/read` beside the capture
resources (`uiResources` of `BenchmarkActorMcpToolDeps`); the capture
provider is unchanged.


### 3.14 Findings-draft view — addresses [[LBA-REQ-134]]

**File Findings from Run** (`src/extension.ts`) reads the run's recorded
classification, then `draftDrsFindings` (`src/drsRuntime.ts`) runs the
pinned station's read-only `tools/draft-findings.ps1` against the station
root recorded when that run's review opened
(one record per run under `drs-reviewed-station-roots/` in global storage,
cleared each time a review of that run starts), validated again. `src/findingDrafts.ts` accepts only exact
`drs-findings-draft@1` output for the run folder's name, recomputing every
fingerprint, and maps each draft the developer picks to one decision-7
evidence record. Marker and timing-gap drafts propose the run's recorded
subject repository; the developer may pick any of the four §3.11 targets.
Each draft then goes through the §3.13 pipeline on its own, so every issue or
comment has its own preview and confirmation. DRS never writes to GitHub.


## 4. Architecture decisions (42010 §5.7)

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

