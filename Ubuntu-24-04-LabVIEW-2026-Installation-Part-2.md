# Ubuntu 24.04 + LabVIEW 2026 Installation Reference (part 2 of 2)

## Live evidence changelog requirement

Agents updating this reference must append an entry as each live phase completes or materially changes. On a
best-effort basis, pair every narrative with visual evidence captured near the event.

Each entry must include:

- UTC timestamp and monotonic elapsed time when available;
- VM name/UUID and phase;
- precise narrative of the visible transition;
- screenshot path and SHA-256;
- machine-readable log/receipt path and digest;
- measured timing/performance;
- outcome (`PASS`, `FAIL`, `BLOCKED`, or `IN_PROGRESS`);
- uncertainty, sampling interval, or reason a safe screenshot was unavailable.

For unattended-base runs, the entry must additionally state whether any graphical login occurred, the exact
VM-running-to-SSH-ready duration from the host monotonic clock, the bounded polling timeout/interval, the NAT
host-loopback port, the bootstrap receipt hash, and the cleanup result for only the disposable VM. If boot
screenshots are captured, list every retained screenshot path and SHA-256; if capture is unavailable, record the
failed best-effort attempt rather than inventing visual proof.

Visual evidence must not be used to claim hidden state such as activation, package integrity, or command success;
pair those claims with command output or receipts. Never capture credentials, account pages, tokens, computer IDs,
private keys, or other secrets.

### Live evidence entry: unattended base automation

At `2026-08-09T12:53:04.360Z`, VirtualBox entered the running state for disposable VM
`lba-ubuntu-base-proof-20260809T125300Z` (`2ed1afd2-a896-4dad-b045-f09dbc57074b`). SSH and the bootstrap receipt
passed at `2026-08-09T13:14:00.402254600Z`: **1,256.0422546s (20m 56.0422546s)** from running state, with
five-second bounded polling and no graphical login. The stock-ISO install completed, but NAT remained unavailable
after its first reboot; one controlled reset at `2026-08-09T13:13:42.7556767Z` recovered the known VirtualBox
cold-boot stall. The elapsed result includes that reset.

The SSH proof returned uid `1000`, hostname `actor`, Git `2.43.0`, active SSH, active VirtualBox guest utilities,
and a PASS bootstrap receipt. The receipt records OpenSSH server package `1:9.6p1-3ubuntu13.18`,
`VBoxService 7.0.16_Ubuntur162802`, enabled service states, and no failures. LabVIEW provisioning and activation
were not attempted.

Evidence was retained outside Git under
`C:\Users\sveld\.copilot\session-state\af313f92-0145-44da-8d0a-cac86b86eae7\files\lba-ubuntu-base-proof-20260809T125300Z`:

- `base-bootstrap-receipt.json` SHA-256 `9cae56975a2d54b794844042445a1c4208ff7213718ac6ea62cd09169a41881c`;
- `live-proof-receipt.json` SHA-256 `4a438d16d4c1d0a00fc64cb4394d3e301f097b376689a115ef2d61352a8985b9`;
- `controlled-reset.json` SHA-256 `79c592259b3e896048bc83f04504b2c21d3040b563438ff93ea5a49b0439bb47`;
- `ssh-proof.txt` SHA-256 `000170447c0581eec580761e1cc8f93e86bcb0eeabe734a9a3baad62dd0c0fc8`;
- 21 timestamped PNGs under `screenshots\`, indexed with individual SHA-256 values in the live receipt. The first
  image hash is `37c484cbfc93b8ba23d34b312e841d4003b4fd1aed9144d0c5b6cfe7c756f0d6`; the final pre-reset image hash is
  `3ea4975b2bed64e2e1b7e8b41e788a61c5ac3dba57e12544dafb1e7b7d384cbe`.

The sampling uncertainty is less than or equal to the five-second polling interval. Cleanup passed: only this
disposable VM was unregistered and its residual VM folder removed; the retained source VM was not mutated.

### Merged-head replay: 2026-08-09

A fresh stock-ISO replay started from `origin/develop`
`07f8e3329750393508bab47b85db774ec96f1a52`. The merged guest bootstrap was unchanged; replay setup found and
fixed one host-only interoperability defect where `grep -q` plus `pipefail` could make supported VirtualBox 7.2.8
appear to lack `--post-install-template` when its help producer received `SIGPIPE`.

Disposable VM `lba-ubuntu-base-replay-20260809T140500Z`
(`7ca81b5c-45a8-42a5-a6cc-a481b6331155`) entered running state at
`2026-08-09T13:54:15.868Z`. No graphical login occurred. The guest bootstrap receipt passed with:

- OpenSSH server `1:9.6p1-3ubuntu13.18`, active and enabled;
- Git `2.43.0`;
- `VBoxService 7.0.16_Ubuntur162802`, active and enabled;
- monotonic install duration `10.926017658s`;
- monotonic first-boot validation duration `0.300449402s`.

The first boot again accumulated a VirtualBox timer/NAT stall. A controlled reset at
`2026-08-09T14:16:05.2758831Z` did not restore progress; one controlled power cycle at
`2026-08-09T14:18:07.2787897Z` did. The bootstrap receipt completed at
`2026-08-09T14:18:54.921224159Z`. Host-loopback SSH proof was observed at
`2026-08-09T14:22:15.1713096Z`, **1,679.3033096s (27m 59.3033096s)** after the original running state. This is a
conservative observed upper bound. The NAT rule mapped Windows `127.0.0.1:22523` to guest port `22`. This replay
did not use one fixed-interval readiness loop with an overall timeout: operator probes followed bounded waits of
300, 600, 120, 90, 90, 5, and 120 seconds, and the final host SSH invocation used a five-second connection timeout.
Early WSL probes targeted WSL's own loopback and could not reach the Windows-loopback-only NAT rule; final proof
used host Git SSH without broadening the `127.0.0.1` bind. Therefore no single polling interval defines sampling
uncertainty for this replay; the earlier first proof remains the canonical five-second bounded-poll measurement.

The SSH proof returned uid `1000`, hostname `actor`, Git, active SSH, active guest utilities, and the PASS receipt.
LabVIEW provisioning and activation were not attempted. Evidence is outside Git under
`C:\Users\sveld\.copilot\session-state\af313f92-0145-44da-8d0a-cac86b86eae7\files\lba-ubuntu-base-replay-20260809T140500Z`:

- `replay-receipt.json` SHA-256 `45ae1535e0913a1db611e19b1d31228e9ed624f967004d203d24b7dada3ec7d7`;
- `base-bootstrap-receipt.json` SHA-256 `e0290c9f119eb156d78012ee0965a70258078eb40aa8d13b33f8c91778365257`;
- `ssh-proof-host.txt` SHA-256 `0f10bbe53cd8642820473cb199882712a3f9395d964143cf0438536c2d065d08`;
- `controlled-reset.json` SHA-256 `01ee9e352a72c75c635ca35918176eafb24982b8d1ae447da69113e485bbcc5d`;
- `controlled-power-cycle.json` SHA-256
  `592eff863673a1dc167fb775674cebdc8cb09b14d742c36a163542ca22430c43`;
- 28 timestamped PNGs indexed in the replay receipt; first hash
  `970f44a78b3a39cae5b61c271b8d66a8938d87ecd67a8d566fae42db9b591c35`, final hash
  `aaa4748c28864d12df45b9088fd7f5efb52aa61bd23d454054a450debc87393c`.

Cleanup passed: only the disposable replay VM was unregistered, its residual folder and credentials were removed,
and the retained source VM remained registered and untouched.

### Production golden-base proof: 2026-08-09

The governed production definition was proven from the stock Ubuntu ISO at source commit
`dd942e162c2ea688bc1e0916a84b52cad0bab908`. Disposable VM
`lba-ubuntu-golden-proof-20260809T152012Z`
(`4751fa12-8f30-4ba2-8642-1920b5315bda`) used Windows-loopback NAT
`127.0.0.1:50533` to guest port 22. No graphical login, LabVIEW provisioning, activation, or Vagrant box publication
occurred.

The orchestrator observed the VM running and SSH readiness on one `System.Diagnostics.Stopwatch` clock:

| Proof metric | Measured value |
| --- | ---: |
| VM-running to SSH-ready | 952.458405s (15m 52.458405s) |
| Poll interval / bound | 5s / 2,700s |
| SSH connect timeout | 5s |
| Probe attempts | 180 |
| Bootstrap package install | 11.933531027s monotonic |
| First-boot receipt validation | 0.210814198s monotonic |
| Controlled recovery actions | 0 |

The SSH proof returned uid `1000`, hostname `actor`, Git `2.43.0`, active/enabled SSH, active/enabled
`VBoxService 7.0.16_Ubuntur162802`, and the PASS receipt. The final credential-safe screenshot shows the graphical
login boundary reached without logging in:

![Production golden base ready](images/ubuntu-24.04-labview-2026/golden-base-ready.png)

The line-ending-neutral normalized proof digest is
`2f4fadeb8e5b7857e24386cd5b824830692429cf17ce00c6365031b3d69b66f2`. Raw evidence remains outside Git under
`E:\lba-session-evidence\b31cca8a-ef61-4e1c-bd75-f5d5b4c4850a\lba-ubuntu-golden-proof-20260809T152012Z`:

- `live-run.json` SHA-256 `4aefe67e5fae55234a2c7fb6fc9450407ca18b740b9d22da57a668973f641c7d`;
- `base-bootstrap-receipt.json` SHA-256
  `c4df3ccc1b2cc16265c3a4f262598108d8bd3d2fd639ccf68f8dfbd7ba5f34bc`;
- `ssh-proof.txt` SHA-256 `1a9cfd984a038c41dd3e99788d45428a2f13fd113e240fd5886dd2193250cd42`;
- 17 timestamped guest-console PNGs; the published final image SHA-256 is
  `2325b8a4d71b54de9ba94d171932a4da7b26517c1446cae3453ab695a7cbeb7e`.

Cleanup passed: the disposable VM was unregistered, its `E:\VirtualBox VMs` directory was removed, and its
credential file was destroyed. A preceding attempt was invalidated without a readiness claim after an unrelated
host capture exhausted `C:`; the successful run isolated its VM and evidence on `E:` with more than 180GB free.

### Draft screenshot disposition

The historical draft named more captures than this public reference uses. The credential-safe, claim-relevant
first-login and post-reboot images are now included above. The password-entry image, machine-specific activation
boundary, blank provisioner capture, repeated splash frames, duplicate activated-window frame, and locked-screen
Mass Compile sampler remain evidence-only because they are unsafe, duplicative, blank, or do not visibly support
their associated machine claim.


## Cleanup

After evidence extraction:

- power off and delete only the disposable clone;
- verify the retained source VM is powered off;
- preserve or delete the source snapshot according to the operator's explicit decision;
- retain raw logs/screenshots outside Git;
- commit only normalized, non-secret receipts and safe documentation images.

---

Generated from [docs/information-for-users/ubuntu-24.04-labview-2026-installation.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/information-for-users/ubuntu-24.04-labview-2026-installation.md) on `develop`. Edit the source in the repository, not this page.

