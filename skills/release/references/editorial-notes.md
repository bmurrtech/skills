# Editorial release notes

Read when composing public GitHub Release notes from CHANGELOG, commits,
PRs, issues, the release diff, or developer notes. Pair with
[github-release-format.md](github-release-format.md).

This is **editorial judgment**, not summarization. Discard most of an
engineering CHANGELOG when it has no meaningful user value — including
80–90% when that is what the evidence supports.

## Inputs

Dated CHANGELOG section for the authorized version, plus whatever of commits,
PRs, issues, release diff, and developer notes you need to judge user impact.
CHANGELOG remains SoT for *what shipped*; public notes are SoT for *what
users should hear*.

## Stage 1 — Change analysis

- Identify distinct changes; group related ones.
- Determine user impact.
- Classify: features, security/privacy, fixes, improvements, upgrade actions.
- Set aside internal engineering noise (see publishing priority).
- Flag unclear or unsupported claims — do not publish them as fact.

**Done when:** each candidate has a user-impact call and a class, or is
marked exclude / unclear.

## Stage 2 — Editorial filtering

- Rank by user relevance.
- Drop trivial changes.
- Rewrite in plain language (writing bar in the format ref).
- Prioritize new features and security.
- Consolidate overlapping fixes.
- Identify upgrade actions.

**Done when:** every kept item answers at least one writing-bar question;
excluded items are gone from the public body; upgrade actions are listed or
explicitly none.

## Publishing priority

| Change category | Public notes |
|-----------------|--------------|
| New user-facing features | Include |
| Significant feature enhancements | Include |
| Security and privacy improvements | Include |
| Important bug fixes | Include |
| Performance improvements | Include |
| UX and workflow improvements | Include when users will notice |
| Minor bug fixes | Usually omit; group if kept |
| Refactoring and internal architecture | Exclude |
| Dependency updates | Usually exclude |
| Test coverage improvements | Exclude |
| Developer tooling changes | Exclude |
| Documentation-only changes | Usually exclude |
| Local-only / gitignored / agent-home / scratch-pad work | Exclude |

Security improvements stay in even when users cannot see the code. They
support trust. A bug fix stays in when it resolves a meaningful user
problem, even if the patch was small.

Local-only examples that must not appear in public notes (or in CHANGELOG —
see **`upkeep`** [changelog hygiene](../../upkeep/references/changelog-hygiene.md)):
agent ops scaffolds, `.scratch/` pads, gitignore lines that only hide local
dirs (`/pm/`, `.agents/`, `.claude/`, ignored `docs/prd/`).

## Judgment checks

For every potential announcement:

- **User impact:** Does this materially affect the user?
- **Visibility:** Will users notice or benefit?
- **Importance:** Is this worth interrupting the user's attention?
- **Clarity:** Can this be explained without technical jargon?
- **Confidence:** Is the user benefit supported by the supplied evidence?

Drop the item when impact, importance, or confidence fails.

## Security publishing

- Do not exaggerate vulnerability severity.
- Do not claim a vulnerability was exploited unless documented.
- Do not claim a vulnerability is completely eliminated unless verified.
- Do not publish sensitive exploit details, credentials, or attack-enabling
  information.
- Flag security changes that need coordinated disclosure; do not publish
  sensitive details.

## Done when

Stage 1 and Stage 2 criteria hold; format ref shape is filled; public body
contains no local-only or CHANGELOG dump.
