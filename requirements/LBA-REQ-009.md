# LBA-REQ-009: VM cleanroom image storage via the mprr ring buffer

## Specification

- Status: Proposed
- Area: Storage / Capture
- Statement: Captured pictures shall be stored **locally within each VM
  (a cleanroom)** using the existing **mprr** ring buffer, as metadata-indexed
  payload, and shall not be transported over the coordination bus.
- Acceptance Criteria:
  - Pictures are written to the VM-local mprr **long-packet** ring buffer;
    their index/timestamp is written to the **short-packet** stream, per mprr's
    governed dual-packet buffering policy (mprr ADR-0024).
  - The mprr ring buffer (short **and** long packet) stays entirely VM-local;
    **nothing from it is sent over the coordination bus**, which is inter-actor
    communication only ([[LBA-REQ-007]]). Runs are not correlated across VMs.
  - The mprr ring buffer model is **owned in-repo** (absorbed dependency-free
    under `experiments/mprr-ring/`, [[ADR-0009]]), retaining the frozen
    TDMS-compatible `1.0` replay contract as design lineage; the ring buffer,
    transport, and buffering policy are reused from that self-owned model, not
    re-implemented and not tracked as an external `svelderrainruiz/mprr`
    dependency.
  - `[Confirmed 2026-07-27]` a benchmark frame maps onto exactly one mprr
    long-packet payload: a headless dual-packet live capture (mprr `develop`,
    .NET 8) produced 20/20 frames, each `frameId` bracketed by short-packet
    `frame-start`/`frame-end` and joined to one long-packet payload via
    `payloadDescriptorId`, all `correlationOutcome=authoritative`,
    `driftClass=none` (see `experiments/mprr-live-capture/`).
- Change Guidance: Treat the absorbed mprr model as the authority for the ring
  buffer and replay transport; a schema move requires a successor ADR here
  ([[ADR-0005]], [[ADR-0009]]) before this contract can move.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.3 Actor / run-result in [[Architecture-Packet]]
- **Decisions:** [[ADR-0009]], [[ADR-0086]]
- **Tests:** [[T-009]]
- **RTM statement:** Captured pictures shall be stored VM-locally in the mprr ring buffer as long-packet payload indexed by the short-packet stream, and shall not be transported over the coordination bus.
- **Code references:**
  - [experiments/mprr-live-capture/evidence/dual-packet-buffering-policy-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-live-capture/evidence/dual-packet-buffering-policy-receipt.json)
  - [experiments/mprr-capture-ring/verify-capture-ring.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/verify-capture-ring.mjs)
  - [experiments/mprr-capture-ring/vmware-ring-capture.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-capture-ring/vmware-ring-capture.selftest.mjs)
  - [experiments/mprr-ring/verify-mprr-dual-packet.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/verify-mprr-dual-packet.mjs)
  - [experiments/mprr-ring/verify-mprr-packet-harness.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/mprr-ring/verify-mprr-packet-harness.mjs)

### RTM notes

20/20 frames authoritative; frozen budgets short 16MiB/32768 + long 256MiB/512 confirmed against mprr ADR-0024. The mprr ring model is absorbed in-repo (dependency-free mirrors under experiments/mprr-ring/, [[ADR-0009]]); no external svelderrainruiz/mprr build/run dependency.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
