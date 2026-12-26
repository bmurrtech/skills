---
title: context
description: Skill and practice for maintaining CONTEXT.md and the knowledge OKF memory bundle.
type: concept
tags: [glossary, okf, context, memory]
---

# context

**context** (the skill) maintains domain language and the OKF **memory**
bundle under `knowledge/` — progressive disclosure for agents, not a Hermes-
style always-on `MEMORY.md`.

## Owns

- [`CONTEXT.md`](../CONTEXT.md) — Lean L1 glossary (short lines + pointers)
- [`knowledge/`](index.md) — concept files and index (L2); linked ADRs/how-tos/scripts are L3

## Does not own

- [`AGENTS.md`](../AGENTS.md) — that belongs to **upkeep**

## Discipline

- When a term resolves, update the glossary immediately.
- Prefer precise canonical terms; list aliases under `_Avoid_`.
- No implementation detail in the glossary — link to concepts, ADRs, or skills.
- Search `knowledge/index.md` before minting a new concept; update in place when possible.
- Keep OKF concepts linked from `knowledge/index.md` with short descriptions.
- After substantial work, run a memory review: persist only durable project knowledge.

## When

Run after [`implement`](../skills/implement/SKILL.md) and [`code-review`](../skills/code-review/SKILL.md), and whenever domain terms change.

## Related

- Skill: [`skills/context`](../skills/context/SKILL.md)
