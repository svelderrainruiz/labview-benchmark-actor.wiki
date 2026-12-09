# LBA-REQ-121: One pinned DIAdem Reviewer Station release is checked before each run

## Status

Planned

## Area

DIAdem Reviewer Station entry ([[ADR-0097]]; G25)

## Statement

The extension shall carry one pinned DIAdem Reviewer Station release named by version and SHA-256 in `drs-pin.json` and refuse to run a station whose bytes do not match.

## Rationale

One install gives a license holder the station at a version tested with that LBA, while DRS keeps
its own repository and releases (ecosystem SYS-REQ-073; discussion #25, D14; DRS [[ADR-0016]], [[ADR-0017]]).
Carrying the release, instead of downloading it at first use, needs no network and keeps one trust path for
the bytes.

## Acceptance Criteria

- The VSIX holds one DRS release archive, byte for byte as the DRS release published it, and `drs-pin.json`,
  which names the DRS repository, the release version, the archive's file name and its SHA-256. That SHA-256
  equals the archive's line in the DRS release's `SHA256SUMS`.
- Before each run of the station, the extension checks the archive against the pin and every station file it
  runs against the archive. A changed byte, a missing file or a pin that names another archive is refused with
  a one-line cause, and the station does not run.
- The VSIX holds no NI binary, help file, manual or licensed example, and no code that unlocks, checks or
  bypasses a license.
- The first pin is DRS v0.1.0. The pin moves only after a DRS release, and the archive and `drs-pin.json` are
  replaced together. LBA 3.0.1 pins DRS v0.2.0 (#195); LBA 3.1.0 pins DRS v0.3.0 (#216).

## Verification

Planned. `npm test` with a synthetic archive and pin: a matching archive, one changed byte in
the archive, one changed byte in an unpacked station file, and a pin that names another archive ([[T-121]]). At
release, the packaged VSIX's file list is inspected for the archive, `drs-pin.json` and the absence of NI
content.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-121]]

## CodeRef

docs/architecture/adr/ADR-0097-diadem-reviewer-station-entry.md; docs/requirements/srs.md; src/drsPin.ts; src/zip.cjs; scripts/stage-runtime.mjs; test/drs-pin.mjs; test/drs-runtime.mjs

## RTM Status

Planned
