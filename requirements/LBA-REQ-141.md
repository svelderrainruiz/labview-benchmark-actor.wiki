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
  verification, delete only what the current attempt created (never an
  earlier attempt's staging or temporary receipt, which is kept and
  reported), admit one collection attempt per run folder at a time within
  one Windows session, the same session ID (console or RDP session): an
  overlapping attempt is a retryable `busy` that lists, creates and changes
  nothing, and after `io-error` with unconfirmed cleanup the caller does not
  retry until the helper's exit is confirmed; and enqueue one deduplicated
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
The Windows collection transaction (`src/traceCollect.ts`, [[ADR-0103]]) is
implemented as an exported API: a Windows PowerShell 5.1 `Add-Type` helper
with held handle-relative reparse-refusing paths, read-share-only sources
snapshotted as each is opened (`busy`), staging/verification on the run volume (the published folder is
listed again after hashing and once more immediately before the receipt
rename; a file present at either listing is `conflict` and left in place;
published members stay open read-shared only until the
receipt is committed, so a writer, rename or delete of a member in that
window is refused and the receipt's digests are the committed bytes, while
membership is guaranteed only as of that last listing: an entry created
after it is not prevented and, if it persists, makes a retry or recovery
`conflict`, though a retry does not prove that a transient entry never
existed; a member
already open in another program is `conflict` with no receipt, on first
publication and on a retry or recovery alike), withdrawal and staging
cleanup that delete only objects this attempt's helper created (each
re-checked by name and recorded file identity on its deletion handle),
leaving a folder that holds anything else, or whose ownership check fails,
in place as `conflict`; an earlier attempt's staging folder or temporary
receipt is never opened, emptied or deleted but reported by name as
`leftovers` once Node has received a valid `opened` (every match, never
truncated, `[]` when there are none; omitted on a result that ended before
it, which is not proof that the run folder holds none; each attempt uses a
fresh generation, and an attempt that could add a fifth is refused as
`conflict`), run admission of one attempt per run folder (a named
`Local\` mutex keyed by the run folder's volume serial and file ID read from
its held handle, so other spellings of the folder share it; taken before
anything is listed and held until the terminal reply; an overlapping attempt
is `busy` with nothing listed, created or changed, an abandoned one is taken
over, so the leftover limit holds for the run; the scope is one Windows
session, the same session ID (console or RDP session; `Local\` separates
session IDs, not logons, per
[Kernel object namespaces](https://learn.microsoft.com/en-us/windows/win32/termserv/kernel-object-namespaces)):
attempts in other sessions are out of scope, while other credentials or
logons in the same session reach the same mutex subject to its security
descriptor, serialized as `busy` or, if denied, `io-error`), inbox
recheck (`changed`) comparing only the planner's
candidate entries, so unrelated files stay ignored while late parts,
competing exports and late names the planner refuses as not exact Windows
basenames (such as a trailing dot) are refused, no-replace publication, a run-local receipt
that counts as evidence only when it is valid UTF-8 with canonical real UTC
timestamps (`publishedUtc` read when publication is requested), recovery by
verification, a matching-receipt no-op confirmed only after a final
stability check, a private frozen staged manifest that callbacks cannot
change, callbacks bounded by the deadline and the helper's exit, nothing
sent to and no reply awaited from a helper known to have exited (a
nonterminal reply read after its exit is not answered; its remaining output
is only drained), a
`verified` reply that must equal the staged manifest exactly (else
`io-error`, unless withdrawing the folder reports `conflict`, which takes
precedence), success only when the helper's output ends cleanly after its
terminal message, and `io-error` with unconfirmed cleanup instead of a
retryable refusal when the helper has not exited (the caller must not retry
until its exit is confirmed; also after a callback exception, kept as
`cause`), while a helper that could not be started at
all is `io-error` with `not-started` cleanup and no wait for an exit,
tested host-free and with the real helper on synthetic Windows trees.
Durable reservations, the Stop/acknowledgement/retry/abandon workflow,
reload/ownership tests, required-attachment gating, the checker handoff and
native acceptance remain **unimplemented**; see [[ADR-0102]]/ADR-0103 and the
full proposal. This requirement is not Proven.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Do not enable a Node path-check/copy/rename shortcut;
collect only through `collectTraces` ([[ADR-0103]]) after the acknowledgement.
#206/#207 own runner integration; #208 consumes the incomplete-evidence gate.
DRS #103 is under review and does not authorize an unreleased LBA pin.

## TestID

[[T-141]]

## CodeRef

src/traceInbox.ts; src/traceCollect.ts; src/traceCollectHelper.ts; src/captureOffsets.ts; src/captureAssemble.ts; src/extension.ts; src/traceCheck.ts; src/drsRuntime.ts; test/trace-inbox.mjs; test/trace-collect.mjs; test/extension-activation.mjs; test/drs-runtime.mjs; docs/architecture/adr/ADR-0102-trace-inbox-safe-collection-boundary.md; docs/architecture/adr/ADR-0103-trace-collection-transaction.md

## RTM Status

Planned
