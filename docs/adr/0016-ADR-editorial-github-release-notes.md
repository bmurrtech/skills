# Editorial GitHub Release notes; CHANGELOG stays the engineering record

<!-- File: docs/adr/0016-ADR-editorial-github-release-notes.md -->

## Status
Accepted
- **Date:** 2026-12-26
- **Supersedes:** [0015-ADR-donation-cta-changelog-release-notes.md](0015-ADR-donation-cta-changelog-release-notes.md)
- **Superseded by:** —
- **Related ADRs:** [0005-ADR-skills-release-artifact.md](0005-ADR-skills-release-artifact.md), [0013-ADR-prd-tracking-choice.md](0013-ADR-prd-tracking-choice.md)
- **Related PRDs:** —

## Context and Problem Statement

GitHub Release bodies were a verbatim extract of the dated `CHANGELOG.md`
section. Local-only and internal engineering bullets (agent scaffolds,
`.scratch/` pads, gitignore lines for local dirs) therefore appeared on the
public Release page. How should public notes, CHANGELOG, Donation CTA, and
the wrap script relate?

## Decision Drivers

* Public GitHub notes are product communication: features, security, user
  benefit — not a dump of every code change
* `CHANGELOG.md` remains the Keep a Changelog engineering / operator record
* Local-only and gitignored work must not appear in CHANGELOG or public notes
* Tag workflow still owns `gh release create` (ADR 0005 dogfood)
* Donation CTA stays opt-in; extractor SoT stays under `skills/release/scripts/`
* Missing notes or missing CHANGELOG heading must hard-stop publication

## Considered Options

* Keep CHANGELOG-extract as the GitHub body (ADR 0015 notes path)
* Agent composes editorial notes; workflow wraps `docs/releases/<version>.md`
  and links CHANGELOG; CTA footer unchanged
* Skill-only `gh release create` notes (bypass the tag workflow)

## Decision Outcome

Chosen option: "Agent composes editorial notes; workflow wraps `docs/releases/<version>.md` and links CHANGELOG; CTA footer unchanged", because public readers need benefit-oriented notes, CHANGELOG can stay technical, and workflow-owned publication stays intact.

Donation CTA via setup, FUNDING.yml preference, and single SoT wrap script
from ADR 0015 remain in force.

### Consequences

* Good, because GitHub Releases lead with user-facing value and link to CHANGELOG
* Good, because local-only noise is excluded at CHANGELOG hygiene and again at editorial filter
* Good, because CI still publishes deterministically from a committed notes file
* Bad, because each cut needs a composed `docs/releases/<version>.md` before tag
* Bad, because notes quality depends on editorial judgment, not a mechanical extract

### Confirmation

- **`release`** writes `docs/releases/<version>.md` using editorial + format refs
- Wrap script requires that file and a dated CHANGELOG heading; does not paste CHANGELOG
- `.github/workflows/release.yml` fails if the notes file is missing
- **`upkeep`** omits local-only bullets from CHANGELOG
- Donation CTA footer behavior unchanged
- `tests.test_changelog_release_notes` asserts editorial body, CHANGELOG link, and no CHANGELOG dump

## Pros and Cons of the Options

### Keep CHANGELOG-extract as the GitHub body

* Good, because fully deterministic and no extra file
* Bad, because public notes inherit engineering and local-only bullets
* Why not chosen: fails the product-communications driver

### Editorial notes file + wrap script (chosen)

* Good, because workflow ownership, CTA footer, and a reviewable public body
* Bad, because an extra committed artifact per version

### Skill-only `gh release create` notes

* Good, because the agent can publish prose directly
* Bad, because it competes with workflow-owned publication
* Why not chosen: breaks dogfood “workflow owns create” (ADR 0005 / 0015)

## Assumptions

- Keep a Changelog dated headings use `## [<version>]` (optional ` - YYYY-MM-DD`).
- CTA footer prefers FUNDING.yml; CONTEXT URL fallback; omit if neither.
- No backfill required for prior tags.
- Bootstrap still copies the wrap script to consumer `scripts/`.
- **Human review:** autonomous judgment — public notes live at `docs/releases/<version>.md`
  - Source: model-only (user asked for a GitHub format ref and CHANGELOG link; did not name the path)
  - Cue: tracked, versioned, outside the skills tarball (`docs/` excluded by ADR 0005 packaging)

## Constraints

- Do **not** paste the dated CHANGELOG section into GitHub Release notes.
- Do **not** invent donation URLs.
- Do **not** reintroduce a second tracked wrap-script copy under library `scripts/`.
- Hard-stop when the notes file or CHANGELOG version heading is missing.
- Do **not** publish local-only / gitignored work in CHANGELOG or public notes.

## Implementation Notes (Normative)

- Editorial body: `docs/releases/<version>.md`
- Format + filter: `skills/release/references/github-release-format.md`, `skills/release/references/editorial-notes.md`
- CHANGELOG hygiene: `skills/upkeep/references/changelog-hygiene.md`
- Wrap SoT: `skills/release/scripts/changelog_release_notes.py`
- Dogfood: `.github/workflows/release.yml`
- Tests: `tests/test_changelog_release_notes.py`

## References

- [0005-ADR-skills-release-artifact.md](0005-ADR-skills-release-artifact.md)
- [0015-ADR-donation-cta-changelog-release-notes.md](0015-ADR-donation-cta-changelog-release-notes.md)
- Glossary: Donation CTA, FUNDING.yml, Release notes
