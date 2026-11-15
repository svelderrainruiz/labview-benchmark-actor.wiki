# LBA-REQ-069: Release-with-review drive (bind the net-staged candidate to the signed + announced verdict)

## Governed requirement

- **Requirement:** The system shall record, as a committed fail-closed receipt, that ONE release-with-review loop is bound to a single candidate over the net-only bus -- the reviewer VM staged the candidate over `lbabus net`, a human Ed25519-signed a visual PASS/FAIL of THAT candidate (component/version/commit/vsixSha256), and the signed verdict announced over `net` with its semantic type -- so a fail-closed gate proves the staged, signed, and announced candidate are the SAME (no stage-one / sign-another / announce-a-third).
- **Rationale:** [[LBA-REQ-068]] (stage over net), [[LBA-REQ-057]] (signed visual verdict), and [[LBA-REQ-058]] (bus announce) were each proven in isolation; nothing bound them to one candidate in one loop, so the staging, the signed verdict, and the announce could drift apart. `gateReleaseWithReview` composes visual review with the MACHINE gate, not with a net-staged candidate.
- **Fit criterion:** A pure rg-free verifier (`release-with-review-drive.mjs`) REUSES verifyReviewerVerdict/gateVisualReview/buildVerdictBusPost + adds the binding (staged WIN drive <-> verdict target <-> derived announce), sealing one real round (ext 0.5.0 staged over net, signed PASS, announced RESOLVED) into a committed receipt; the digest + verdict re-derive deterministically.
- **Verification:** `node reviewer-workstation/release-with-review-drive.selftest.mjs` (7/7) + the committed receipt (binding + digest via the verifier main); gated by `release-with-review-drive`.

## Specification

- Status: Proven
- Area: Deployment / agentic ([[ADR-0050]] -- release-with-review drive, off GitHub Discussions -- productized)
- Statement: The system shall record, as a committed fail-closed receipt, that ONE release-with-review loop is
  bound to a single candidate over the net-only bus -- the reviewer VM staged the candidate over `lbabus net`, a
  human Ed25519-signed a visual PASS/FAIL of THAT candidate (component/version/commit/vsixSha256), and the signed
  verdict announced over `net` with its semantic type -- so a fail-closed gate proves the staged, signed, and
  announced candidate are the SAME (no stage-one / sign-another / announce-a-third).
- Rationale: [[LBA-REQ-068]] (stage over net), [[LBA-REQ-057]] (signed visual verdict), and [[LBA-REQ-058]] (bus announce)
  were each proven in ISOLATION; nothing bound them to one candidate in one loop, so -- in principle -- the VM
  could stage candidate A, the human sign B, and the bus announce C. `release-with-review.mjs`
  (`gateReleaseWithReview`) composes the visual verdict with the MACHINE gate (`gateReleasePublish`, [[ADR-0018]]),
  not with a net-staged candidate.
- Acceptance Criteria:
  - A committed receipt (`reviewer-workstation/release-with-review-drive-receipt.json`, schema
    `release-with-review-drive-receipt@1`) binds a matched `WIN` staging drive over `net` ([[LBA-REQ-068]]) to a
    signed reviewer verdict ([[LBA-REQ-057]]) whose `target` is the SAME candidate, and to a `net` announce
    ([[LBA-REQ-058]]) correctly derived from the signed verdict (type/task/ref).
  - The verifier (`release-with-review-drive.mjs`) REUSES `verifyReviewerVerdict` / `gateVisualReview` /
    `buildVerdictBusPost` and FAILS CLOSED on a candidate the verdict did not cover, a sign-off that does not
    verify against the enrolled key, a gate that would not publish, a mis-derived announce, or a tampered digest;
    it re-derives the binding + verdict + digest DETERMINISTICALLY (no VM / network / live human). Selftest 7/7.
  - Comms-only holds ([[ADR-0003]]): the staged + announced frames are one-line status frames, never run data.
- Change Guidance: the verifier + selftest + receipt live under `reviewer-workstation/`
  (`release-with-review-drive.mjs` / `.selftest.mjs` / `release-with-review-drive-receipt.json`); gate
  `release-with-review-drive` in `verify-local-gates`. The verdict signing scheme is REUSED unchanged from
  `experiments/handoff-beacon/reviewerVerdict.mjs` ([[LBA-REQ-057]]/058). Refreshing to a future release = a new
  candidate identity + a fresh signed verdict + a fresh staging drive. Authored under the singular-requirement
  directive (one `shall`).

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.2 Deployment in [[Architecture-Packet]]
- **Decisions:** [[ADR-0050]]
- **Tests:** [[T-069]]
- **RTM statement:** The system shall record, as a committed fail-closed receipt, that ONE release-with-review loop is bound to a single candidate over the net-only bus -- the reviewer VM staged the candidate over lbabus net, a human Ed25519-signed a visual PASS/FAIL of THAT candidate (component/version/commit/vsixSha256), and the signed verdict announced over net with its semantic type -- so a fail-closed gate proves the staged, signed, and announced candidate are the SAME.
- **Code references:**
  - [reviewer-workstation/release-with-review-drive.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/release-with-review-drive.mjs)
  - [reviewer-workstation/release-with-review-drive.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/release-with-review-drive.selftest.mjs)
  - [reviewer-workstation/release-with-review-drive-receipt.json](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/release-with-review-drive-receipt.json)
  - [experiments/handoff-beacon/reviewerVerdict.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/handoff-beacon/reviewerVerdict.mjs)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [reviewer-workstation/release-stage-win.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/release-stage-win.mjs)
  - [reviewer-workstation/release-stage-win.selftest.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/reviewer-workstation/release-stage-win.selftest.mjs)

### RTM notes

[[ADR-0050]] release-with-review drive: binds the net-staged candidate ([[LBA-REQ-068]]) to the signed visual verdict ([[LBA-REQ-057]]) announced over net ([[LBA-REQ-058]]) -- all bound to the same candidate. The verifier release-with-review-drive.mjs REUSES verifyReviewerVerdict/gateVisualReview/buildVerdictBusPost from reviewerVerdict.mjs + adds the binding: a matched WIN staging drive over net, the verdict target == the staged candidate (component/version/commit/vsixSha256), the enrolled Ed25519 sign-off verifies + the visual-review gate publishes, and the net announce is correctly derived (type/task/ref). The committed release-with-review-drive-receipt@1 seals one real round (ext 0.5.0 staged over net task rev-1785753563, signed PASS by reviewer@vi-tech.nl, announced RESOLVED on extension-release-0.5.0); re-derives the binding + verdict + digest deterministically + fails closed on a candidate mismatch, an unverified sign-off, a non-publishing gate, a mis-derived announce, or a tampered digest; selftest 7/7; gate release-with-review-drive. Comms-only ([[ADR-0003]]).

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
