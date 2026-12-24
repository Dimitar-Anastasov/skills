---
type: reference
title: Architecture (draft)
updated: 2026-12-25
---

# Architecture (draft)

This repo is a library of agent skills. The skills are Markdown, so the product is the content itself. There is no
build step and no application code. Review this draft against the repo before relying on it.

## Layout

| Path | What it holds |
|---|---|
| `skills/` | The main skill set. One folder per skill, each with a `SKILL.md`. Has its own `README.md` listing the skills with install commands, and a `LICENSE`. |
| `CLAUDE-SKILLS1/` | A separate collection of skills: an N8N agent-team skill, a learn-anything skill, and a larger "Skills Collection" with topic folders. |
| `docs/` | This repo's own docs (see [docs/README.md](../README.md)). |

`skills/` and `CLAUDE-SKILLS1/` are exempt from the docs check: their Markdown is the product.
`skills/README.md` lists the main set; [claude-skills1-index.md](claude-skills1-index.md) is the file tree of the other.
[dark-factory-agent-patterns.md](dark-factory-agent-patterns.md) is a research note on agent prompt patterns that
draws on skills from this library.

## Anatomy of a skill

Per `skills/write-a-skill/SKILL.md`:

- A folder `skill-name/` with a required `SKILL.md`.
- `SKILL.md` starts with front matter holding `name` and `description`. The description is what an agent sees when
  it decides whether to load the skill, so it says what the skill does and "Use when ..." triggers (max 1024 chars).
- Optional: `REFERENCE.md`, `EXAMPLES.md`, extra topic files, and `scripts/` for deterministic helpers.
- Some folders under `skills/` contain only `metadata.json` (`managed_context`, `test_suite_analysis`) and no `SKILL.md`.

## How skills are consumed

The user's machines get their skills from this repo through `agent-config`, which copies the ones it lists. Skills by
other authors can be tried with `npx skills@latest add <source>/<skill-name>`; see [../runbooks/install-a-skill.md](../runbooks/install-a-skill.md).
