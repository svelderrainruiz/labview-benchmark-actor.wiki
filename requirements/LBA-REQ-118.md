# LBA-REQ-118: DIAdem is detected without starting it or reading its license

## Status

Planned

## Area

DIAdem Reviewer Station entry ([[ADR-0097]]; G25)

## Statement

The extension shall detect whether a 64-bit DIAdem release that the pinned DIAdem Reviewer Station supports is installed and set `labviewBenchmarkActor.diademAvailable`, without starting DIAdem or reading its license.

## Rationale

The operator's grant G25 ([svelderrainruiz/ecosystem-ops#56](https://github.com/svelderrainruiz/ecosystem-ops/issues/56)) brings the DIAdem Reviewer Station
(DRS) to DIAdem license holders through LBA 3.0.0. DIAdem and the NI License Manager enforce the license, so
LBA only detects DIAdem and offers the station where it can run (ecosystem SYS-REQ-071; discussion #25, D13;
DRS [[ADR-0017]]).

## Acceptance Criteria

- Detection runs on Windows at activation. It reads only the 64-bit registry view: the registration of the
  `DIAdem.ToCommand` ProgID and the version of the DIAdem it registers.
- It compares that version with the releases that the pinned station's `diadem-support.json` names, and sets
  the context key `labviewBenchmarkActor.diademAvailable` to true only for a named release.
- It creates no `DIAdem.ToCommand` object, starts no DIAdem process and reads nothing of the license.
- The key is false on Linux, macOS and Codespaces, and when the registration is absent, unreadable or names a
  release that the station does not support.
- While the key is false, both station commands are hidden from the Command Palette and every menu, and
  nothing prompts or warns.

## Verification

Planned. `npm test` with the registry read stubbed: no registration, a 32-bit registration only,
an unsupported release, a supported release and a platform other than Windows. Each case asserts the key, the
commands' visibility, that no process starts and that nothing prompts ([[T-118]]). A check by hand on a license
holder's machine with a supported DIAdem is recorded without data; no release gate needs DIAdem.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-118]]

## CodeRef

docs/architecture/adr/ADR-0097-diadem-reviewer-station-entry.md; docs/requirements/srs.md; src/drsRuntime.ts; src/extension.ts; package.json; test/drs-runtime.mjs

## RTM Status

Planned
