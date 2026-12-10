# LBA-REQ-131: Every issue is previewed and confirmed, and filed as the VS Code GitHub account

## Status

Planned

## Area

Issue filing

## Statement

The extension shall create an issue or comment, as the GitHub
account signed in to VS Code, only after showing the developer its target,
title, labels, body and every attachment and receiving the developer's
explicit confirmation for that issue or comment.

## Rationale

Issues on the public copies are permanent and carry the
developer's name (#204, epic #202 operator decision 2; [[ADR-0105]]).

## Acceptance Criteria

- `fileWithConfirmation` builds one frozen preview and calls the confirm step
  once per issue or comment; only `confirm` writes, and it writes the frozen
  preview's target, title, labels and body, not the caller's request.
- The VS Code confirm step shows the preview in a read-only document, waits
  for a non-modal `Review complete` so the whole preview can be scrolled,
  then asks in a modal whose only action names the target or `#n`;
  dismissing either step cancels. Confirmations run one at a time and name
  the fingerprint.
- The only credential is `vscode.authentication.getSession('github',
  ['public_repo'], { createIfNone: true })`. A missing or declined session
  refuses with zero requests; no token is read from settings, environment,
  disk or the gh CLI.
- Every request and a check after confirmation use the account shown in the
  preview; a different account refuses with zero writes.
- Every field of the request is copied before the first await, so editing
  the caller's request at any later point changes nothing written.

## Verification

`test/issue-filing.mjs` ([[T-131]]), fake auth and fake transport.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

File Findings from Run (#205, [[LBA-REQ-134]]) calls the pipeline
and can write publicly; #208 will call it too. Native end-to-end filing is not
yet accepted.

## TestID

[[T-131]]

## CodeRef

src/issueFiling.ts; src/issueFilingVsCode.ts; test/issue-filing.mjs; docs/architecture/adr/ADR-0105-issue-filing-pipeline.md; docs/testing/test-plan.md

## RTM Status

Planned
