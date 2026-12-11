# LBA-REQ-142: The machine SBOM is rebuilt at every capture Start and gates filing

## Status

Planned

## Area

Issue filing

## Statement

The extension shall rebuild the machine SBOM
`%LOCALAPPDATA%\VITechnologies\ecosystem\sbom\machine.cdx.json` with the
VIPM CLI at every capture Start, and give issue filing its lowercase
SHA-256 only while that file is a CycloneDX 1.5 document whose digest is
the one the run's capture Start recorded.

## Rationale

On 10 Dec the operator decided that filing is refused until a
valid SBOM exists for the machine; the SBOM is one combined CycloneDX
document per machine, built from each plugins copy's
`runner_dependencies.vipc` with the VIPM CLI (VIPM Pro required; no Grype),
stays on the machine and is regenerated at every capture Start
(#242, ecosystem#106). [[LBA-REQ-133]] consumes the digest.

## Acceptance Criteria

- `labviewBenchmarkActor.machineSbomCopies` (machine scope) lists the
  absolute folders of the icon editor and Actor Framework copies. Each copy
  has exactly one `runner_dependencies.vipc` at
  `.github\actions\apply-vipc\`, `Tooling\deployment\` or its root. A copy
  that is not an existing folder, has none of the three, or has more than
  one is absent with a distinct reason naming only the copy's folder name
  (#250).
- Start rebuilds the SBOM only after every step that can refuse the Start
  (capture folder, RAM ring, LabVIEW and ffmpeg checks, the trace inbox arm
  and its confirmation, the ffmpeg arguments), so a refused or cancelled
  Start leaves the previous file and the previous run's record valid (#251).
- Start first removes the previous file, then runs `vipm --json about`
  (exit 6 under VIPM Community, since `--json` needs Pro; an edition that
  is not Pro is refused), then for each copy
  `vipm sbom <vipc> --format cyclonedx --schema-version 1.5 --product-name
  <copy folder name> --output <work file> --timeout 120`, with
  `VIPM_NONINTERACTIVE=1`, no shell, and each call killed with an uncatchable signal 30 s after its
  CLI timeout. The per-copy documents are combined into one: each copy's
  product is a component the `lba-machine` platform depends on, identical
  packages are listed once, a bom-ref two copies use for different content
  is renamed in the later copy (a still later copy with that same content
  reuses the renamed bom-ref), and the VIPM tools are kept. The file is
  written to a work folder and renamed into place. The whole delete,
  generate, publish and hash sequence runs while the process listens on a
  named pipe (an abstract socket on Linux) derived from the canonical path of
  the SBOM folder, so every spelling of it (case, short name, junction or
  symlink) shares one lock; a folder that cannot be resolved records absent.
  Listening
  is exclusive and the OS releases it when the process ends, so a Start in
  another VS Code window waits (up to the VIPM timeout plus 30 s, then
  absent) and a crash leaves no lock to recover. Copies in folders of the
  same name get `--product-name` `<name>-2`, `-3`, and each copy's product
  stays its own component with its own dependency row.
- When `labviewBenchmarkActor.machineSbomCopies` is empty, the copies are
  the `pluginsCopies` of the ecosystem installer's
  `%ProgramData%\VITechnologies\ecosystem\filing.json` (`schema`
  `ecosystem-filing@1`, at most 1 MiB); a missing, unreadable, non-JSON or
  other-schema file, or an empty or non-absolute `pluginsCopies`, is
  absent with a reason naming only `%ProgramData%` and makes no VIPM call
  (#247, ecosystem#106).
- The installer inventory
  `%ProgramData%\VITechnologies\ecosystem\sbom\inventory.cdx.json`
  (subjects 2-4: plugins copies at pinned commits, installed programs,
  installer kit) is required when the copies came from the installer's
  `filing.json`; when missing, the SBOM is absent with the reason
  `%ProgramData%\VITechnologies\ecosystem\sbom\inventory.cdx.json does not
  exist; install the ecosystem kit`. With an explicit
  `labviewBenchmarkActor.machineSbomCopies` setting, a missing inventory
  remains optional. When present it is merged as one more part: its product is a
  component the `lba-machine` root depends on, and the combining rules
  above apply. An inventory that exists but is not a CycloneDX 1.5 document
  is absent before any VIPM call.
- Whenever the installer's files are used (the copies came from
  `filing.json`, or the inventory is merged), the kit's receipt
  `%ProgramData%\VITechnologies\ecosystem\receipts\detection.json` must be
  a regular file of at most 1 MiB holding JSON with `schema`
  `ecosystem-filing-detection@1`, `capabilities.prerequisitesMet` `true`
  and an empty `capabilities.refusalReasons` array (the kit writes
  `prerequisitesMet` as "no refusal reasons"). Otherwise the SBOM is
  absent before any VIPM call: a missing receipt gives `... does not
  exist; install the ecosystem kit`, and unmet prerequisites give `the
  filing kit found: <reasons>`, naming only the kit's own reasons
  (`vipm-absent`, `vipm-not-pro`, `labview-absent`,
  `labview-activation-not-proven`) and never echoing any other value
  (#259, ecosystem D-F4). The kit still writes `filing.json` and the
  inventory when it refuses, so only the receipt carries the refusal. With
  an explicit `machineSbomCopies` and no installer inventory, the receipt
  is not read.
- When the copies came from `filing.json`, the receipt must also hold
  `filingJson.state` `current` (#263). When no plugins copy is ready, the
  kit keeps the previous `filing.json` and records `not-written` (reason
  `no-plugins-copy-ready`) with its prerequisites met, so those copies are
  not the ones that run checked. The SBOM is then absent before any VIPM
  call with `<receipt> records that the filing kit did not write
  filing.json (no-plugins-copy-ready)`, naming only that reason, and any
  other or missing `filingJson.state` gives `<receipt> does not record that
  the filing kit wrote filing.json`. Unmet prerequisites are named first.
  Listed copies do not come from `filing.json`, so its state is not
  checked for them.
- Subject 5: the running LBA (`labview-benchmark-actor`, the extension
  version) and the pinned DRS (`diadem-reviewer-station`, the `drs-pin.json`
  version, with the pinned package SHA-256 as a `SHA-256` hash) are
  `application` components the root depends on (bom-refs
  `lba-subject:<name>`, numbered if taken). An unreadable DRS pin is absent.
- Any failure (no copies, a copy without a single vipc, `%LOCALAPPDATA%`
  unset, VIPM not Pro, a non-zero exit, a timeout, an invalid per-copy
  document) leaves the SBOM absent; Start still captures. Start records
  `machineSbom` in `capture-meta.json` and `capture.json`: status,
  timestamp, digest, VIPM edition, failing exit code and a one-line reason,
  never a path or user name, and logs it to the Output channel.
- `machineSbomProvider(record)` takes the run's recorded `machineSbom` and
  refuses when it is missing, `absent` or has no valid digest, and when the
  file's SHA-256 differs from the recorded one (a later Start rebuilt it, so
  the record is stale).
- `checkMachineSbom` / `machineSbomProvider` (vscode-free,
  `src/machineSbom.ts`) read the file at each call and return the SHA-256
  of the exact bytes validated, or a one-line refusal naming only
  `%LOCALAPPDATA%`: missing, not a regular file, over 64 MiB, not JSON, not
  `bomFormat` `CycloneDX`, `specVersion` not `1.5`, no `metadata` object, no
  `components` array, a component without `name` or with a `type` outside
  the CycloneDX 1.5 enumeration, or a
  `serialNumber` that is not a `urn:uuid`.

## Verification

`test/machine-sbom.mjs` ([[T-142]]) with a scripted VIPM CLI;
`test/extension-activation.mjs` for the Start record. On the laptop, VIPM
26.3.2 Pro built the SBOM from the two copies' vipc files and
`VIPM_COMMUNITY_EDITION=1` gave the refusal (exit 6).

## Historical statement (no longer implemented)



## Supersession



## Change Guidance

File Findings from Run ([[LBA-REQ-134]]) passes the provider
the run's recorded `meta.machineSbom`; #208 must do the same. Subjects 2-4
come only from the installer inventory (ecosystem#106); LBA does not
inventory installed programs itself. Since #249, a missing inventory makes
the SBOM absent when the copies came from `filing.json`; an explicit
`machineSbomCopies` keeps it optional. Since #259, the kit's receipt
decides whether its files may be used at all: LBA keeps its own `vipm
--json about` Pro check, and relies on the receipt for what it cannot
check itself (LabVIEW 2025 Q3 64-bit installed and its activation proven),
as of the kit's last run: a later LabVIEW uninstall or lapsed activation
is not seen until the kit next writes its receipt (#261, #263).

## TestID

[[T-142]]

## CodeRef

src/machineSbom.ts; src/extension.ts; src/capturePlatform.ts; test/machine-sbom.mjs; test/extension-activation.mjs; docs/testing/test-plan.md

## RTM Status

Planned
