# LBA-REQ-103: Obsidian-ready wiki generated from docs

## Governed requirement

- **Requirement:** The system shall publish the repository wiki as an Obsidian vault generated from `docs/`, in which every requirement note links its tests and decisions.
- **Rationale:** The operator could not open the wiki in Obsidian (1.5.2 Marketplace rejection, #64), and hand-maintained pages drift from the governed sources, so the wiki is derived from `docs/`.
- **Fit criterion:** `node scripts/build-wiki.mjs` passes: every wikilink resolves, no aliased wikilink or relative Markdown link remains, every image is in the vault, every note is reachable from Home, every `LBA-REQ` note links its RTM tests and ADR-index decisions, two builds are byte-identical, and eight negative controls fail closed; after publishing, `--check` finds no drift in a fresh wiki clone.
- **Verification:** Run `node scripts/build-wiki.mjs`; gated by `wiki-vault` in `verify-local-gates`; the `wiki-publish` workflow verifies the published wiki with `--check`.

## Specification

- Status: Proven
- Area: Information for users / configuration management (ISO/IEC/IEEE 26514 delivery; [[ADR-0089]])
- Statement: The system shall publish the repository wiki as an Obsidian vault generated
  from `docs/`, in which every requirement note links its tests and decisions.
- Rationale: The operator could not open the wiki in Obsidian (#64). Deriving the wiki
  from `docs/`, the governed source, keeps it current by construction.
- Acceptance Criteria:
  - `scripts/build-wiki.mjs` builds the vault from `docs/` only: `Home`, the
    specification notes, one note per requirement (`requirements/LBA-REQ-NNN`), test
    item (`tests/T-NNN`), and ADR (`architecture/ADR-NNNN`), every other `docs/` page,
    the documentation images, and the `.obsidian/` settings.
  - Links are alias-free `[[Page]]` wikilinks that Obsidian and the GitHub wiki read
    the same way; links to other repository files and explicit `owner/repo#N` issue
    references become GitHub URLs. A bare `#N` stays text.
  - `--out` writes only into an empty directory, a wiki clone, or a vault the generator
    wrote, never into the repository or one of its parents.
  - Validation fails closed on an unresolved or aliased wikilink, a relative Markdown
    link, an image missing from the vault, a note unreachable from `Home`, a requirement
    note missing a test or decision link, or two builds that differ. Negative controls
    prove the detectors.
  - The `wiki-publish` workflow publishes every `develop` change to `docs/` and verifies
    the published wiki with `--check`.
- Verification: `node scripts/build-wiki.mjs` (the `wiki-vault` gate) and the
  `wiki-publish` drift check.

## Traceability

- **Specification:** [[Software-Requirements-Specification]]
- **Status:** Proven (see [[Requirements-Traceability-Matrix]])
- **Architecture view:** §3.8 Configuration-management & assurance in [[Architecture-Packet]]
- **Decisions:** [[ADR-0089]]
- **Tests:** [[T-103]]
- **RTM statement:** The system shall publish the repository wiki as an Obsidian vault generated from docs/, in which every requirement note links its tests and decisions.
- **Code references:**
  - [scripts/build-wiki.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/scripts/build-wiki.mjs)
  - [.github/workflows/wiki-publish.yml](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/.github/workflows/wiki-publish.yml)
  - [experiments/verify-local-gates.mjs](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/experiments/verify-local-gates.mjs)
  - [[ADR-0089]]

### RTM notes

Generated wiki ([[ADR-0089]], #64): build-wiki.mjs derives an Obsidian vault from docs/ with one note per requirement, test item, and ADR. The wiki-vault gate validates it (resolved alias-free wikilinks, no relative links, images in the vault, every note reachable from Home, requirement notes linked to their tests and decisions, deterministic output) and proves each detector with a negative control; wiki-publish pushes it to the .wiki.git repository on develop and re-clones it for a --check drift comparison.

---

Generated from [docs/requirements/srs.md](https://github.com/svelderrainruiz/labview-benchmark-actor/blob/develop/docs/requirements/srs.md) on `develop`. Edit the source in the repository, not this page.
