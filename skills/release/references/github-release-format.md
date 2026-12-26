# GitHub Release format

Read when composing public GitHub Release notes, scaffolding a tag workflow
that publishes those notes, or checking a notes file before tag.

**Public notes** are product communication. **`CHANGELOG.md`** is the
engineering record. Notes **link** to CHANGELOG; they do not paste it.

Home for the composed body: `docs/releases/<version>.md` (semver, no leading
`v`). The wrap script appends install/artifact blurb, the CHANGELOG link if
missing, and the Donation CTA footer.

## Shape

Omit any section that would be empty. Keep the page visually clean.

```markdown
# What's New in [Product] [Version]

**Released:** [Release Date]

[One short paragraph: overall value. Lead with the most meaningful
user-facing improvement.]

## Highlights

- **[Major feature]:** [What users can now do.]
- **[Security improvement]:** [What is better protected.]
- **[Major improvement]:** [What is faster, easier, or more reliable.]

## New Features

### [Feature Name]

[Capability, user benefit, and any important context.]

## Security & Privacy

- **[Improvement]:** [Security or privacy benefit in accessible language.]

## Improvements

- **[Improvement]:** [What is better and why users will notice.]

## Bug Fixes

- Fixed an issue where [user-visible problem], improving [user experience].

## Upgrade Notes

[Compatibility changes, required actions, migrations, or configuration.]

---

**Full technical changelog:** [CHANGELOG.md](CHANGELOG.md)
```

`## Highlights` is optional when the lead paragraph already carries the
release. Prefer `## Improvements` for reliability/performance; split
`## Performance & Reliability` only when that set is large enough to scan.

## Writing bar

Every published item answers at least one of:

1. What can I do now that I couldn't do before?
2. What is easier or faster?
3. What is more secure or private?
4. What frustrating problem has been resolved?
5. What do I need to do differently?

Plain language. Name the user benefit. Leave implementation, paths, and
internal module names in CHANGELOG.

| Engineering CHANGELOG | Public note |
|-----------------------|-------------|
| Asynchronous worker pool with retry semantics | Longer-running tasks finish more reliably, so work is less likely to stall mid-run. |
| Updated authentication middleware and token validation | Stronger account security: access checks better protect user accounts. |
| Fixed null pointer in transcript rendering when metadata is missing | More dependable transcript viewing when some details are unavailable. |

## Wrap (deterministic)

After the editorial body exists:

```bash
python3 scripts/changelog_release_notes.py \
  --version <semver> \
  --repo-root . \
  --extra-note "<optional install / artifact blurb>"
```

Default notes file: `docs/releases/<version>.md`. Override with
`--notes-file`. **SoT:**
[`../scripts/changelog_release_notes.py`](../scripts/changelog_release_notes.py).

The script still requires a dated `## [<version>]` CHANGELOG heading (cut
must exist). It does **not** copy that section into the GitHub body.

**CTA footer:** `.github/FUNDING.yml`, else Ko-fi / Buy Me a Coffee URLs in
`CONTEXT.md`; otherwise omit. `--no-cta` only when the operator wants a bare
body.

Dogfood: `.github/workflows/release.yml`. Decision:
[ADR 0016](../../../docs/adr/0016-ADR-editorial-github-release-notes.md).

## Done when

- Notes file matches this shape (empty sections omitted)
- Body does not paste the CHANGELOG section
- CHANGELOG link is present (in the file or added by the wrap script)
- Wrap script exits 0
