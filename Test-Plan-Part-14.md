# labview-benchmark-actor — Test Plan (part 14 of 14)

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


## Entry / exit criteria (29119-2)

- **Entry:** the run-result schema and bus message schema are frozen for the
  slice under test.
- **Exit:** every `LBA-REQ` under the slice has a passing deterministic test;
  the local CI/CD gate (`experiments/verify-local-gates.mjs`) is green on both
  runners; the deterministic-logic suites enforce a line-coverage **threshold**
  of at least 75% (`fail-under` 75% in local CI/CD) once the actor logic is
  implemented; transport and deployment items are validated on the real targets
  and recorded as maintainer evidence.

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

