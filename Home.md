# labview-benchmark-actor Wiki

The spec-driven documentation of [labview-benchmark-actor](https://github.com/svelderrainruiz/labview-benchmark-actor), a VS Code extension for benchmarking
LabVIEW across Codespaces, golden VMs, and a coordination mesh.

This wiki is an Obsidian vault. Clone `https://github.com/svelderrainruiz/labview-benchmark-actor.wiki.git` and open the folder in Obsidian
("Open folder as vault") for the graph, backlink, and outline views. Links are plain `[[Page]]` wikilinks, which
Obsidian and the GitHub wiki both understand.

Every page is generated from the repository's `docs/` folder on `develop` by `scripts/build-wiki.mjs` and
published by the `wiki-publish` workflow. Edit `docs/`, not these pages; a change made here is overwritten.

## Specifications

- [[Software-Requirements-Specification]]: 103 requirements, one note each under `requirements/`.
- [[Requirements-Traceability-Matrix]]: requirement to architecture view, decisions, and tests.
- [[Architecture-Packet]]: the ISO/IEC/IEEE 42010 architecture description; 89 decisions in [[ADR-Index]].
- [[Test-Plan]] and [[Test-Report]]: 103 test items, one note each under `tests/`.

## Information for users

- [[Audience-And-Task-Model]]: Information for Users — Audience and Task Model
- [[Command-Reference]]: Command Reference
- [[Conformance-Boundary]]: Information for Users — Conformance Boundary
- [[Delivery-Profile]]: Delivery Profile
- [[FAQ]]: FAQ
- [[Getting-Started]]: Getting Started
- [[Glossary]]: Glossary
- [[Join-The-Mesh]]: Join the Mesh
- [[Navigation-And-Search]]: Navigation and Search
- [[Information-For-Users-Plan]]: Information Management Plan
- [[Ubuntu-24-04-LabVIEW-2026-Installation]]: Ubuntu 24.04 + LabVIEW 2026 Installation Reference
- [[User-Guide]]: User Guide

## Release

- [[Release-Procedure]]: Release procedure
- [[Release-Runbook]]: Release runbook (concrete, agent-executable)

## Process and assurance

- [[CM-Plan]]: Configuration Management Plan
- [[Compliance-Posture]]: Compliance posture
- [[Definition-Of-Done]]: Definition of Done (DoD Gate / dod)

## Testing

- [[Reviewer-Manual-Test-Plan]]: Expert reviewer manual test plan — `labview-benchmark-actor` extension + AGENTS.md

## Benchmarks

- [[Benchmark-Grid]]: Cross-Plane Benchmark Grid
- [[Benchmark-Observatory]]: Benchmark Observatory

## Proposals

- [[Proposal-CLI-Embedded-Requirements]]: Spec: Requirements built into the CLI (`lbabus docs` bundle)
- [[Proposal-Ephemeral-Mesh]]: Proposal: Canonical Ephemeral Mesh — reproducible, disposable actor VMs (cattle, not pets)
- [[Proposal-LabVIEW-Authoring-And-LVKit-Selftest]]: Proposal: LabVIEW VI authoring actor + lvkit cross-plane static self-test (Windows-first)
- [[Proposal-Mesh-Node-Types]]: Spec: Mesh Node Types & Strict Serialization (`bus-msg@1`)

## More documentation

- [[Information-Item-Map]]: Information Item Map
- [[MCP-Tools]]: MCP tools
- [[Roadmap]]: Roadmap
