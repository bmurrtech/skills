# CHANGELOG hygiene

Read when adding or editing `CHANGELOG.md` bullets (ordinary Unreleased or
release-cut). Public GitHub Release notes are **not** this file — **`release`**
composes those and only **links** here.

## What belongs

Keep a Changelog is the **engineering / operator record** of notable
**tracked** change:

- User-facing or operator-facing behavior (skills, install contract, CLI)
- Packaging, CI, and workflow that operators run
- ADRs and docs that change how the project is operated

Skip pure typo/noise.

## What stays out

Do **not** list local-only or untracked work:

- Agent scratch pads (`.scratch/` and similar)
- Local PM / notes trees (`pm/`)
- Agent install homes (`.agents/`, `.claude/`, `.cursor/`)
- Gitignore-only edits whose sole effect is hiding those local paths
- Untracked experiments and machine-local tooling

If a tracked operator change and a local-only change landed in the same
session, record only the tracked operator change.

## Public vs CHANGELOG

CHANGELOG may stay technical. GitHub Release notes must not paste this file.
Editorial rules and GitHub shape live under **`release`**:
[`../../release/references/editorial-notes.md`](../../release/references/editorial-notes.md),
[`../../release/references/github-release-format.md`](../../release/references/github-release-format.md).

## Done when

Unreleased (or the dated cut) lists notable tracked change only; local-only
items from the session are absent.
