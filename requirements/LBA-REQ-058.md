# LBA-REQ-058: Handoff Beacon -- reviewer verdict bus announcement

## Status

Proven

## Area

Deployment / agentic ([[ADR-0038]] -- reviewer verdict bus announcement, under the Handoff Beacon Protocol [[ADR-0035]])

## Statement

The system shall announce a signed reviewer verdict on the `lbabus` coordination bus with
a semantic message type (pass -> RESOLVED, changes -> REFINE, fail -> BLOCKED) carrying the full
signed verdict, so a fail-closed gate proves the announcement is correctly derived and remote actors
see the human's PASS/FAIL.

## Rationale

The reviewer's signed verdict ([[LBA-REQ-057]]) stayed local (a file + the release-agreement);
the `lbabus` bus (a GitHub Discussion the WIN + LINUX planes read) is how the actors coordinate, so a
remote actor had no way to see that a human reviewed + PASSED (or blocked) a candidate. Announcing the
verdict makes it an actionable coordination event -- the final tier of the Handoff Beacon Protocol.

## Acceptance Criteria

- `buildVerdictBusPost` derives the `lbabus post` from a signed verdict record `{ verdict, signOff }`:
  a SEMANTIC `type` by verdict (RESOLVED/REFINE/BLOCKED), `task` = `<component>-release-<version>`,
  `ref` = the candidate commit, `priority`; an unknown/malformed record fails safe to BLOCKED.
- The message BODY posted is the FULL signed verdict JSON (`--message-file`), so the bus carries the
  verifiable `acg-human-signoff-v1` + `reviewer-verdict@1`, not just a summary.
- The extension posts the verdict from the reviewer VM immediately after signing, BEST-EFFORT (a
  missing `lbabus` / GH token is logged, never thrown into the signing flow); the release CI posts it
  automatically after `verify-visual-review` (`post-verdict.mjs`, `continue-on-error`). Both derive
  the post from the same `buildVerdictBusPost`.

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

`buildVerdictBusPost` lives in the staged, gated `reviewerVerdict.mjs` (gate
`handoff-verdict`, self-test 7/7); `src/extension.ts` (`busPostArgs` + `postVerdictToBus`) +
`reviewer-workstation/post-verdict.mjs` + the `extension-release.yml` bus step are mapped in the RTM.
This is the FINAL tier of the Handoff Beacon Protocol ([[ADR-0035]]). Authored under the
singular-requirement directive (one `shall`).

## TestID

[[T-058]]

## CodeRef

experiments/handoff-beacon/reviewerVerdict.mjs; experiments/handoff-beacon/reviewerVerdict.selftest.mjs; reviewer-workstation/post-verdict.mjs; src/extension.ts; .github/workflows/extension-release.yml; experiments/verify-local-gates.mjs

## RTM Status

Proven
