# labview-benchmark-actor — Test Plan (part 10 of 10)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-117]] | [[LBA-REQ-117]] | Deterministic (offline, host-free) | Run `node test/frame-grab-times.mjs`: `parseFrameGrabTimeLine` takes `frame:N pts:P` lines as ffmpeg pads them, reads `P` as integer microseconds (not `pts_time`), gives `NOPTS` no time and skips `lba_frame=1`, blank and other lines; `FrameGrabTimesReader` on 16-byte reads joins lines split across reads, waits for an unfinished last line, skips a line over 1 KiB, answers a frame missing from the list as not listed, holds at most one read of lines, and fails a missing file when first asked, not when made; `FrameGrabStamper` on a fake clock maps ring frame k to listed frame k-1, accepts a time one microsecond after the previous one, and refuses, each with its reason and frame, a time not yet listed, with no time, before the previous frame's or equal to it, more than 50 ms after the clock or older than the allowed age (60 s plus two frame periods, `frameGrabMaxAgeMs`), accepts the limits themselves, then times every later frame by its arrival, closes the list once and calls `onFallback` once even when it throws. `node test/capture-platform.mjs`: with support the Windows and Xorg arguments carry `-copyts`, the metadata filter writing `frame-grab-times.txt` and `-enc_time_base 1/1000000` between the passthrough option and `-f image2pipe`, without it they are unchanged, and grab times without a passthrough option are refused; the support check needs the filter's `direct` option. `node test/extension-activation.mjs`: a ring with `frameTime` stamps each packet, stream header and mtime with that time and keeps `timingTicks64` the arrival, and a time that is not a number or a `frameTime` that throws leaves the arrival; a launch whose fake ffmpeg (8.1.2, with `direct`) lists grab times 3 s before the frames arrive, in its working directory (the run folder), times the packets, mtimes and `capture.json` `tMs` (0, 83, 166) by them and records `frameClock` `recorder`; one that lists nothing, or one time ahead of the clock, records `arrival` with the reason and the first frame and says so once in the Output; a Capture Desktop at one frame a minute keeps grab times 100 s old; an ffmpeg without `direct` keeps its arguments and records `arrival` with its reason, and one that prints no help (node) records `arrival` because ffmpeg did not say; GNOME Wayland records `recording`. `experiments/mprr-capture-ring/frame-clock` (offline Windows Sandbox, real gdigrab, a painted clock, about 20 s at a 12 fps maximum, through the compiled argument builder, ring and stamper) reports frame time minus painted time against p50 within 20 ms and p95 of its absolute value at most 40 ms, beside the arrival lag. **Stage 6 timing check (#20).** Stage 6 of the 2.0.0 release (Discussion #149) measures the frame lag of the operator's canonical capture, made while Desktop Execution Trace Toolkit (DETT) traced the VI runs, against #19's thresholds, with the tools in `experiments/dett-timing/`; the `dett-timing-selftest` gate runs their self-test over the public 1.6.7 trace (`fixtures/dett-1.6.7.det`) and synthetic frames. A `.det` is a .NET BinaryFormatter (MS-NRBF) stream and is never deserialized: `nrbf.mjs` reads its records as plain data and loads no type, and it refuses an input over 64 MiB, more than 1,000,000 records, nesting deeper than 64, a string over 1 MiB, an array longer than the bytes left, an unknown record type and a cut-off input, each with a typed error and its byte offset. Run the tools only in the offline Windows Sandbox (networking disabled), with the capture's run folder mapped read-only at `C:\capture`; frames and per-frame data stay in the Sandbox, and only the verdict JSON leaves it. Step 1: `node experiments\dett-timing\frame-tiles.mjs C:\capture --out C:\work\tiles.json` compares each frame with the one before it (gray as Pillow's `convert("L")`; a pixel changed when its level moves by more than 24, and a 64-px tile when at least 4 of its pixels did), keeps only the previous frame in memory and prints a summary without per-frame data. Step 2: `node experiments\dett-timing\crosscheck.mjs --tiles C:\work\tiles.json --det "C:\capture\<trace>.det"`, with the trace DETT saved in the run folder (`Main Application Instance.det` in 1.6.7), prints the verdict: the taskbar-clock tiles and the indicator tile it chose, matched and expected counts with min, p50, p95 and max, #19's thresholds at the capture's frame-rate setting (`captureMaxFps`; `fps` in 1.6.7) and PASS or FAIL for each. It exits 0 for PASS and 1 for a measured FAIL. It exits 2 for input it refuses or cannot measure, and the message names the cause and the remedy: no frame-rate setting (pass `--fps n` with the setting the capture ran at); no pair of consecutive frames, also inside `--window-ms` (widen the window or leave it out); no whole second inside the frames (a longer capture or a wider window); no run-close event inside the frames (check that DETT traced this capture); or no tile that meets the selection rule (use the overrides of step 3; the output lists the closest tiles as `candidates`). Step 3: check the chosen tiles against the screen, that is the taskbar clock of each monitor and the DETT indicator; tile r,c is the 64-px square at x = 64c, y = 64r of the frame. If a choice is wrong or missing, run step 2 again with `--clock-tile r,c` (once per clock) and `--indicator-tile r,c`; an override tile is measured, so one that matches nothing is a FAIL. `--window-ms from,to` keeps only the frames in that span; with `--window-ms 105000,165000` and each clock tile's `everyChange`, the 1.6.7 capture gives the hand-run statistics behind #19's 1.6.7 rows. Post only the JSON verdict to Discussion #149: it holds aggregates only, with no frame list, path or name. |
| [[T-118]] | [[LBA-REQ-118]] | Host-free (planned) + DIAdem check by hand | Planned ([[ADR-0097]]). With the registry read stubbed, assert `labviewBenchmarkActor.diademAvailable` and the visibility of both DIAdem Reviewer Station commands for: no `DIAdem.ToCommand` registration, a 32-bit registration only, a release that the pinned station's `diadem-support.json` does not name, a named release, and a platform other than Windows. Assert that no `DIAdem.ToCommand` object is created, no process starts, nothing of the license is read and nothing prompts or warns when the key is false. On a license holder's machine with a supported DIAdem, the commands appear; the check is recorded without data and is not a release gate. |
| [[T-119]] | [[LBA-REQ-119]] | Host-free (planned) + DIAdem check by hand | Planned ([[ADR-0097]]). With a fake station, open the latest and a picked synthetic, read-only capture: assert the station's entry command gets the run folder and the station root, every file of the run folder keeps its name, size and SHA-256 and none is added, and only the exit code and one line of cause are read back. Assert that an empty, relative, run-folder or inside-run-folder `labviewBenchmarkActor.drsStationRoot` is refused before the station runs, that a non-zero exit gives a one-line cause and a fix hint in a warning and the Output channel, and that no network call is made. The DIAdem VIEW result is checked by hand on a license holder's machine, recorded without data, and is not a release gate. |
| [[T-120]] | [[LBA-REQ-120]] | Host-free (planned) + DIAdem check by hand | Planned ([[ADR-0097]]). With a fake release server and a fake station: a set `labviewBenchmarkActor.requirementsSnapshot` is read and nothing is downloaded; an `ecosystem-requirements.json` whose SHA-256 matches its `SHA256SUMS` line reaches the station unchanged; a changed byte, a missing asset or `SHA256SUMS` line, an unreadable file, a `schema` other than `ecosystem-requirements@1` and an offline host are each refused with a one-line cause before the station runs. The Ecosystem Review layout, with `heuristic` on every level below L4, is checked by hand on a license holder's machine, recorded without data, and is not a release gate. |
| [[T-121]] | [[LBA-REQ-121]] | Host-free (planned) + package inspection | Planned ([[ADR-0097]]). With a synthetic archive and `drs-pin.json`: a matching archive runs; one changed byte in the archive, one changed byte in an unpacked station file, a missing file and a pin that names another archive are each refused with a one-line cause and the station does not run. At release, inspect the packaged VSIX: it holds the pinned DRS archive, whose SHA-256 equals the DRS release's `SHA256SUMS` line, and `drs-pin.json`, and no NI binary, help file, manual or licensed example. |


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

