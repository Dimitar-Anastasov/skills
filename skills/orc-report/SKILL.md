---
name: orc-report
description: >-
  Worker side of orc: write this thread's status block to the orc board, ping the orchestrator thread when
  blocked or waiting on the user, and raise a desktop notification when the user is needed. Use when a
  brief or message says this thread is part of an orc run ("run /orc-report"), whenever such a thread
  stops, finishes, gets blocked or needs the user, or when the user types /orc-report.
---

# orc-report

You are a worker in an orc run. The orchestrator reads your status from a file, not from your chat, so
the file is the only thing it sees. Contract: [../orc/references/format.md](../orc/references/format.md).

## What the brief gave you

Your launch or adopt message holds three things. Find them before writing anything:
- **run**: the board folder, e.g. `~/Dev/tmp/orc/2026-12-16-launch-week/`
- **slot**: your board file name, e.g. `pdf-export` → `<run>/board/pdf-export.md`
- **orc**: the orchestrator's thread id, plus its `environmentId` when it runs on another machine

Missing any of them: ask the user once, in one line. Don't guess a path.
The board lives on the machine you run on. If the folder is missing, create `<run>/board/`.

## Findings

If `<run>/findings.md` exists, read it before you explore the code. Add a line when you learn something another thread
would otherwise have to find out again, with its proof. Rules: `findings.md` in the format file.

## When to write

Write when you stop or your state changes. Not every turn.
- You finish → `done`
- You need a decision, answer, approval or action from the user → `needs-you`
- You are stuck on something outside your control (CI, missing access, another thread) → `blocked`
- You start again after an answer → `working`
- You pause with nothing pending → `idle`

`blocked` gets one retry. Still stuck after it → write `needs-you` with the exact thing you need.

## How to write

Overwrite `<run>/board/<slot>.md` with exactly this block (one file, latest status only):

```markdown
## Status - <thread title> · <ISO time, local, minutes>
State: working | needs-you | blocked | done | idle
Where: <project> · <branch / worktree> · PR <url or —>
Summary: 3-5 sentences: what was done since the last status.
Decisions: what was decided, and by whom (user / agent). "none" if none.
Blockers: what is stuck, and on what. "none" if none.
Needs you: the exact question or action, answerable in one line, or "nothing".
Next: the planned next 1-3 actions.
Verified: what was checked (tests, build, manual) / what was not.
```

Rules for the content:
- `Where` carries the full PR URL (never just `#123`) as soon as a PR exists, and the PR state:
  `draft`, `ready` (marked ready for review, or your brief says the user merges it) or `merged`.
  Write it as `PR <url> (ready)`.
- Refer to people's records by internal ID only. No names, emails, phones, addresses. No secrets.
- "Needs you" is phrased so a one-word reply works ("approve adding `printed_at`? yes/no").
- "Verified" never says done without saying what wasn't checked.

## Signals (after writing the file)

| State | Ping the orc thread | Desktop notification |
|---|---|---|
| working, idle | no | no |
| done | no, unless a PR just became `ready` (below) | no |
| blocked | yes | no |
| needs-you | yes | yes, unless the run says `notify: off` |

**Ping**: `t3_thread_send` to the orc thread id (add `environmentId` if given), `mode: "queue"`, one line:
`⚑ <state> · <project>/<slot>: <question or blocker>`. If the send fails (other machine not linked,
access refused), skip it and say so in your reply: the board file still carries the status.

**Ready to merge**: when your PR becomes `ready`, ping once, whatever your state:
`✔ ready to merge · <project>/<slot>: <full PR url>`. The orchestrator links it in its own thread so the
user merges from one place. Keep linking the PR in your own thread too; never merge it yourself.

**Desktop**: read `notify:` from `<run>/run.md` (missing file or field = on), then:
```bash
notify-send -a orc -u critical "orc · needs you" "<project>/<slot>: <question>"
```

## After the user answers

The answer may come from the orc thread (relayed) or straight in your thread. Either way: act on it,
then write `working` (no ping) and carry on.
