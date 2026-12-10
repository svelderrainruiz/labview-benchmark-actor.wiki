# LBA-REQ-134: Findings drafts from the pinned station are chosen and filed one by one

## Status

Planned

## Area

Issue filing

## Statement

The extension shall file a finished run's findings only from the
pinned station's `drs-findings-draft@1` drafts for that run, after the
developer chooses each finding and its target repository, and only through
the [[LBA-REQ-131]] to [[LBA-REQ-133]] pipeline.

## Rationale

DRS v0.3.0 drafts markers, timing gaps and failed or warned trace
checks read-only (`tools/draft-findings.ps1`), with stable fingerprints.
LBA owns the GitHub side (#204), so findings reach a public repository only
after the developer picks them and confirms each preview (#205, epic #233).

## Acceptance Criteria

- **File Findings from Run** (Windows) takes the latest completed capture,
  one the developer picks, or a programmatic `"latest"` or run ID. A run
  whose `capture.json` records no icon editor or actor-framework test or
  benchmark classification is refused before the station runs.
- **Open Capture in DIAdem Reviewer Station** records, per run folder, the
  validated station root once the station confirms the review opened, and
  clears that run's record before each new review starts; an earlier
  review that finishes later cannot replace the newer review's root. The
  station runs as `draft-findings.ps1 -RunFolder <run> -StationRoot
  <that root>` from the pinned release, never with the current
  `drsStationRoot` setting. A run without a recorded review, or whose root
  is missing or now resolves to another folder, is refused before the
  station runs; LBA never recovers the root from TDMS metadata. A release without that script
  says so and files nothing; a station refusal, a non-zero exit or any
  non-blank stderr output files nothing and shows the cause without local paths.
- The output is accepted only when it is exactly `drs-findings-draft@1`:
  known keys only, every draft for the run folder's name (`run-<uuid>`),
  each fingerprint equal to the first 16 hex digits of SHA-256 of
  `drs-finding/v1|<run>|<kind>|<locator>` (DRS's vectors are a fixture),
  no duplicate fingerprints, and every length within the schema. Anything
  else is refused and nothing is filed.
- The drafts are offered in a multi-select list with DRS's preselection
  (timing gaps and trace checks on, markers off). Each chosen draft then
  offers the four allowlisted repositories; marker and timing-gap drafts
  propose the run's recorded subject, trace-check drafts DRS's proposal.
  Escape skips that draft; a target outside the allowlist is refused.
- Each chosen draft becomes one evidence record (verdict, description,
  step and NI test IDs, times from capture start and UTC, durations,
  environment with the LBA and DRS versions, and trace excerpts only for
  trace checks) and goes through [[LBA-REQ-131]] to [[LBA-REQ-133]]: preview and
  confirmation, fingerprint search (an open match gets a comment),
  redaction, and the machine-SBOM gate, bound to the digest the run's
  capture Start recorded ([[LBA-REQ-142]]).
- The Output channel lists each draft's outcome (filed, commented,
  cancelled, skipped, refused with its cause, or unconfirmed when a write
  was sent but its result is unknown, so the developer checks GitHub
  before retrying) under a one-line summary.

## Verification

`test/finding-drafts.mjs` ([[T-134]]), `test/drs-runtime.mjs`
and `test/extension-activation.mjs`.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

DRS proposes LBA for marker and timing drafts because it
reads a run subject that LBA does not record; `defaultTarget` corrects
this from `meta.runClassification`. Attachments and screenshots remain
with #221.

## TestID

[[T-134]]

## CodeRef

src/findingDrafts.ts; src/drsRuntime.ts; src/extension.ts; test/finding-drafts.mjs; test/drs-runtime.mjs; test/extension-activation.mjs; docs/testing/test-plan.md

## RTM Status

Planned
