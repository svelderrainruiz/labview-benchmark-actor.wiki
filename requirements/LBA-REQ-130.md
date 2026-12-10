# LBA-REQ-130: Issues are filed only on the four allowlisted repositories

## Status

Proposed

## Area

Issue filing

## Statement

The extension shall create issues and comments only on
`labview-benchmark-actor-plugins/labview-icon-editor`,
`labview-benchmark-actor-plugins/actor-framework`,
`labview-benchmark-actor-plugins/diadem-reviewer-station` and
`svelderrainruiz/labview-benchmark-actor`, and refuse every other
target, including every `ni` repository, before sending any GitHub request
that writes.

## Rationale

The copies are frozen, permanent homes for these issues; a report
or finding must never reach ni (#203, epic #202 operator decision 1).

## Acceptance Criteria

- One code constant holds the four exact case-insensitive owner/name pairs.
  No prefix/substring match, trimming, URL decoding, configurable allowlist
  or bypass; malformed targets, look-alikes and foreign forks are refused.
- Immediately before every issue or comment write, resolve the requested
  target using `GET /repos/{owner}/{repo}`. Require HTTP 200 and a string
  `full_name` that equals the requested pair without regard to case.
  Renames, transfers, different allowed names, invalid responses and failed
  resolution produce a one-line refusal and zero write requests.
- Each write method takes the current confirmed target, checks it anew and
  resolves it anew; an earlier success cannot authorize an edited preview
  target or a target whose remote name changed. Redirects are disabled on
  GET and POST; no write retry follows a redirect or uncertain outcome.
- GitHub drops labels silently when the account lacks push access. An
  issue with labels is therefore refused before the POST unless the
  resolution reports `permissions.push`. A created issue that lacks a
  requested label is reported by number as an error and never re-filed.
- Each allowed repository actually receives the intended fake issue/comment
  POST after a successful GET in host-free tests; refusals send zero writes.
  Reads of `ni/actor-framework` remain possible with no POST/PATCH/PUT to ni.

## Verification

`test/github-issue-writer.mjs` ([[T-130]]), through an injected
recording transport; no network or customer payloads.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Keep this slice to the reusable boundary ([[ADR-0101]]). Preview/confirmation, account
identity, evidence handling, dedup and filing commands are later issues;
this requirement does not claim their UI or live acceptance.

## TestID

[[T-130]]

## CodeRef

src/githubIssueWriter.ts; test/github-issue-writer.mjs; docs/architecture/adr/ADR-0101-issue-write-target-boundary.md; docs/testing/test-plan.md

## RTM Status

Proven
