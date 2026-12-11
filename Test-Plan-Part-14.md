# labview-benchmark-actor — Test Plan (part 14 of 15)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-142]] | [[LBA-REQ-142]] | Deterministic (offline, host-free) | Run `npm run compile` then `node test/machine-sbom.mjs` (also in `npm test`). `machineSbomPath` is `%LOCALAPPDATA%\VITechnologies\ecosystem\sbom\machine.cdx.json` and undefined without an absolute LOCALAPPDATA. `checkMachineSbom` accepts a CycloneDX 1.5 document (with or without a UTF-8 BOM or `serialNumber`) and returns the lowercase SHA-256 of the exact bytes on disk; it refuses, in one line naming only `%LOCALAPPDATA%`, an unset LOCALAPPDATA, a missing file, a folder, empty or truncated JSON, a non-object, `bomFormat` other than `CycloneDX`, `specVersion` `1.4` or the number `1.5`, no `metadata`, no or a non-array `components`, a component without `name`, with type `bogus` or empty, or a non-object component, and a non-`urn:uuid` `serialNumber`. `machineSbomProvider(record)` reads the file at each call and throws a one-line `MachineSbomRefusal`; it refuses a missing, non-object, `absent` or digest-less record and a file whose digest is not the recorded one (stale), and reads the default path without a file argument; passed to `fileWithConfirmation` its digest is the previewed one, and a missing file refuses with zero GitHub requests. `regenerateMachineSbom` with a scripted VIPM CLI: two copies (icon editor and Actor Framework vipc locations) make exactly `vipm --json about` then one `vipm sbom <vipc> --format cyclonedx --schema-version 1.5 --product-name <copy> --output <file> --timeout 60` per copy, each killed 30 s after the CLI timeout; the combined file is valid, has the VIPM tools, lists a shared package once, renames a clashing bom-ref in the later copy (all bom-refs unique), keeps each copy's dependencies under the `lba-machine` root and leaves no work folder; the record carries status, time, digest and edition and no path, and the provider accepts it. Two simultaneous Starts in one process serialize: both are present with different digests, the file has the second, and the first record is refused as stale. A separate process holding the lock (`machineSbomLockName`) past `lockWaitMs` leaves the SBOM absent without a VIPM call and the other file alone; after that process is killed the next Start rebuilds. Two separate processes rebuilding at once never overlap their VIPM calls and both record valid generations. Two copies in folders of the same name get `<name>` and `<name>-2`, and two identical products stay two components with separate dependency rows. An uncreatable folder, an undeletable previous SBOM and a failed rename leave it absent. `combineCycloneDx` handles components without bom-refs, a missing product and legacy tool arrays; `vipmRunner` passes through the exit code and stdout, kills at the timeout and returns null when the command cannot start. With no or empty copies (no VIPM call), relative or non-string copies, a copy with no or two vipc files, LOCALAPPDATA unset, `vipm --json about` exiting 6 (Community) or unable to start or timing out, a Community edition, an unreadable edition, or `vipm sbom` exiting 6, 14 or 124, killed at the timeout, writing nothing or a non-1.5 document, the previous SBOM is removed, the record is `absent` with a one-line reason (and the exit code), the provider refuses and nothing is left behind. `test/extension-activation.mjs` (synthetic LOCALAPPDATA) shows Start still captures with no copies configured and records `machineSbom.status` `absent` in `capture-meta.json` and `capture.json`, with the Output line. #247: `ecosystemInstallerFiles` derives `filing.json` and `sbom\inventory.cdx.json` under `%ProgramData%\VITechnologies\ecosystem` (`ProgramData` or `PROGRAMDATA`; undefined when empty or relative). With an empty setting, the copies come from `filing.json` `pluginsCopies`; a non-empty setting is used without reading it. A missing `filing.json`, `%ProgramData%` unset, non-JSON, another schema or a non-object, an empty or relative `pluginsCopies`, a folder in its place, or a file over 1 MiB leaves the SBOM absent with zero VIPM calls. When copies come from `filing.json`, a missing inventory is absent with an install hint and zero VIPM calls; an explicitly non-empty setting works without an inventory, also when a valid `filing.json` lists other copies (only the setting's copies are built). An inventory that is a folder, is not JSON, is CycloneDX 1.4, has no components, or has a `metadata.component` that is a string or has an invalid type or no name is absent with zero VIPM calls; a valid inventory is merged (its kit is a root dependency, its components listed after the vipc packages, its clashing bom-ref renamed `copy-2:`) and the result validates. Subject 5 adds `lba-subject:labview-benchmark-actor` and `lba-subject:diadem-reviewer-station` (with the `SHA-256` hash) as root dependencies; a taken bom-ref becomes `lba-subject-2:<name>`; a subjects reason (unreadable DRS pin) is absent with zero VIPM calls, and an upper-case digest or an empty version is absent. #259: `ecosystemInstallerFiles` also derives `receipts\detection.json`. With installer copies or a merged inventory, the receipt is read before any VIPM call: `prerequisitesMet` false with each of `vipm-absent`, `vipm-not-pro`, `labview-absent` and `labview-activation-not-proven` is absent with `the filing kit found: <reason>` (several are named in the kit's order); a reason the kit does not define (a path) is never echoed; `prerequisitesMet` true with a reason listed, the string `true`, false with no reasons, no `refusalReasons` or no `capabilities` is absent; a missing receipt is absent with an install hint; not JSON, `ecosystem-filing-detection@2`, an array, over 1 MiB or a folder is absent; all with zero VIPM calls. An explicit setting with a merged inventory also needs a met receipt; an explicit setting without an inventory never reads it (an unmet or non-JSON receipt stays present); a met receipt is present. #263: with copies from `filing.json` and a met receipt, `filingJson.state` `not-written` is absent with `<receipt> records that the filing kit did not write filing.json (no-plugins-copy-ready)`, naming only that reason (none, or a path, gives the sentence without it); a missing `filingJson`, a string, no `state`, `Current` or `written` is absent with `<receipt> does not record that the filing kit wrote filing.json`; unmet prerequisites are named first; all with zero VIPM calls. Listed copies, with or without a merged inventory, stay present with a `not-written` receipt. `node test/drs-pin.mjs`: `readDrsPinIdentity` returns the shipped pin's version and digest and rejects an invalid pin or one whose archive name does not match its version. #251: in `startCaptureLaunch` (checked on the source), the single `regenerateMachineSbom` call comes after `preflightCapturesRoot`, `resolveFfmpegChecked`, `armTraceInbox` and `ffmpegPipeCaptureArgsForPlatform`, and before the record is written to `capture-meta.json`, so a refused Start leaves the previous SBOM and run record untouched. On the laptop (not in CI): VIPM 26.3.2 Pro built a 24-component SBOM from the two copies' vipc files, and `VIPM_COMMUNITY_EDITION=1` left it absent (exit 6). Native filing acceptance is pending (#205/#208). |


[[T-141]] also regresses the chained-junction bypass reported in PR #219
(discussion r4841707776): an inbound alias lands at, or below, an unregistered
historical run's NITraces outside the account inbox/configured capture roots;
an outbound junction then escapes to an external station. Both indirect
routes and their direct counterparts are refused, the external station and
legitimate profile sibling remain allowed, and synthetic trace bytes are unchanged.
The regression was observed failing before the canonical-prefix ancestry fix.


### Live DETT and I/O Trace demonstration

The operator designated this workload and setup for the [[T-122]] and [[T-126]] laptop demonstrations (grant G26,
6 December 2026):

- **Workload:** NI's example `Serial Write and Read on Two Ports.vi`, opened from `examples\Instrument IO\Serial\`
  in the LabVIEW 2026 installation under test. Its NI-VISA serial calls give I/O Trace content, and its VI
  execution gives DETT content.
- **Serial pair:** a FabulaTech Virtual Serial Port pair joins COM5 and COM6. Both ports must be present.
  `VISA Resource (write)` is COM5 and `VISA Resource (read)` is COM6. The workload sets them for each run and
  never saves the example ([[LBA-REQ-124]]).
- **Bitness:** the demonstration runs once on 32-bit and once on 64-bit LabVIEW 2026. Each run reads that
  installation's VI Server port from its own `LabVIEW.ini` ([[LBA-REQ-124]]). On the laptop the two installations
  used different ports, and the assignment changed between checks ([[ADR-0098]]).
- **Safe startup:** each run requires [[LBA-REQ-127]]'s confirmation from separately authorized preparation
  before either I/O Trace launch. Do not start an unprepared instance merely to discover its startup options;
  the requirements themselves grant no permission for preparation or possible launch-time recording.
- **Data boundary:** the example stays in the NI installation. The demonstration does not copy, attach or
  publish the example or its traces; it records verdicts and counts only.


## Browser / UI validation

- The cursor and picture-panel behavior is verified in a real browser
  (headless is acceptable) over a synthetic run result, mirroring the parent
  repo's preview-viewer harness practice — assert cursor tracking, keyboard
  paging, synchronized picture updates, and the no-frame state, not just
  Node-level logic. `[Assumption]` browser harness stays out of hosted CI (it
  ships as a maintainer harness), consistent with `vi-history-suite`.


## Test coverage (PR Coverage Gate)

Test coverage is measured with **c8** (V8 coverage) and enforced by the **PR Coverage Gate**
(`.github/workflows/coverage.yml`, status context `PR Coverage Gate / coverage`): `npm run test:coverage`
runs the suite under c8, emits a **Cobertura** `coverage/cobertura-coverage.xml` (the retained coverage
artifact), and FAILS below the line-coverage **threshold** (fail-under). The thresholds are parametrized in
`coverage-thresholds.json` (the single knob) and RATCHET upward gradually -- `npm run coverage:bump` raises
each floor toward the measured coverage by at most `step`, capped at `target`, and never lowers a floor.
Adoption floors: lines/statements 70%, functions 58%, branches 45% (measured 73/73/62/49%). Gated locally by
`coverage-artifact-meets-floor` in `verify-local-gates`.


## Local CI/CD verification (local gate)

Local CI/CD **is** testing for this package: the retained experiment receipts
and the RTM `Proven` evidence are re-validated by a real, re-runnable pass/fail
gate rather than trusted as static files.

- **Gate:** `node experiments/verify-local-gates.mjs` (dependency-free ESM). It
  asserts the bus-prototype receipt is green (12/12), the OCR-primitive engine
  is available with byte-exact readback, the shared retained inputs
  (`ground-truth-ledger.json`, `surface-metadata.json`) are present, every
  RTM `Proven` row cites an existing evidence path, and the CPU/RAM/disk
  resource-usage correlation receipt is green ([[LBA-REQ-011]]). Exit code is
  non-zero on any failure.
- **Cross-platform by design.** The seeded workflow
  `.github/workflows/lba-local-gates.yml` runs the gate on **both** a
  `linux-native` and a `windows-native` runner. That parity is the near-term
  horizon — linux-native mirroring the same mprr **ring-buffer** read/replay
  capability windows-native has (best effort). The ring-buffer read/replay path
  is already cross-platform (the mprr `ReviewCaptureTransportReader` targets
  `net8.0` plain, build-proven on windows-native); only surface render and the
  `Windows.Media.Ocr` image-derived-timing production remain windows-bound.
- The workflow is **dormant** while the package is a subtree and activates at
  the standalone repository root ([[LBA-REQ-008]], `docs/cm/cm-plan.md` move step 2).


## Wiki canonical test pages (evidence adapter)

The `Wiki Canonical Test Pages` CI job turns the real execution results into `rsr/test-evidence@1` evidence so
that a wiki test page can be canonical. It adds no tests and skips none. `node scripts/wikiEvidence.mjs` runs
`node experiments/verify-local-gates.mjs` and each `node <file>` step of `npm test` once, at the current commit:
every gate is a case of `experiments/verify-local-gates.mjs`; every tracked script a gate launches (recorded at run
time by `scripts/wikiEvidenceTrace.mjs`, not guessed from the source) is a case of that script, passing only when its
gate passed; each `npm test` step is one case that passes when the process exits 0. `observations.py evidence
--format jest-json` converts the report, and `python3 scripts/check_wiki_canonical.py` builds the wiki twice from
`docs/` with the canonical block of `.wiki-canonical.json` (merged into `.wiki-generator.json` at run time, so the
`wiki-vault` gate and `wiki-publish` keep generating without evidence), and requires identical output, no
placeholder page and `observations.py check` passing.

A test page is canonical only when a file in the `CodeRef` of a requirement that links it ran and passed at the
same commit and no such file failed. A page whose requirements name no file that ran stays a stub: for example
a verifier script that no gate launches, a receipt, a document, or a Planned or Superseded requirement. The
evidence is execution evidence at a commit on one platform (linux-x64); it does not say the extension is verified,
and the lanes in `docs/testing/not-executed.json` are not run.

`wiki-publish` runs the same adapter and checks before it checks out the wiki, publishes with
`scripts/check_wiki_canonical.py --out .wiki`, and compares a fresh clone of the published wiki with the canonical build
from the same evidence (`--check-dir`); a failing gate, test or check stops the job before anything is published.

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

