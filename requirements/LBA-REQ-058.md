# LBA-REQ-058: Handoff Beacon -- reviewer verdict bus announcement

## Governed requirement

- **Requirement:** The system shall announce a signed reviewer verdict on the `lbabus` coordination bus with a semantic message type (pass -> RESOLVED, changes -> REFINE, fail -> BLOCKED) carrying the full signed verdict, so a fail-closed gate proves the announcement is correctly derived and remote actors see the human's PASS/FAIL.
- **Rationale:** The reviewer's signed verdict ([[LBA-REQ-057]]) stayed local; the `lbabus` bus is how the planes coordinate, so a remote actor could not see that a human reviewed + PASSED a candidate. Announcing it makes the verdict a coordination event.
- **Fit criterion:** `buildVerdictBusPost` derives the semantic `lbabus` post (type/task/ref/priority) from a signed verdict record; the extension posts it from the VM after signing (best-effort) + the release CI posts it after `verify-visual-review`; the full signed verdict JSON is the message body.
- **Verification:** Run `node experiments/handoff-beacon/reviewerVerdict.selftest.mjs` (7/7); gated by `handoff-verdict`. Live: the ext 0.5.0 PASS verdict maps to a RESOLVED post on the extension-release-0.5.0 task.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0038]] -- reviewer verdict bus announcement, under the Handoff Beacon Protocol [[ADR-0035]])
- Statement: The system shall announce a signed reviewer verdict on the `lbabus` coordination bus with
  a semantic message type (pass -> RESOLVED, changes -> REFINE, fail -> BLOCKED) carrying the full
  signed verdict, so a fail-closed gate proves the announcement is correctly derived and remote actors
  see the human's PASS/FAIL.
- Rationale: The reviewer's signed verdict ([[LBA-REQ-057]]) stayed local (a file + the release-agreement);
  the `lbabus` bus (a GitHub Discussion the WIN + LINUX planes read) is how the actors coordinate, so a
  remote actor had no way to see that a human reviewed + PASSED (or blocked) a candidate. Announcing the
  verdict makes it an actionable coordination event -- the final tier of the Handoff Beacon Protocol.
- Acceptance Criteria:
  - `buildVerdictBusPost` derives the `lbabus post` from a signed verdict record `{ verdict, signOff }`:
    a SEMANTIC `type` by verdict (RESOLVED/REFINE/BLOCKED), `task` = `<component>-release-<version>`,
    `ref` = the candidate commit, `priority`; an unknown/malformed record fails safe to BLOCKED.
  - The message BODY posted is the FULL signed verdict JSON (`--message-file`), so the bus carries the
    verifiable `acg-human-signoff-v1` + `reviewer-verdict@1`, not just a summary.
  - The extension posts the verdict from the reviewer VM immediately after signing, BEST-EFFORT (a
    missing `lbabus` / GH token is logged, never thrown into the signing flow); the release CI posts it
    automatically after `verify-visual-review` (`post-verdict.mjs`, `continue-on-error`). Both derive
    the post from the same `buildVerdictBusPost`.
- Change Guidance: `buildVerdictBusPost` lives in the staged, gated `reviewerVerdict.mjs` (gate
  `handoff-verdict`, self-test 7/7); `src/extension.ts` (`busPostArgs` + `postVerdictToBus`) +
  `reviewer-workstation/post-verdict.mjs` + the `extension-release.yml` bus step are mapped in the RTM.
  This is the FINAL tier of the Handoff Beacon Protocol ([[ADR-0035]]). Authored under the
  singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0038]]
- **Tests:** [[T-058]]
- **RTM statement:** The system shall announce a signed reviewer verdict on the lbabus coordination bus with a semantic message type (pass -> RESOLVED, changes -> REFINE, fail -> BLOCKED) carrying the full signed verdict, so a fail-closed gate proves the announcement is correctly derived and remote actors see the human's PASS/FAIL.
- **Code references:**
  - [experiments/handoff-beacon/reviewerVerdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/reviewerVerdict.mjs)
  - [experiments/handoff-beacon/reviewerVerdict.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/reviewerVerdict.selftest.mjs)
  - [reviewer-workstation/post-verdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/post-verdict.mjs)
  - [src/extension.ts](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/src/extension.ts)
  - [.github/workflows/extension-release.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/extension-release.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0038]] reviewer verdict bus announcement (under [[ADR-0035]]): buildVerdictBusPost (in the staged reviewerVerdict.mjs) derives the semantic lbabus post (pass->RESOLVED/changes->REFINE/fail->BLOCKED, task <component>-release-<version>, ref=commit, priority) from a signed verdict record; the extension (busPostArgs + postVerdictToBus) posts it from the VM after signing best-effort + the release-CI Discussion announce was REMOVED under live-only ([[LBA-REQ-064]]/ADR-0044; the extension + post-verdict.mjs paths remain, now net-capable); the full signed verdict JSON is the message body (--message-file); gate handoff-verdict (selftest 7/7). Live: the ext 0.5.0 PASS verdict posts as a RESOLVED message on the extension-release-0.5.0 task.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
