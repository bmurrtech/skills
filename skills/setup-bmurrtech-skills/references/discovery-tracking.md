# Discovery records — enable + tracking choice

Read during **Present and confirm** and **Write** when applying or flipping
`docs/discovery/` enablement and track-vs-ignore policy. Pattern mirrors
[prd-tracking.md](prd-tracking.md) / [ADR 0013](../../../docs/adr/0013-ADR-prd-tracking-choice.md)
(no separate ADR yet).

Bundles under `docs/discovery/` may hold personal and client-confidential data:
names, emails, titles/roles, client business details, pain points, stakeholder
sentiment, tech stack/systems, and similar evidence-derived fields.

Useful for business analysts and forward-deployed engineers using **`discovery`**.
Repos that never run discovery can leave it **Off**.

## Two-gate prompt (always re-ask)

Always re-ask on every setup run (idempotent flip path). Show **detected**
state first, then both gates:

```text
**Detected:** docs/discovery/ is <off | ignored | tracked | unset | conflict>

**Enable discovery records?** (setup — not grill-me next-step A/B/C)
Team OKF under docs/discovery/<team>/ for prep → capture → brief → rank
(business analysis / FDE stakeholder work). Can include names, emails,
titles/roles, client details, pain points, sentiment, stack.

**No)** Leave discovery **off** — no discovery ignore line, no discovery
    AGENTS/CONTEXT surface, no docs/discovery/ provision
**Yes)** Enable discovery — then choose Commit A/B below

➡️ **No** (default; no reply / LGTM / bare affirmatives → No)

If **Yes**:

**Commit discovery records?** (setup policy A/B)
**A)** Keep `docs/discovery/` **ignored** (gitignored) — default; keeps
    PII/client data out of VCS unless you opt in
**B)** **Track** `docs/discovery/` — shareable for teammates + remote agents.
    Prefer a **private** repo (never public). Unsure? See
    https://github.com/bmurrtech/skills/blob/main/docs/how-to-discovery.md
    (Personal data) and
    https://github.com/bmurrtech/skills/blob/main/docs/how-to-bmurrtech-skills.md
    (Discovery records).

➡️ **A** (default after Yes; silence / LGTM / affirmatives → A)
```

If Explore found **conflict**: state both facts; recommend resolve (remove ignore
**or** untrack) before applying; still accept Off / A / B as the target policy.

## Detect (Explore)

Let `ignore` = `.gitignore` has a `docs/discovery` ignore line (`/docs/discovery/`,
`docs/discovery/`, `docs/discovery/**`, or equivalent). Treat `/docs/discovery/`
and `docs/discovery/` as the same surface.

Let `tracked_files` = `git ls-files docs/discovery` is non-empty.

Let `surface` = AGENTS overview/structure/Git bullets (or CONTEXT stub lines)
that state discovery policy (ignored, tracked, or enablement).

Classify **exactly one** (evaluate in this order):

| Order | Class | Evidence |
|-------|-------|----------|
| 1 | `conflict` | `ignore` **and** `tracked_files` |
| 2 | `ignored` | `ignore` **and not** `tracked_files` |
| 3 | `tracked` | **not** `ignore` **and** `tracked_files` |
| 4 | `off` | **not** `ignore` **and not** `tracked_files` **and not** `surface` |
| 5 | `unset` | **not** `ignore` **and not** `tracked_files` **and** `surface` (stale prose without ignore/track files — treat as needs write) |

Greenfield with no discovery mentions → **`off`**.

## Target files (only these for this choice)

| File | Role |
|------|------|
| `.gitignore` | Presence/absence of `docs/discovery` ignore lines |
| `AGENTS.md` | Overview / structure / Git & PR bullets that state discovery policy |
| `CONTEXT.md` | Short discovery policy pointer — **only** when creating the stub **or** user confirmed editing an existing file |
| `CLAUDE.md` | If AGENTS body changed and CLAUDE is the pointer → refresh |

Do **not** invent a policy marker file. Do **not** create library how-tos in the consumer.

## Write matrix

### Off — discovery disabled

1. **`.gitignore`:** remove only `docs/discovery` ignore lines this skill owns (same ownership list as B below). Leave all other ignores untouched.
2. **`AGENTS.md`:** remove setup-owned discovery overview / structure / Git bullets (ignored **and** tracked variants). Do not leave a “discovery off” ops essay.
3. **`CONTEXT.md`:** if stub create or edit allowed — remove setup-owned discovery gloss/hard-rule lines.
4. Do **not** create `docs/discovery/` or a discovery index stub.
5. Report: discovery **Off**. If flipping from tracked files still in the index, warn; offer `git rm -r --cached docs/discovery` **only after explicit confirm** (do not run unprompted). Existing on-disk ignored files may remain; they are simply ungoverned by setup until re-enabled.

### A — enabled + ignore

1. **`.gitignore`:** ensure a distinct `/docs/discovery/` entry (append if missing). Prefer append over rewrite. Contiguous comment optional, e.g. “Discovery OKF — default ignored (setup A); track via setup B.”
2. **`AGENTS.md`:** set policy lines to local/ignored:
   - Overview: discovery records under gitignored `docs/discovery/`
   - Structure: `docs/discovery/` — discovery OKF (ignored)
   - Git & PR: include `docs/discovery/` among ignored trees in the never-commit-secrets bullet; **remove** any “tracked by setup choice” discovery bullet
3. **`CONTEXT.md`:** if stub create or edit allowed — one hard-rule / gloss line: discovery records ignored (ADRs tracked); cite setup / how-tos, do not duplicate AGENTS bullets.
4. Report: policy **A** (enabled). If flipping from tracked files still in the index, warn; offer `git rm -r --cached docs/discovery` **only after explicit confirm**.

### B — enabled + track (commit)

1. **`.gitignore`:** remove only `docs/discovery` ignore lines this skill owns (`/docs/discovery/`, `docs/discovery/`, `/docs/discovery/*`, `docs/discovery/**`, and a contiguous comment line that documents `docs/discovery` ignore/track policy). Leave all other ignores untouched.
2. **`AGENTS.md`:** set policy lines to tracked:
   - Overview: discovery records under `docs/discovery/` (tracked)
   - Structure: `docs/discovery/` — discovery OKF (tracked)
   - Git & PR: **omit** `docs/discovery/` from ignored trees; add:
     - `` `docs/discovery/` **is tracked by setup choice** (not in `.gitignore`) — keep the repo **private**; see how-to-discovery Personal data. ``
3. **`CONTEXT.md`:** if stub create or edit allowed — one hard-rule / gloss line: discovery tracked by setup choice; private-repo recommend; cite setup/how-tos.
4. Report: policy **B** (enabled); remind private-repo; next **`commit`** can add `docs/discovery/` files.

### Idempotent no-op

| Chosen | Already matches when |
|--------|----------------------|
| **Off** | class is `off` **and** no setup-owned discovery surface remains |
| **A** | class is `ignored` **and** AGENTS (and CONTEXT when in scope) already state ignore |
| **B** | class is `tracked` **and** AGENTS (and CONTEXT when in scope) already state track |

`unset` and `conflict` are **never** no-ops — always apply the write matrix (after conflict warning).

Skip matching surfaces; report “already Off/A/B”.

### Patch discipline

- Prefer surgical line replace for known setup-owned bullets over rewriting whole AGENTS/CONTEXT.
- Ambiguous existing prose → show proposed diff bullets; ask once before replace.
- Never silent-overwrite unrelated sections.
- Ops detail lives in **AGENTS**; CONTEXT keeps a short pointer only (no glossary↔ops duplication).

## AGENTS bullet templates

### A — Overview / Structure

```markdown
<!-- Overview (adapt to surrounding sentence) -->
… discovery records under gitignored `docs/discovery/` (setup **A**) …

<!-- Structure -->
- `docs/discovery/` — discovery OKF (ignored)
```

### A — Git & PR (secrets line)

```markdown
- Never commit secrets or ignored trees (`pm/`, `docs/prd/`, `docs/discovery/`, `.scratch/`, agent dirs, `.env`).
```

(Include `docs/prd/` only when PRD policy is also **A**; omit it when PRD is **B**.)

### B — Overview / Structure

```markdown
<!-- Overview (adapt to surrounding sentence) -->
… discovery records under `docs/discovery/` (tracked; setup **B**; keep repo private) …

<!-- Structure -->
- `docs/discovery/` — discovery OKF (tracked)
```

### B — Git & PR

```markdown
- Never commit secrets or ignored trees (`pm/`, …, `.scratch/`, agent dirs, `.env`).
- `docs/discovery/` **is tracked by setup choice** (not in `.gitignore`) — keep the repo **private**; Personal data: how-to-discovery.
```

(Omit `docs/discovery/` from the ignored-trees list; keep `docs/prd/` in that list only when PRD policy is **A**.)

### Off

No discovery overview / structure / Git bullets. Secrets line omits `docs/discovery/`.

## Boundaries

- Do **not** default to Yes or B on silence — silence / LGTM / bare affirmatives → **No** (Off); after Yes, silence → **A**.
- Do **not** `git rm --cached` without explicit confirm.
- Do **not** invent a discovery policy marker file.
- Do **not** let **`upkeep`** “heal” B or Off by re-adding `/docs/discovery/` — upkeep has no gitignore discovery mandate.
- On **B**, always surface the private-repo recommendation and the two how-to links from the prompt.
- Re-runs must be able to flip Off ↔ A ↔ B without requiring a marker file.
