# LBA-REQ-120: The ecosystem's requirements open in the DIAdem Reviewer Station

## Status

Planned

## Area

DIAdem Reviewer Station entry ([[ADR-0097]]; G25)

## Statement

The extension shall offer **Review Ecosystem Requirements in DIAdem**, which opens a requirements snapshot in the station's Ecosystem Review: the file named by `labviewBenchmarkActor.requirementsSnapshot` when it is set, else the latest ecosystem release asset `ecosystem-requirements.json` whose SHA-256 matches that release's `SHA256SUMS`.

## Rationale

G25 asks that a reviewer can see each ecosystem repository's requirements status and API
confidence level. One builder computes them. Each ecosystem release carries a public snapshot whose SHA-256 is
in `SHA256SUMS` (ecosystem SYS-REQ-067), and the concentrator builds a local one, private repositories
included, that stays on the operator's laptop (SYS-REQ-070). The station only shows a snapshot
(DRS [[ADR-0018]]).

## Acceptance Criteria

- When `labviewBenchmarkActor.requirementsSnapshot` is set, the extension reads that local file and downloads
  nothing.
- Otherwise it downloads, without credentials, the asset `ecosystem-requirements.json` and `SHA256SUMS` of the
  latest release of github.com/svelderrainruiz/ecosystem into its global storage. It uses the asset only when
  its SHA-256 matches its line in `SHA256SUMS`.
- A mismatch, a missing asset or line, an unreadable file and a `schema` other than `ecosystem-requirements@1`
  are each refused with a one-line cause before the station runs. A failed download names the setting as the
  fix.
- The extension runs the pinned station's `tools/open-requirements.ps1 -Snapshot <file> -StationRoot <root>`
  (DRS-REQ-022), with `labviewBenchmarkActor.drsStationRoot` as the root, and reads back only its exit code
  and its one line of cause.
- The extension passes the snapshot to the station unchanged and computes no status or level. The station
  shows every confidence with its label: `heuristic` below L4.
- Nothing is written into a run folder, and nothing is sent but the download requests.

## Verification

Planned. `npm test` with a fake release server and a fake station: a set setting with no
download, a matching asset, a changed byte, a missing `SHA256SUMS` line, an unknown schema and an offline host
([[T-120]]). The Ecosystem Review layout and its labels are checked by hand on a license holder's machine and
recorded without data; no release gate needs DIAdem.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-120]]

## CodeRef

docs/architecture/adr/ADR-0097-diadem-reviewer-station-entry.md; docs/requirements/srs.md; src/drsRuntime.ts; src/extension.ts; package.json; test/drs-runtime.mjs

## RTM Status

Planned
