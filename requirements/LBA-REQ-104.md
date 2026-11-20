# LBA-REQ-104: Fork wiki submissions are verified as data

## Status

Proven

## Area

Information for users / security ([[ADR-0091]])

## Statement

The system shall verify a fork's wiki-submission issue against upstream's
own test definitions, treating fork content strictly as data, and label it
attested or not-attested, with a partner allow-list, held outside the repository, that rejects everything while unset or empty.

## Rationale

Forks publish their own wikis; only evidence that upstream re-verified
without running fork code may be called attested (#112).

## Acceptance Criteria

- `scripts/wiki_submission.py` first authorizes the fork owner (listed in the allow-list
  held in an Actions secret) and the author (the owner or a public org member), with one
  undifferentiated failure outcome, then parses the body strictly, fetches evidence bytes at the
  pinned fork commit, enforces size caps, recomputes sha256 and checks test ids against
  upstream's test files.
- The ingest workflow's verify job is read-only; its report job only labels and posts a
  fixed comment.

## Verification

`node test/wiki-submission.mjs` ([[T-104]]).

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-104]]

## CodeRef

scripts/wiki_submission.py; scripts/wiki-submission.schema.json; .github/workflows/wiki-submission-ingest.yml; test/wiki-submission.mjs; test/wiki_submission_test.py; docs/architecture/adr/ADR-0091-verify-fork-wiki-submissions-as-data.md

## RTM Status

Proven
