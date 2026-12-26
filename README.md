# bmurrtech/skills

Opinionated skills library for agentic coding: reusable prompts and procedures that make coding agents predictable.

Built around [Open Knowledge Format (OKF)](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing): a vendor-neutral, agent- and human-friendly way to keep project metadata, context, and curated knowledge portable across tools and sessions.

- Progressive disclosure = token efficiency: agents load only the concepts they need, not the entire wiki, delivering the benefits of RAG without window bloat or text embedding pipelines
- Shared language and OKF memory live in the repo (`CONTEXT.md` Lean L1 + `knowledge/` concepts), never trapped in transient chat history
- Unified OKF shape for glossary, PRDs (ignore or track), optional discovery, and test maps means skills compose cleanly without custom glue

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/bmurrtech/skills?style=social)](https://github.com/bmurrtech/skills)
[![skills.sh](https://skills.sh/b/bmurrtech/skills)](https://skills.sh/bmurrtech/skills)

## Quick start

```bash
npx skills@latest add bmurrtech/skills --list
npx skills@latest add bmurrtech/skills
```

`--list` shows what the CLI finds before you install. To take everything without the picker, use `--all`. To take one skill:

```bash
npx skills@latest add bmurrtech/skills --skill grill-me
```

A full GitHub URL or a path into a skill folder works too.

New repo with no scaffold? After install, run **`setup-bmurrtech-skills`**.

### Pin to a release

Default `bmurrtech/skills` tracks the repo tip. To install a **specific GitHub Release** (stable or pre-release), append `@` + the tag:

```bash
npx skills@latest add bmurrtech/skills@v0.2.0 --list
npx skills@latest add bmurrtech/skills@v0.2.0 --all
npx skills@latest add bmurrtech/skills@v0.3.0 --skill discovery
```

Tags match [Releases](https://github.com/bmurrtech/skills/releases) (`v0.2.0` = Latest stable; `v…-rcN` = pre-release). A `/tree/<tag>` GitHub URL also works.

### Update installed skills

After a new release of this pack, refresh from **`bmurrtech/skills`**:

```bash
npx skills@latest add bmurrtech/skills --all
```

That reinstalls every skill in this repo (not every skill on your machine). Scope with `-g` (global) or omit for project. Named skills only: `npx skills@latest update grill-me create-prd` (`-p` / `-g` / `-y` still apply to `update`). To refresh already-installed skills without re-picking the package: `npx skills@latest update` (same `-p` / `-g` / `-y`). To stay on a pin, re-run `add` with the same `@v…` tag.

## How to use

Default cycle after install:

```text
/setup-bmurrtech-skills [if needed]
        |
        v
     /grill-me
        |
        +-- [decision?] --> /create-adr
        +-- [side idea?] --> /handoff → /idea  (.scratch/ideas/; not git)
        |                      └─ [list publicly?] → /roadmap
        v
      /create-prd
        |
        v
     /implement  (+ /tdd)
        |
        v
      /handoff  -->  /code-review   [fresh agent; recommended]
        |
        v
      /commit   [green checks + clean review]
        |
        +--> /merge    [integrate a PR]
        +--> /release  [cut a version]
```

Flows, branches, and every skill: **[docs/how-to-bmurrtech-skills.md](docs/how-to-bmurrtech-skills.md)**.

### Quick scenarios

| Situation | Skill |
|-----------|--------|
| Tests pass, code-review raised no issues, nothing left to implement | **`commit`** |
| Random idea mid-`grill-me` — park it without bloating the grill | **`handoff`** → **`idea`** (gitignored `.scratch/ideas/`) |
| Idea worth listing as a planned feature (no priority — public ledger) | **`roadmap`** → **`commit`** |
| Minting a skill or need help prompt-engineering agent instructions | **`writing-for-agents`** |
| AI jargon confusing — rephrase the last explanation | **`wait-what`** |
| README/guide instructions feel AI-sloppy — want aircraft-manual clarity | **`writing-for-humans`** |
| Integrating a reviewed PR under GitHub gates | **`merge`** |
| Cutting a version / tag after the build contract is green | **`release`** |
| Need an HTML diagram/slides/diff visual (draft) | **`visual-explainer`** → `.scratch/visuals/` |
| Same, but for the team / commit history / docs | **`visual-explainer`** → `docs/visuals/` |
| Unsure which visual mode fits the content | **`visual-explainer`** (suggests once, then waits) |
| Pasted meeting / talk transcript needs a retained-signal summary | **`summarize-transcript`** |
| BA: pain points, stakeholder sentiment, high-impact use cases from messy notes/transcripts; prioritize by business impact + feasibility | **`discovery`** → [how-to](docs/how-to-discovery.md) · [formula deck](docs/visuals/discovery-skill-formula-deck.html) |

Full catalog with example prompts: [Features](#features) below.

## What `setup-bmurrtech-skills` adds to *your* repo

```text
.
├── .gitignore              # patched: ignore local-only paths below
├── .scratch/               # created on disk; gitignored
│   ├── visuals/            # default visual-explainer HTML (+ optional .md)
│   ├── adr-optics/         # create-adr glance HTML + fat JSON (slim catalog: docs/adr/catalog.json)
│   └── ideas/              # idea brain dumps (on demand; promote via roadmap)
├── AGENTS.md               # agent ops manual
├── CLAUDE.md               # body is exactly: AGENTS.md
├── CONTEXT.md              # glossary SoT (OKF root)
├── knowledge/
│   └── index.md            # OKF catalog stub → CONTEXT + concepts
└── docs/
    ├── adr/
    │   └── index.md        # empty ADR catalog (tracked decisions home)
    ├── visuals/            # tracked visual-explainer HTML (team/commit cues)
    └── prd/                # create-prd home; ignore (A default) or track (B)
```

Tree and whys: **[docs/skill-scaffold.md](docs/skill-scaffold.md)** · [knowledge/skill-scaffold.md](knowledge/skill-scaffold.md). Also: [docs/how-to-visual-explainer.md](docs/how-to-visual-explainer.md) · [docs/how-to-adr.md](docs/how-to-adr.md) · [docs/how-to-discovery.md](docs/how-to-discovery.md) · [docs/ROADMAP.md](docs/ROADMAP.md). Setup asks **Commit PRDs?** ([ADR 0013](docs/adr/0013-ADR-prd-tracking-choice.md)) and **Enable discovery?** (default Off) then A/B if enabled.

## Features

### Bootstrap

| Skill | What it does | Example prompt |
|-------|----------------|----------------|
| [`setup-bmurrtech-skills`](skills/setup-bmurrtech-skills/) | Scaffold AGENTS/CONTEXT/`.scratch`/ADR home; **Commit PRDs?** A/B; **Enable discovery?** then A/B | `/setup-bmurrtech-skills on this repo` |
| [`docx`](skills/docx/) | Edit Word `.docx` via pinned docx-cli (operator-installed) | `/docx Fill this contract template` |

### Shape and record

| Skill | What it does | Example prompt |
|-------|----------------|----------------|
| [`grill-me`](skills/grill-me/) | Interviews until the design tree is resolved; then A/B/C (PRD / handoff→implement / Go) | `/grill-me on this auth redesign before we code` |
| [`discovery`](skills/discovery/) | Business analysis: pain points, stakeholder sentiment, and high-impact use cases from messy notes/transcripts; prioritize by business impact + feasibility (P0–P3; prep · capture · brief · rank). [How-to](docs/how-to-discovery.md) · [formula deck](docs/visuals/discovery-skill-formula-deck.html) · team OKF `docs/discovery/<team>/` | `/discovery capture notes at path/to/kickoff.md for Acme` |
| [`summarize-transcript`](skills/summarize-transcript/) | Already-provided transcript → retained-signal Markdown (*core summary*, themes, takeaways, stance in prose; optional decisions / actions). Not transcription; not a discovery brief | `/summarize-transcript this meeting paste` · `/summarize-transcript path/to/notes.txt` |
| [`create-prd`](skills/create-prd/) | Writes a sprint PRD under `docs/prd/` (ignore or track per setup) | `/create-prd Turn that grill into a PRD for the MVP` |
| [`create-adr`](skills/create-adr/) | Records a tracked ADR under `docs/adr/` | `/create-adr for picking Postgres over SQLite` |
| [`ascii`](skills/ascii/) | Draws structure as plain text in the terminal | `/ascii the request path through the API gateway` |
| [`visual-explainer`](skills/visual-explainer/) | HTML visuals → `.scratch/visuals/` or tracked `docs/visuals/` | `/visual-explainer for this architecture diff` · `/visual-explainer Put this diagram in docs for the team` |
| [`writing-for-agents`](skills/writing-for-agents/) | Tightens skills and other agent-facing docs | `/writing-for-agents Rewrite this SKILL.md` |
| [`writing-for-humans`](skills/writing-for-humans/) | Mode-routes aircraft-manual-inspired (ASD-STE100) instructions vs prose ([ASD-STE100](https://www.asd-ste100.org/STE_downloads.html)); tightens step-by-step clarity to cut AI slop when writing instructions | `/writing-for-humans Rewrite this runbook` |

### Ship

| Skill | What it does | Example prompt |
|-------|----------------|----------------|
| [`tdd`](skills/tdd/) | Red-green loops at seams you agree on first (code or Agent Skills: triggering / functional / baseline) | `/tdd the invoice total calculator at this seam` · `/tdd triggering for the discovery skill` |
| [`implement`](skills/implement/) | Spec → TDD → checks → housekeeping; exits via fresh-context review (never owns Git) | `/implement the PRD; prefer /tdd at the seams we listed` |
| [`code-review`](skills/code-review/) | Standards and Spec review with a ship call | `/code-review the diff since main` |

### Git lifecycle

| Skill | What it does | Example prompt |
|-------|----------------|----------------|
| [`commit`](skills/commit/) | Local-first commit + maintenance (`upkeep` / roadmap status); push/PR only on intent | `/commit this` · `/commit and push this` · `/commit Push this directly to main` |
| [`merge`](skills/merge/) | Integrate a chosen PR under GitHub gates; hard-stop if maintenance missing | `/merge PR #42` |
| [`release`](skills/release/) | Version + publication gates; channel-preserving recommend as default; build-before-tag; one `v*` tag | `/release` · `/release 0.2.1-rc1` |

Defaults and overrides: **[how-to](docs/how-to-bmurrtech-skills.md#git-lifecycle)**.

### Session hygiene / ideas

| Skill | What it does | Example prompt |
|-------|----------------|----------------|
| [`handoff`](skills/handoff/) | Hybrid portable brief for a fresh agent ([ADR 0012](docs/adr/0012-ADR-handoff-hybrid-kinds.md)); temp or keep | `/handoff this for /implement; keep under .scratch` |
| [`idea`](skills/idea/) | Parks a brain dump under `.scratch/ideas/` without promoting it | `/idea Capture this; don't work on it now` |
| [`roadmap`](skills/roadmap/) | Moves durable ideas into [docs/ROADMAP.md](docs/ROADMAP.md) | `/roadmap Promote that scratch idea` |
| [`wait-what`](skills/wait-what/) | Re-explains when the last message did not land | `/wait-what; re-pitch that last explanation` |
| [`upkeep`](skills/upkeep/) | AGENTS, CLAUDE pointer, CHANGELOG Unreleased; release-cut promote on intent | `/upkeep after that layout change` |
| [`context`](skills/context/) | Maintains Lean `CONTEXT.md` + `knowledge/` OKF memory | `/context Update CONTEXT for the new billing terms` |

## Want AI to edit your `.docx` files?

### Prerequisites

- **`docx`:** install [docx-cli](https://github.com/kklimuk/docx-cli) yourself at the skill pin (**0.26.0**), plus Word or LibreOffice for render/import. Agents only probe PATH — see **[docs/how-to-docx-cli.md](docs/how-to-docx-cli.md)**.

Optional skill **`docx`**. Install the CLI yourself (pin **0.26.0**), then probe with `ensure_toolchain.py`. Word/LibreOffice stay a manual prerequisite for render/import. How-to: **[docs/how-to-docx-cli.md](docs/how-to-docx-cli.md)**. Residual risk: [docs/accepted-risk.md](docs/accepted-risk.md).

```bash
npx skills@latest add bmurrtech/skills --skill docx
```

## Roadmap

Future exploration lives in **[docs/ROADMAP.md](docs/ROADMAP.md)**: unordered ideas, not a sprint plan or commitment queue.

**Have an idea or improvement?** [Open a GitHub issue](https://github.com/bmurrtech/skills/issues/new). Bugs, feature requests, and skill suggestions welcome.

## Support open source

- ⭐ **Star the repo** ([![Star on GitHub](https://img.shields.io/badge/Star-on_GitHub-blue?logo=github)](https://github.com/bmurrtech/skills))
- ☕ **[Buy Me a Coffee](https://www.buymeacoffee.com/bmurrtech)** or **[Ko-fi](https://ko-fi.com/bmurrtech)**

<p align="center">
  <a href="https://www.buymeacoffee.com/bmurrtech" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20the%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a><!--
  --><a href="https://ko-fi.com/bmurrtech" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
</p>

## Acknowledgements

- [Matt Pocock](https://github.com/mattpocock): grill/TDD/review discipline. This library is first-party and does not depend on those skills.
- [MADR](https://adr.github.io/madr/): interoperable ADR spine; full authoring contract in **`create-adr`** `references/mechanics.md`.
- [Knowledge Catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main): open-source AI-powered data and metadata catalog.
- [visual-explainer](https://github.com/nicobailon/visual-explainer): agent skill that turns complex terminal output into styled HTML pages you actually want to read. (MIT) Ask your agent to explain architecture, review a diff, or compare requirements against a plan. You get self-contained HTML in the browser instead of ASCII art.
- [kklimuk/docx-cli](https://github.com/kklimuk/docx-cli): CLI for AI agents (Claude, Codex) to read, edit, and comment on `.docx` files with full format fidelity. (MIT)
- [kgoedecke/doop](https://github.com/kgoedecke/doop): The open-source alternative to Paper.design. A multiplayer design canvas where humans and AI agents design together, live. MCP built in.

## License

Apache License 2.0. See [`docs/about-license.md`](docs/about-license.md) and [`LICENSE`](LICENSE).
