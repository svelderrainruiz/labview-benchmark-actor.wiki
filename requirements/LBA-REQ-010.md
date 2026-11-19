# LBA-REQ-010: Own-run review, host concentration, and the ollama comparison layer

## Status

Proposed

## Area

Analysis

## Statement

Each actor shall review only its **own** previous runs; completed
runs shall be **concentrated onto the operator's host** out-of-band (not over
the coordination bus) to feed an **ollama-based comparison layer** that
compares previous runs.

## Rationale



## Acceptance Criteria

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

## Verification



## Historical statement (no longer implemented)



## Supersession



## Change Guidance

Keep coordination (bus) and run data (VM-local + host
concentration) strictly separate; the bus is never a run-data channel.

## TestID

[[T-010]]

## CodeRef

experiments/host-concentration/hostConcentration.mjs; experiments/host-concentration/verify-host-concentration.mjs; experiments/host-concentration/ingestCorpusManifest.mjs; experiments/host-concentration/verify-corpus-ingestion.mjs; experiments/host-concentration/fixtures/sample-corpus-manifest.json; experiments/host-concentration/fixtures/complete-corpus/manifest.json; experiments/ollama-comparison/ollamaComparison.mjs; experiments/ollama-comparison/verify-ollama-comparison.mjs; experiments/ollama-comparison/verify-real-corpus-wiring.mjs; experiments/ollama-comparison/drive-real-corpus.mjs; experiments/ollama-comparison/model-faithfulness-sweep.mjs; experiments/multi-vm-topology/corpus-export/export-corpus.ps1; experiments/multi-vm-topology/corpus-export/concentrate-corpora.mjs; experiments/multi-vm-topology/corpus-export/exported-corpus/manifest.json; experiments/multi-vm-topology/corpus-export/real-corpus-live-evidence.json; experiments/ollama-drive/verify-ollama-drive.mjs

## RTM Status

Proven
