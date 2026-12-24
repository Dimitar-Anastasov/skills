---
type: runbook
title: Install a skill
updated: 2026-12-25
---

# Install a skill

## From this repo, on the user's machines
The `agent-config` repo decides which skills are installed and copies them to `~/.claude/skills/`.

1. The skill is merged to `main` here and its folder `skills/<name>/` has a `SKILL.md`.
2. In `agent-config`, add `<name>` to `install` in `claude/external-skills.toml`, under the source `skills/skills`.
   Open a PR; the user merges it.
3. The user runs `agents-conf-apply` on each machine (`agents-conf-apply --preview` shows the changes first).
   Agents can't run it. It updates the `skills` checkout only when that is on `main` with no local changes.
4. Check: `~/.claude/skills/<name>/SKILL.md` exists, and a new session lists the skill.

Changing an installed skill: merge the change here, then repeat steps 3 and 4.

Rollback: remove the name from `external-skills.toml`, then delete `~/.claude/skills/<name>/` by hand. Applying doesn't
delete the installed copy.

## Optional: try another author's skill
`npx skills@latest add <source>/<skill-name>`

The commands in `skills/README.md` use `mattpocock/skills`, the original author's version, which can differ from the
copy in this repo. Read the skill's `SKILL.md` and scripts before using it. Rollback: delete the installed folder.

## claude.ai
Upload a ZIP with the skill folder at its root. It stays in claude.ai: `agent-config` turns off syncing to Claude Code.
