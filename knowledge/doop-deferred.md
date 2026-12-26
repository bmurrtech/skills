---
title: Doop deferred (re-add checklist)
description: >
  Experimental doop was deferred from the 0.3.0 published catalog; re-add
  setup + scratch + glossary surfaces when doop is stable and tracked again.
type: concept
tags: [doop, setup, release, deferred]
---

# Doop deferred (re-add checklist)

**Status (0.3.0+):** experimental **`doop`** stays **local-only** — gitignored
under `/skills/doop/` for library dogfood, excluded from
`scripts/package_skills.py`, **not** provisioned by
**`setup-bmurrtech-skills`**.

Consumers must not get `.scratch/doop/` or setup-owned doop glossary noise
until doop is catalog-stable.

## Why deferred

Stable cut shipped without publishing doop. Keeping setup create
`.scratch/doop/` and advertising it in consumer CONTEXT contradicted the
release note that doop was deferred.

## Re-add when doop is stable (future release)

When `skills/doop/` is re-tracked and included in the skills release artifact:

1. **`setup-bmurrtech-skills`**
   - Explore: detect `.scratch/doop/`
   - Present/write: create `.scratch/doop/` (session sidecars: canvas URL/id +
     meeting notes)
   - Restore operator note if still accurate (`DOOP_HOME`, bun ports)
   - Description / Done when: include doop scratch again
2. **`docs/skill-scaffold.md`** + **`knowledge/skill-scaffold.md`**
   - Tree + why table: restore `.scratch/doop/` row
3. **`CONTEXT.md` `.scratch/`** enumeration
   - Restore `.scratch/doop/` in the always-on scratch list (sidecars only;
     Doop DB stays in the Doop install)
4. **`AGENTS.md`**
   - Structure bullet may cite doop sidecars again if setup provisions them
5. **Glossary**
   - Promote **doop** from “deferred / not shipped” to published-skill wording
6. **This page**
   - Mark superseded or delete after the re-add ships; keep a short changelog
     bullet

Until then: library may keep a short local-only **doop** glossary term and
[ensure-doop](ensure-doop.md) test-map for dogfood; setup remains strip.

## Related

- [Ensure doop](ensure-doop.md) — local test map (skips when skill absent)
- Skill (when present on disk): `skills/doop/`
- Setup: [`setup-bmurrtech-skills`](../skills/setup-bmurrtech-skills/SKILL.md)
