# ADR-0103: Windows post-Stop trace collection transaction (part 1 of 4)

- Status: Proposed
- Date: 2026-12-08
- Owner: WIN
- Traces to: [[LBA-REQ-141]]


## Context

[[ADR-0102]] implemented the
DRS-parity any-name planner (`src/traceInbox.ts`) and recorded a precise
filesystem blocker: Node on Windows offers no `O_NOFOLLOW`, no share-mode
control, no directory-relative handle walk and no no-replace directory
publication bound to held parent handles. Native evidence on #215 (comment
7522433626) showed DETT writing its export 75.9 s after LBA Stop, so collection
must follow an explicit writers-finished acknowledgement. The uncommitted
namespace probe (comment 7520836208) showed that held source handles without
write/delete sharing block writes and deletion of those files, but neither
directory handles nor RH oplocks stop a late split part from appearing.

Further native input (comment 7525465579, 200 KB split run on the VMware
guest): NI I/O Trace 20.0 wrote its last part 3.0 s after LBA Stop, about 11 s
after that part's last call, and writes the closing root tag when logging
stops. DETT wrote 57–76 s after Stop across three runs. Therefore:

- Stop alone never means "writers finished"; `collectTraces` is a
  post-acknowledgement API and nothing calls it on Stop.
- A source still locked or still changing is `busy` (retryable), never copied
  half-written (see Path safety).
- One collection attempt per run folder runs at a time within one Windows
  session (the same session ID: the console or one RDP session); another
  attempt on the same folder is `busy` (retryable) before it lists, creates or
  changes anything (see Run admission).
- A late numbered part between planning and publication is caught by the
  re-plan at `recheck` and refused as `changed`; no family with a gap is
  published, and a retry collects the complete family.
- Nothing depends on part sizes: NI's "N KB" is N × 1024 B and parts overshoot
  by up to about 0.6 KB to a record boundary; the planner uses names only.

Develop ends at [[ADR-0102]] and [[LBA-REQ-141]] (131–140 stay reserved for epic #202).
This record takes the next ADR number, 0103, and **extends [[LBA-REQ-141]]** rather
than allocating a new requirement: the transaction is the safe-handle backend
that requirement already demands.


## Decision (release lead)

Implement the collection transaction as an exported module only. No UI,
command, setting, watcher or Stop-flow change is added; Start reservation,
Stop → pending, the **Traces saved** acknowledgement, retry/abandon and the
check handoff are the next slice.


### Backend

- Windows PowerShell 5.1 (`%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe
  -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command <bootstrap>`),
  spawned with an argument array and `windowsHide`. The short bootstrap reads
  one base64 line from stdin and compiles the C# 5 source in
  `src/traceCollectHelper.ts` with `Add-Type` (references
  `System.Web.Extensions` for JSON), then runs it. The source travels over
  stdin because it exceeds the Windows command-line limit. No npm dependency,
  native addon, administrator right or ACL change.
- The helper P/Invokes `kernel32` (`CreateFileW` for the volume root,
  `GetFileInformationByHandleEx`, `SetFileInformationByHandle`,
  `ReadFile`/`WriteFile`, `FlushFileBuffers`, `GetDriveTypeW`,
  `GetVolumeInformationByHandleW`) and `ntdll` (`NtCreateFile`,
  `NtSetInformationFile`). It computes SHA-256 with the FIPS-compliant CSP.

---

Generated from [docs/architecture/adr/ADR-0103-trace-collection-transaction.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/architecture/adr/ADR-0103-trace-collection-transaction.md) on `develop`. Edit the source in the repository, not this page.

