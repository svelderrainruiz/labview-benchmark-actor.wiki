# LBA-REQ-141: Post-Stop NI trace inbox attachment

## Status

Planned

## Area

Windows capture evidence

## Statement

The extension shall attach the capture account's single DETT
text export (one `.txt` of any name) and single contiguous NI I/O Trace XML
family (`<base>.xml` and its `<base>.NNNNNN.xml` parts, any base name),
discovered as DRS discovers them, to its reserved stopped run without
changing source names or bytes, using verified no-overwrite publication.

## Rationale

#215 / epic #202 require post-Stop evidence without extending
measurement time, mixing runs or silently losing the last split ([[ADR-0102]]).

## Acceptance Criteria

- Before writers, reserve `%USERPROFILE%\NITraces` for the exact run and
  destination across windows/reloads; reject prior traces, never delete/move
  them. Lost ownership cannot authorize retry against a later run's inbox.
- End measurement immediately on Stop, then explicitly acknowledge finished
  writers. Track retryable pending/copied/abandoned attachment independently
  of stopped/failed workload state; block review/report completeness while
  pending or abandoned.
- Discover names as DRS does (operator decision on #215, 2026-12-08): exactly
  one top-level `.txt` (DETT, any name) and exactly one XML family of any
  base name, `<base>.xml` plus every contiguous `<base>.NNNNNN.xml` part from
  `000001`. Match extensions and bases case-insensitively, retaining original
  names and short final parts. Refuse missing/empty/duplicate/gapped sets,
  parts without their base, a second `.txt` or XML family, a part of another
  base, a `000000` part and any leftover `.det`, `.nitrace` or `.csv` export;
  ignore other files. No NI split-size configuration, multi-candidate
  selection or payload parsing.
- Use safe regular handles with no alias/reparse traversal, destination-volume
  staging, stable source set/length/SHA-256 verification and late-rollover
  detection. Publish the entire directory atomically without overwriting;
  identical verified retries are no-ops and any difference conflicts.
- Persist a run-local receipt outside NITraces; recover interruptions by
  verification, discard only owned staging, and enqueue one deduplicated
  normal check of the published run copy. A copied set is not a trace pass.
- Record integer minutes east of UTC at Start and Stop as
  `meta.utcOffsetMinutes` / `meta.stopUtcOffsetMinutes`, both or neither,
  through capture-meta and the builder. Keep changed offsets as evidence;
  never infer missing ones from a review host or file timestamps.
- Preserve legacy manual saves/Linux behavior. Enable the runner only with
  a compatible released DRS pin, and obtain native two-run VMware acceptance.

## Verification

Partial [[T-141]]: planner/manifest validation with DRS-parity
any-name discovery and Windows
interactive lifecycle offsets and station-root inbox/capture boundary controls
are implemented. Sibling inboxes do not mark the entire profile as a run;
actual capture origins and paths into/through NITraces remain excluded,
including canonical targets and junction routes ([[ADR-0102]]).
Actual copying, safe handles,
durable reservations/receipts, interruption/reload/ownership tests,
required-attachment gating and native acceptance remain **unimplemented**;
see [[ADR-0102]] and the full proposal. This requirement is not Proven.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Do not enable a Node path-check/copy/rename shortcut.
#206/#207 own runner integration; #208 consumes the incomplete-evidence gate.
DRS #103 is under review and does not authorize an unreleased LBA pin.

## TestID

[[T-141]]

## CodeRef

src/traceInbox.ts; src/captureOffsets.ts; src/captureAssemble.ts; src/extension.ts; src/traceCheck.ts; src/drsRuntime.ts; test/trace-inbox.mjs; test/extension-activation.mjs; test/drs-runtime.mjs; docs/architecture/adr/ADR-0102-trace-inbox-safe-collection-boundary.md

## RTM Status

Planned
