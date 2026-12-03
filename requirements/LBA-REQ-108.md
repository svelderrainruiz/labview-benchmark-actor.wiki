# LBA-REQ-108: Captures go to a configured drive that is checked first

## Status

Proven

## Area

Actor / run-result (capture storage)

## Statement

The extension shall write every capture's run folder under the configured capture storage root and refuse to start a capture when that root is missing, not writable or short of free space.

## Rationale

Allocated from LBA-SYS-REQ-001 and LBA-SYS-REQ-002 of the SyRS ([[System-Requirements-Specification]]).
Captures have been written under the extension's global storage, which is on the system
drive. The operator records to a drive he chooses (#3 slice 1; the RAM ring and TDMS drain of
the later #3 slices write to the same root). A drive that is unplugged, read-only or nearly full has to
be reported before LabVIEW, ffmpeg or the resource sampler start, not discovered when frames stop.

## Acceptance Criteria

- `labviewBenchmarkActor.captureStorageRoot` is an absolute path; empty keeps today's
  `<globalStorage>/captures`, and a bare drive such as `D:` means that drive's root. A relative path, or a
  value that is not text (such as `null`), is refused with the setting's name, so a malformed setting never
  sends captures to the system drive; the MCP capture tools then get no capture root. On Windows the root
  must name its drive (`D:\lba-captures`) or a share (`\\server\share\lba-captures`): a rooted path without
  one (`\lba-captures`) is refused, because it would follow the current drive. These rules follow the
  host's real path rules.
- Each run folder is `<root>/captures/run-<uuid>/` (the mprr VM capture uses `mprr-<ms>/` beside it).
  Open Benchmark Frame Correlator, Export Clip Between Markers and the MCP capture tools
  (`LBA_CAPTURE_ROOT`) read the same `captures` folder.
- Before LabVIEW is resolved or any process starts (the mprr runner included),
  `preflightCaptureStorage` (src/captureStorage.ts) refuses when the configured root does not exist (it
  is never created, so an unplugged drive is reported), is not a directory, cannot take a new file (a file
  is created and removed, because `access(W_OK)` ignores Windows ACLs), or has fewer free bytes (`statfs`
  `bavail × bsize`) than `labviewBenchmarkActor.captureMinFreeGiB` × 2^30 (default 50). Only `ENOENT` counts
  as missing: any other failure to read the root (such as `EACCES`) is reported as "cannot be checked" with
  its code. 0 turns only the space check off: the free space is then read for the log if the drive can
  report it, and a drive that cannot is still admitted. The error names the path and both numbers, no run
  folder is created and no process starts.
- The default global storage is still created on first use, as before.

## Verification

`node test/extension-activation.mjs` and `node test/mcp-server.mjs` ([[T-108]]). Fifteen
mutants each fail a check: ignoring the setting, skipping the space check, creating a missing configured
root, writing the run folder to global storage, reading the latest clip from global storage, dropping the
guard from Capture Desktop, moving the guard after LabVIEW is resolved, reading a non-text setting as
empty, requiring the free-space query when the minimum is 0, reading every failed `stat` as missing,
reporting an unreadable root as missing, accepting a Windows root without a drive, dropping the guard
from the mprr capture, starting the mprr runner after a refusal, and writing the mprr trend to global
storage.

## Historical statement (no longer implemented)



## Supersession



## Change Guidance



## TestID

[[T-108]]

## CodeRef

src/captureStorage.ts; src/extension.ts; src/mcp/benchmarkActorMcpServerProvider.ts; package.json; test/extension-activation.mjs; test/mcp-server.mjs

## RTM Status

Proven
