# LBA-REQ-132: A finding or report already open is commented on, not filed again

## Status

Planned

## Area

Issue filing

## Statement

The extension shall offer a comment on the open issue of the
target repository that contains the visible line
`LBA fingerprint: <fingerprint>`, instead of a new issue, whenever one
exists; each issue it files ends with that line.

## Rationale

Operator decision 3 (#204; [[ADR-0105]]).

## Acceptance Criteria

- The fingerprint is 16 lowercase hex digits; a body that already has a
  fingerprint line is refused.
- The search lists every open issue of the target (`state=open`, 100 per page,
  at most 10 pages), skips pull requests and matches the exact whole line.
  The REST list is used instead of the search index, which lags new issues.
- A match previews and offers only the comment on the lowest-numbered match,
  or cancel. Closed issues do not block a new issue.
- A failed or malformed listing, or more than 1,000 open issues, refuses
  before the preview with a one-line reason (fail closed).
- The listing is repeated after confirmation; if the duplicate changed while
  the preview was open, filing is refused with zero writes. A second filing
  of the same target and fingerprint while one is open is refused.

## Verification

`test/issue-filing.mjs` ([[T-132]]).

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-132]]

## CodeRef

src/githubIssueWriter.ts; src/issueFiling.ts; test/issue-filing.mjs; docs/architecture/adr/ADR-0105-issue-filing-pipeline.md; docs/testing/test-plan.md

## RTM Status

Planned
