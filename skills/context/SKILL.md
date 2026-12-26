---
name: context
description: >
  Maintain CONTEXT.md and the knowledge/ OKF memory bundle (glossary L1 +
  concepts). Use when domain terms resolve or change, after implement or
  code-review, when adding OKF concepts, when progressive-disclosure load
  shape drifts, or when glossary and AGENTS.md risk duplicating each other.
---

# context

Own the glossary and OKF progressive-disclosure **memory** corpus under
`knowledge/`. Do not edit `AGENTS.md` or `CLAUDE.md` — that is `upkeep`.

**Lean L1:** `CONTEXT.md` holds short term lines (definition + `_Avoid_` +
pointer). Depth lives in `knowledge/<slug>.md` (L2). ADRs, how-tos, scripts,
and other linked artifacts load only when the task needs them (L3). Prefer
updating an existing concept over minting a duplicate.

## Completion bar

Done when: every new or changed term is in `CONTEXT.md`; affected
`knowledge/` concepts and `knowledge/index.md` match; no ops commands were
pasted into the glossary; session memory review ran (or explicitly nothing
to persist).

## Workflow

### 1. Load the SoT

Read `CONTEXT.md` and `knowledge/index.md`. Note existing terms and concept
paths. Do not blanket-load every concept file.

**Done when:** current language map is in hand.

### 2. Capture resolved terms

For each settled term: one or two sentences, `_Avoid_` aliases, no
implementation detail. Prefer a one-line pointer to `knowledge/<slug>.md`
when depth already exists or is about to be written. Update `CONTEXT.md`
immediately — do not batch.

**Done when:** Language section reflects the session’s resolved vocabulary
without essay-length glossary bodies.

### 3. Maintain OKF concepts

**Search before write:** scan `knowledge/index.md` (and open a candidate
concept if the blurb matches) before creating a new file.

When a term needs depth beyond the glossary line, add or update
`knowledge/<slug>.md` with YAML frontmatter (`title`, `description`, `type`,
optional `tags`) and link it from `knowledge/index.md` with a one-line blurb.

Qualify inference vs verified fact when that distinction matters. Do not
present agent guesses as human-verified.

**Done when:** index entries match files on disk; links resolve.

### 4. Memory review

After substantial work, ask: what should a future agent know that is not
already in CONTEXT/knowledge? Persist only durable project knowledge
(facts, decisions, constraints, discoveries). Skip greetings, chain-of-thought,
ephemera, and anything already in `AGENTS.md` or easily re-derived from the
repo.

**Done when:** needed updates applied, or explicit “nothing to persist.”

### 5. Anti-duplication check

If `AGENTS.md` restates a glossary definition, leave a note for `upkeep` to
replace with a link — do not rewrite `AGENTS.md` yourself unless the user
explicitly asked this skill to fix both (default: do not).

**Done when:** glossary remains the only definition SoT.

## Boundaries

- Do not edit `AGENTS.md` or `CLAUDE.md` (except when the user explicitly
  asked this skill to fix both).
- Do not paste ops commands into `CONTEXT.md`.
- Do not rename the OKF bundle away from `knowledge/` or invent a parallel
  memory tree (no `.memory/`, no Hermes-style always-on `MEMORY.md`).
- Do not store trivial conversation or private chain-of-thought in OKF.
- Do not claim persistence unless the write succeeded.

## Format pointers

- Glossary shape: term, short definition, `_Avoid_`, optional depth link
- Bundle entry: [knowledge/index.md](../../knowledge/index.md)
- Hard rules live in [CONTEXT.md](../../CONTEXT.md)
