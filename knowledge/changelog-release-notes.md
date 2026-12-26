---
title: Changelog release notes
description: Seam map for editorial GitHub notes wrap + Donation CTA footer used by release CI.
type: test-map
tags: [tests, release, changelog, funding]
---

# Changelog release notes (test map)

## Seam

`skills/release/scripts/changelog_release_notes.py` — wrap
`docs/releases/<version>.md`; require dated CHANGELOG heading; append optional
artifact blurb and CHANGELOG link; CTA footer from `.github/FUNDING.yml` or
CONTEXT URL fallback. Does not paste the CHANGELOG section. Single SoT (no
repo-`scripts/` twin).

## Run

```bash
python3 -m unittest tests.test_changelog_release_notes -v
```

## Tests

- `tests/test_changelog_release_notes.py`

## Related

- ADR: [0016-ADR-editorial-github-release-notes.md](../docs/adr/0016-ADR-editorial-github-release-notes.md)
- Glossary: Donation CTA / FUNDING.yml / Release notes
