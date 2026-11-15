# LBA-REQ-010: Own-run review, host concentration, and the ollama comparison layer

## Specification

- Status: Proposed
- Area: Analysis
- Statement: Each actor shall review only its **own** previous runs; completed
  runs shall be **concentrated onto the operator's host** out-of-band (not over
  the coordination bus) to feed an **ollama-based comparison layer** that
  compares previous runs.
- Acceptance Criteria:
  - The time-cursor viewer ([[LBA-REQ-004]]/005) operates over the **local** actor's
    own run history; there is **no cross-VM run comparison** and no run data on
    the bus.
  - Completed runs are collected from each VM cleanroom to the operator's host
    by an explicit concentration step (e.g. exporting/mounting the VM's mprr
    review-capture store), **never** over the coordination bus.
  - A host-side **ollama** layer compares previous runs (metrics and frames)
    over the concentrated corpus to improve the analysis; it runs on the
    operator's machine, not inside an actor VM.
  - `[Open]` the concentration mechanism and the ollama layer's I/O contract are
    follow-ups ([[ADR-0006]]).
- Change Guidance: Keep coordination (bus) and run data (VM-local + host
  concentration) strictly separate; the bus is never a run-data channel.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.6 Analysis in [[Architecture-Packet]]
- **Decisions:** [[ADR-0006]], [[ADR-0008]]
- **Tests:** [[T-010]]
- **RTM statement:** Each actor shall review only its **own** previous runs, and completed runs shall be concentrated onto the operator host out-of-band to feed an ollama-based comparison layer.
- **Code references:**
  - [experiments/host-concentration/hostConcentration.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/hostConcentration.mjs)
  - [experiments/host-concentration/verify-host-concentration.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/verify-host-concentration.mjs)
  - [experiments/host-concentration/ingestCorpusManifest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/ingestCorpusManifest.mjs)
  - [experiments/host-concentration/verify-corpus-ingestion.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/verify-corpus-ingestion.mjs)
  - [experiments/host-concentration/fixtures/sample-corpus-manifest.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/fixtures/sample-corpus-manifest.json)
  - [experiments/host-concentration/fixtures/complete-corpus/manifest.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/host-concentration/fixtures/complete-corpus/manifest.json)
  - [experiments/ollama-comparison/ollamaComparison.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-comparison/ollamaComparison.mjs)
  - [experiments/ollama-comparison/verify-ollama-comparison.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-comparison/verify-ollama-comparison.mjs)
  - [experiments/ollama-comparison/verify-real-corpus-wiring.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-comparison/verify-real-corpus-wiring.mjs)
  - [experiments/ollama-comparison/drive-real-corpus.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-comparison/drive-real-corpus.mjs)
  - [experiments/ollama-comparison/model-faithfulness-sweep.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-comparison/model-faithfulness-sweep.mjs)
  - [experiments/multi-vm-topology/corpus-export/export-corpus.ps1](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/multi-vm-topology/corpus-export/export-corpus.ps1)
  - [experiments/multi-vm-topology/corpus-export/concentrate-corpora.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/multi-vm-topology/corpus-export/concentrate-corpora.mjs)
  - [experiments/multi-vm-topology/corpus-export/exported-corpus/manifest.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/multi-vm-topology/corpus-export/exported-corpus/manifest.json)
  - [experiments/multi-vm-topology/corpus-export/real-corpus-live-evidence.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/multi-vm-topology/corpus-export/real-corpus-live-evidence.json)
  - [experiments/ollama-drive/verify-ollama-drive.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/ollama-drive/verify-ollama-drive.mjs)

### RTM notes

PROVEN end-to-end across all three legs on REAL 2-golden-box-VM data + live GPU (LINUX+WIN collaboration). LEG 1 (own-runs isolation + concentration mechanism, deterministic, gated by verify-local-gates): host-concentration 5/5 (per-actor isolation own-run-review + comms-only bus-input rejection), ollama-comparison 4/4 (deterministic same-actor plan, no-cross-VM, output contract), corpus-ingestion 6/6 (#22 -- ingestCorpusManifest reads the corpus-manifest@v1 shape, concentrates preserving isolation, REJECTS drift with teeth), real-corpus-wiring 5/5 (#23 -- dereference VM-local metrics so prompts embed REAL values). LEG 2 (out-of-band concentration on REAL VMs, never the bus, gate #24): WIN's experiments/multi-vm-topology/corpus-export/ boots 2 golden-box VMs (ACTOR-A regresses, ACTOR-B improves), each emits its own-run corpus, the host fetches both OUT-OF-BAND over WinRM and materializes a corpus-manifest@v1 that flows through the SAME shipped ingestCorpusManifest boundary -> per-actor isolation + real dereferenced metrics + same-actor plan (receipt pass, live digest 2dc4ea84). LEG 3 (live ollama comparison over the REAL concentrated corpus): drive-real-corpus.mjs --manifest exported-corpus/manifest.json on an RTX PRO 1000 Blackwell GPU -> llama3.1:8b correctly read ACTOR-A's cpu/ram/duration REGRESSION (degradation) and ACTOR-B's IMPROVEMENT (17.7pct cpu / 12.5pct mem reduction), per-actor isolated, ~8-10s (real-corpus-live-evidence.json); the model-faithfulness sweep confirms all 4 local models read direction 100pct correctly so the layer picks by speed. Note: the VM metrics are the topology producer's representative benchmark output (ACTOR-A regression / ACTOR-B improvement by design); a full LabVIEW-benchmark-actor emitting these metrics is the downstream benchmark concern, not an 010-mechanism gap.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
