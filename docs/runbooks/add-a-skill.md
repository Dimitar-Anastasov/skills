---
type: runbook
title: Add a skill to the library (draft)
updated: 2026-12-25
---

# Add a skill to the library (draft)

Source: `skills/write-a-skill/SKILL.md` and the layout of `skills/`. Review before relying on it.

1. Create `skills/<skill-name>/SKILL.md` with front matter:
   ```
   ---
   name: skill-name
   description: What it does. Use when [specific triggers].
   ---
   ```
   Write the description in third person, at most 1024 characters.
   Only one skill may trigger on the end of a session ("wrap up", "done for today"): `close-session`, in the
   `agent-config` repo. A new skill that has something to do at that point becomes a step in `close-session`.
2. Keep `SKILL.md` short. Move detail into `REFERENCE.md` or `EXAMPLES.md` (about 500 lines is the suggested
   threshold) and link to them from `SKILL.md`.
   Keep test cases, validation results and design notes out of `SKILL.md` too: all of it is loaded every time the
   skill runs. Put them in their own files in the skill folder, such as `tests/`.
3. Put deterministic helpers in `scripts/` inside the skill folder.
4. Add an entry (name, one-line description, install command) under the matching section in `skills/README.md`.
5. Check: the folder has a `SKILL.md`, the front matter parses, and every link in it resolves.
   There is no automated check in this repo.

Rollback: remove the skill folder and its README entry.
