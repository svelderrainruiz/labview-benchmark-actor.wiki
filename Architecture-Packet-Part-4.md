# labview-benchmark-actor — Architecture Description (part 4 of 8)

### 3.13 Issue-filing pipeline view — addresses [[LBA-REQ-131]], [[LBA-REQ-132]], [[LBA-REQ-133]]

`fileWithConfirmation` (`src/issueFiling.ts`, [[ADR-0105]]) is the one pipeline
for #205 findings and #208 manual-test reports. In order, with zero GitHub
requests before step 4: (1) refuse a run not declared an icon editor or
actor-framework test or benchmark run, any attachment (#221 HOLD) and a bad
kind, fingerprint or title, and any evidence outside decision 7's structured
fields; (2) require the machine's SBOM digest (operator
decision 10 Dec); (3) redact paths and user names and append
`LBA machine SBOM:` and `LBA fingerprint:`; (4) list the target's open issues
for that fingerprint line, failing closed; (5) freeze the preview and ask once;
(6) re-check the account and the duplicate listing, then comment on the duplicate or create the issue
with the kind's labels through `GitHubIssueWriter` (§3.11). The VS Code side
(`src/issueFilingVsCode.ts`) supplies the `github` session (`public_repo`)
bound to one account, a read-only preview document, a non-modal
`Review complete` step and then a modal. No command
calls it yet.


## 4. Architecture decisions (42010 §5.7)

---

Generated from [docs/architecture/overview.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/overview.md) on `develop`. Edit the source in the repository, not this page.

