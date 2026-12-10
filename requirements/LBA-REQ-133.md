# LBA-REQ-133: Public evidence is limited, redacted and previewed, and needs the machine's SBOM

## Status

Planned

## Area

Issue filing

## Statement

The extension shall put in a filed issue or attachment only the
evidence fields of operator decision 7, with local paths and user names
redacted and screenshots limited to LabVIEW and icon editor or
actor-framework windows, and only for runs whose capture recorded an icon
editor or actor-framework test or benchmark run at Start, and only when a
valid SBOM exists for the run's machine;
any other run is refused for public repositories.

## Rationale

All four targets are public, so decision 7 is a scoped exception
to the metadata-only rule. On 10 Dec the operator decided that filing is
refused until a valid SBOM exists for the run's machine, the SBOM stays
local, and public issues get only a reviewed summary and its digest (ops #78).

## Acceptance Criteria

- Capture Start records `labviewBenchmarkActor.runClassification` (default
  `none`; otherwise an icon editor or actor-framework test or benchmark
  run) in `capture-meta.json`, which assembly copies into `capture.json`.
  Filing reads that recorded value for the run (operator, 10 Dec) and
  refuses before any request when it is missing, unreadable, `none` or
  unknown, or differs from the request's subject and purpose. The request's
  subject and purpose are shown in the preview.
- The body is built only from decision 7's fields: verdict and one-line
  description (required), step and NI test IDs, labelled times and
  durations, the LabVIEW, OS and commit environment, and at most 5 DETT or
  NI I/O Trace excerpts of at most 40 lines and 4,000 characters each.
  Free text, unknown fields and over-limit values are refused.
- Title, body and run ID are redacted before the preview: `file://` URIs,
  Windows drive, forward-slash, drive-relative and UNC paths, `~` and
  POSIX absolute paths, also inside Markdown code, become
  `<local path>`, as do drive-relative `C:dir` and `~user/` paths. Each
  path is redacted to the line end, because spaces, quotes, apostrophes,
  backticks, `|` and extension-like text can be part of a name.
- Every field but the fenced excerpts is escaped so it renders as plain
  text: no image, link, HTML, mention or issue reference (`@` and `#`
  become fullwidth `＠` and `＃`). A body over
  GitHub's 65,536 characters, or a title over its 256, is refused before
  any request. A root or drive followed by spaces starts a path when a
  later separator is attached to a name (`/ Secret Client/x`), and so
  does `scheme:///` with an empty host. The OS user names and the GitHub login become
  `<user>`.
- Attachments and screenshots are refused while #221 holds, so the preview
  lists none and none can be uploaded.
- Without a machine-SBOM check, or when it fails or returns anything but a
  lowercase SHA-256, filing is refused before any request. The body carries
  only `LBA machine SBOM: sha256:<digest>`.
- The check runs again after confirmation; if it now fails or returns a
  different digest than the preview showed, filing is refused with no write.

## Verification

`test/issue-filing.mjs` ([[T-133]]), redaction corpus and refusals.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

The machine-SBOM provider is [[LBA-REQ-142]] (`machineSbomProvider`);
screenshot transport comes from #221, which is not claimed here.

## TestID

[[T-133]]

## CodeRef

src/issueFiling.ts; test/issue-filing.mjs; docs/architecture/adr/ADR-0105-issue-filing-pipeline.md; docs/testing/test-plan.md

## RTM Status

Planned
