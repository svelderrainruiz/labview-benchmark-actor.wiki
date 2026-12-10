# labview-benchmark-actor Wiki

The spec-driven documentation of [labview-benchmark-actor](https://github.com/svelderrainruiz/labview-benchmark-actor), a VS Code extension for benchmarking LabVIEW across Codespaces, golden VMs, and a coordination mesh.

This wiki is an Obsidian vault. Clone `https://github.com/svelderrainruiz/labview-benchmark-actor.wiki.git` and open the folder in Obsidian ("Open folder as vault") for the graph, backlink, and outline views. Links are plain `[[Page]]` wikilinks, which Obsidian and the GitHub wiki both understand.

Every page is generated from the repository's `docs/` folder on `develop` by `wiki_generate.py`. Edit `docs/`, not these pages; a change made here is overwritten.

## Specifications

- [[Software-Requirements-Specification]]: 136 requirements, one page each under `requirements/`.
- [[Requirements-Traceability-Matrix]]: each requirement with its status and tests.
- [[Architecture-Packet]]: the architecture description; 105 decisions in [[ADR-Index]].
- [[Test-Plan]]: 136 test items, one page each under `tests/`: 124 canonical, 12 stub.

## Information for users

- [[Audience-And-Task-Model]]: Information for Users — Audience and Task Model
- [[Command-Reference]]: Command Reference
- [[Conformance-Boundary]]: Information for Users — Conformance Boundary
- [[Delivery-Profile]]: Delivery Profile
- [[FAQ]]: FAQ
- [[Fork-And-Wiki-Guide]]: Fork and wiki guide
- [[Getting-Started]]: Getting Started
- [[Glossary]]: Glossary
- [[Join-The-Mesh]]: Join the Mesh
- [[Navigation-And-Search]]: Navigation and Search
- [[Information-For-Users-Plan]]: Information Management Plan
- [[Ubuntu-24-04-LabVIEW-2026-Installation]]: Ubuntu 24.04 + LabVIEW 2026 Installation Reference
- [[User-Guide]]: labview-benchmark-actor — User Guide

## Release

- [[Release-Procedure]]: Release procedure — labview-benchmark-actor
- [[Release-Runbook]]: Release runbook — labview-benchmark-actor (concrete, agent-executable)

## Process and assurance

- [[CM-Plan]]: labview-benchmark-actor — Configuration Management Plan
- [[Compliance-Posture]]: Compliance posture — labview-benchmark-actor
- [[Definition-Of-Done]]: Definition of Done (DoD Gate / dod)

## Testing

- [[Approval-Checks]]: Approval checks
- [[Reviewer-Manual-Test-Plan]]: Expert reviewer manual test plan — `labview-benchmark-actor` extension + AGENTS.md
- [[TDMS-Capture-Test-Design]]: TDMS capture test design (T-110)
- [[Test-Report]]: Test & assurance report — labview-benchmark-actor

## Benchmarks

- [[Benchmark-Grid]]: Cross-Plane Benchmark Grid
- [[Benchmark-Observatory]]: Benchmark Observatory

## Proposals

- [[3-1-0-Ni-Trace-Inbox]]: LBA 3.1.0 design: collect a Windows run's NI traces at Stop
- [[Proposal-CLI-Embedded-Requirements]]: Spec: Requirements built into the CLI (`lbabus docs` bundle)
- [[Proposal-Ephemeral-Mesh]]: Proposal: Canonical Ephemeral Mesh — reproducible, disposable actor VMs (cattle, not pets)
- [[Proposal-LabVIEW-Authoring-And-LVKit-Selftest]]: Proposal: LabVIEW VI authoring actor + lvkit cross-plane static self-test (Windows-first)
- [[Proposal-Mesh-Node-Types]]: Spec: Mesh Node Types & Strict Serialization (`bus-msg@1`)

## More documentation

- [[Information-Item-Map]]: Information Item Map
- [[MCP-Tools]]: labview-benchmark-actor — MCP tools
- [[System-Requirements-Specification]]: labview-benchmark-actor — System Requirements Specification
- [[Traceability-Matrix]]: Traceability matrix — labview-benchmark-actor
- [[Roadmap]]: labview-benchmark-actor — Roadmap

<!-- sections -->
- [[3-1-0-Ni-Trace-Inbox]]
- [[ADR-Index]]
- [[Approval-Checks]]
- [[Architecture-Packet]]
- [[Audience-And-Task-Model]]
- [[Benchmark-Grid]]
- [[Benchmark-Observatory]]
- [[CM-Plan]]
- [[Command-Reference]]
- [[Compliance-Posture]]
- [[Conformance-Boundary]]
- [[Definition-Of-Done]]
- [[Delivery-Profile]]
- [[FAQ]]
- [[Fork-And-Wiki-Guide]]
- [[Getting-Started]]
- [[Glossary]]
- [[Information-For-Users-Plan]]
- [[Information-Item-Map]]
- [[Join-The-Mesh]]
- [[MCP-Tools]]
- [[Navigation-And-Search]]
- [[Proposal-CLI-Embedded-Requirements]]
- [[Proposal-Ephemeral-Mesh]]
- [[Proposal-LabVIEW-Authoring-And-LVKit-Selftest]]
- [[Proposal-Mesh-Node-Types]]
- [[Release-Procedure]]
- [[Release-Runbook]]
- [[Requirements-Traceability-Matrix]]
- [[Reviewer-Manual-Test-Plan]]
- [[Roadmap]]
- [[Software-Requirements-Specification]]
- [[System-Requirements-Specification]]
- [[TDMS-Capture-Test-Design]]
- [[Test-Plan]]
- [[Test-Report]]
- [[Traceability-Matrix]]
- [[Ubuntu-24-04-LabVIEW-2026-Installation]]
- [[User-Guide]]
<!-- /sections -->
