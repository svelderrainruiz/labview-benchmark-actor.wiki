# LBA-REQ-070: Composite release decision (bind the machine corroboration gate to the human visual gate over one net-staged candidate)

## Governed requirement

- **Requirement:** The system shall record, as a committed fail-closed receipt, that a release candidate publishes ONLY when BOTH the machine corroboration gate (a quorum verdict + an enrolled sign-off over it, [[ADR-0018]]) AND the human visual gate (an enrolled signed PASS of the built candidate, [[LBA-REQ-057]]) pass, AND both name the SAME net-staged candidate ([[LBA-REQ-068]]/069) -- so a fail-closed gate proves the machine quorum, the human visual verdict, and the net stage all name one candidate (no machine-PASS-A + human-PASS-B).
- **Rationale:** `gateReleaseWithReview` already ANDs the machine + visual gates, but ANDs two INDEPENDENT decisions -- nothing checks that the machine quorum consensus, the visual verdict target, and the net-staged candidate are the SAME candidate, so a machine PASS of A could be published with a human PASS of B.
- **Fit criterion:** A pure rg-free verifier (`composite-release-decision.mjs`) REUSES gateReleaseWithReview + adds the cross-gate binding (quorum consensus.version/sourceCommit == candidate == visual target, staged over net by a WIN drive); seals one real round (ext 0.5.0: passing quorum + enrolled sign-off + signed visual PASS + net stage) into a committed receipt; digest + verdict re-derive deterministically.
- **Verification:** `node reviewer-workstation/composite-release-decision.selftest.mjs` (7/7) + the committed receipt (both gates + binding + digest via the verifier main); gated by `composite-release-decision`.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0051]] -- composite release decision, off GitHub Discussions -- productized)
- Statement: The system shall record, as a committed fail-closed receipt, that a release candidate publishes
  ONLY when BOTH the machine corroboration gate (a quorum verdict + an enrolled sign-off over it, [[ADR-0018]]) AND
  the human visual gate (an enrolled signed PASS of the built candidate, [[LBA-REQ-057]]) pass, AND both name the
  SAME net-staged candidate ([[LBA-REQ-068]]/069) -- so a fail-closed gate proves the machine quorum, the human
  visual verdict, and the net stage all name one candidate (no machine-PASS-A + human-PASS-B).
- Rationale: `gateReleaseWithReview` already ANDs the machine gate (`gateReleasePublish`, [[ADR-0018]]) + the visual
  gate (`gateVisualReview`, [[ADR-0037]]), but ANDs two INDEPENDENT decisions -- nothing checks that the machine
  quorum consensus (version + sourceCommit), the visual verdict target (component/version/commit/vsixSha256), and
  the net-staged candidate are the SAME candidate, so -- in principle -- a machine PASS of candidate A could be
  published with a human PASS of candidate B.
- Acceptance Criteria:
  - A committed receipt (`reviewer-workstation/composite-release-decision-receipt.json`, schema
    `composite-release-decision-receipt@1`) records a passing machine gate (`gateReleasePublish`: quorum PASS +
    an enrolled sign-off over the quorum digest) AND a passing visual gate (`gateVisualReview`: an enrolled signed
    PASS), for ONE candidate.
  - The verifier (`composite-release-decision.mjs`) REUSES `gateReleaseWithReview` and FAILS CLOSED unless BOTH
    gates publish AND the machine quorum consensus (version + sourceCommit), the visual verdict target, and a
    matched `WIN` net staging drive all name the SAME candidate; it re-derives the decision + binding + digest
    DETERMINISTICALLY (no VM / network / live human). Selftest 7/7.
  - Comms-only holds ([[ADR-0003]]): the staging frame is a one-line status frame, never run data.
- Change Guidance: the verifier + selftest + receipt live under `reviewer-workstation/`
  (`composite-release-decision.mjs` / `.selftest.mjs` / `composite-release-decision-receipt.json`); gate
  `composite-release-decision` in `verify-local-gates`. The machine gate (`experiments/acg-reviewer/sign-off.mjs`),
  the visual gate + composer (`experiments/handoff-beacon/reviewerVerdict.mjs` + `release-with-review.mjs`), and
  the candidate-binding helpers (`reviewer-workstation/release-with-review-drive.mjs`) are all REUSED unchanged.
  Authored under the singular-requirement directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0051]]
- **Tests:** [[T-070]]
- **RTM statement:** The system shall record, as a committed fail-closed receipt, that a release candidate publishes ONLY when BOTH the machine corroboration gate (a quorum verdict + an enrolled sign-off over it, [[ADR-0018]]) AND the human visual gate (an enrolled signed PASS of the built candidate, [[LBA-REQ-057]]) pass, AND both name the SAME net-staged candidate ([[LBA-REQ-068]]/069) -- so a fail-closed gate proves the machine quorum, the human visual verdict, and the net stage all name one candidate.
- **Code references:**
  - [reviewer-workstation/composite-release-decision.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision.mjs)
  - [reviewer-workstation/composite-release-decision.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision.selftest.mjs)
  - [reviewer-workstation/composite-release-decision-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/composite-release-decision-receipt.json)
  - [reviewer-workstation/assemble-composite.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/assemble-composite.mjs)
  - [reviewer-workstation/assemble-composite.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/assemble-composite.selftest.mjs)
  - [experiments/handoff-beacon/release-with-review.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/release-with-review.mjs)
  - [experiments/acg-reviewer/sign-off.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/acg-reviewer/sign-off.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)

### RTM notes

[[ADR-0051]] composite release decision (capstone): binds the machine corroboration gate (gateReleasePublish, [[ADR-0018]]/LBA-REQ-027) to the human visual gate (gateVisualReview, [[LBA-REQ-057]]) over the SAME net-staged candidate ([[LBA-REQ-068]]/069). The verifier composite-release-decision.mjs REUSES gateReleaseWithReview (which composes gateReleasePublish + gateVisualReview) + candidatesMatch/stagedOk + adds the cross-gate binding: the machine quorum consensus.version/sourceCommit == the candidate == the visual verdict target, and the candidate was staged over net by a matched WIN drive. The committed composite-release-decision-receipt@1 seals one real round (ext 0.5.0: passing 2-witness quorum + an enrolled sign-off over the quorum digest + an enrolled signed visual PASS + the net staging drive rev-1785753563), one reviewer signing both gates with one enrolled Ed25519 key; re-derives the decision + binding + digest deterministically + fails closed unless both gates publish AND both name the staged candidate (or on a tampered digest); selftest 7/7; gate composite-release-decision. No gate reinvented. Comms-only ([[ADR-0003]]).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
