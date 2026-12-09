# labview-benchmark-actor — Test Plan (part 1 of 13)

> Standards baseline: `repo-standards-review` v0.15.0. Test planning follows
> ISO/IEC/IEEE 29119-2 (test processes) and 29119-3 (test documentation). This
> is a planned approach; no test results are claimed until implementation.


## Test approach

- **Deterministic first.** Pure logic (cursor→time mapping, time→picture
  indexing, run-result schema, bus message framing/ordering) is covered by
  fast, host-independent unit tests.
- **Transport integration.** The TCP/UDP bus is exercised with in-process /
  loopback peers before any multi-VM run.
- **Host-native / deployment.** Install and multi-VM behavior is validated on
  the real Codespace and Vagrant targets (maintainer-run; not a hosted CI gate).
- **Traceability.** Every `LBA-REQ` maps to at least one test item below
  (29119-3 test-case-to-requirement traceability).


## Test items

---

Generated from [docs/testing/test-plan.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

