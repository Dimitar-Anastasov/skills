---
type: work
title: orc, a T3-native orchestrator for multi-thread work (design)
updated: 2026-12-16
expires: 2027-01-15
---

# orc design

Settled in a /grill-me session on alfa, 2026-12-16. Build is the next step (see Build order).
Format contract: [skills/orc/references/format.md](../../skills/orc/references/format.md).

## Why

Orchestrating 2-3 projects or several threads in one project means losing time re-orienting in the T3 UI.
Forge's Planner (`forge-plan`) dispatches inside one Forge pipeline; orc sits above projects and threads,
is not tied to Forge state, and is built for T3 Code rather than a TUI.

## Pieces

| Piece | What | Where |
|---|---|---|
| `/orc` | orchestrator skill: launch, adopt, digest, answer, close | `skills/orc/` (this repo) |
| `/orc-report` | worker skill: writes status, pings, notifies | `skills/orc-report/` (this repo) |
| `orc` CLI | read-only digest over the board, zero tokens | dojo learning project, built against the format spec |
| format spec | the shared contract | `skills/orc/references/format.md` |

agent-config installs both skills from this repo (a proposal to the user, last step).

## Decisions

1. **Launch and collect.** orc starts threads (`t3_thread_launch`, worktree for code) and adopts existing ones.
2. **Where it runs.** Cross-project: the machine's Inbox (ALFA-Inbox / Inbox-Ganbare, `~/Dev`). Single project:
   inside that project. Started elsewhere for cross-project work: orc launches a new orc thread in the Inbox
   with the request carried over, links it, and stops. If every thread named is in the current project, it's
   single-project mode and nothing moves.
3. **Hybrid reporting, push by default.** Workers write a status block; orc pulls (`t3_thread_read`) only for
   threads without a fresh one, marking the result `(inferred)`.
4. **Status block:** state, where, summary (3-5 sentences), decisions, blockers, needs you, next, verified.
   No `Touches` line; orc checks overlap from git behind the scenes.
5. **File board, deltas only.** One overwritten file per thread in `~/Dev/tmp/orc/<run>/board/`, `.keep` while
   active, normal sweep afterwards. Workers write on stop or state change, not every turn. The digest shows
   needs-you first, one line per thread, full blocks only for changes.
6. **Cross-machine:** read the other machine's board over ssh on demand. No sync.
7. **Signals:** needs-you = sidebar ping + desktop `notify-send`; blocked = sidebar ping only; blocked past one
   retry becomes needs-you. Desktop notifications switchable per run (`notify:` in `run.md`) with a machine default.
8. **Navigation is inline links in the orc thread.** T3 renders thread links (`t3-thread://…`) as clickable
   chips in chat, so every digest line carries its thread link (plus PR link). That is the primary way into
   a thread that can't be settled from the orc thread. Backup: `index.md` (regenerated) and `index.html`
   (local page), and `log.md` (append-only events, written by orc). Durable output on close goes to `NEXT.md` and each
   worker's own `/close-session` handoff.
9. **Hosted pages later.** v1 writes local HTML only. A private report hub is designed in its own thread
   ("Private HTML report hub", ALFA-Inbox); orc gets one `publish_to:` config line once it exists.
10. **Interface is plain language.** Internal verbs: start, launch, adopt, status, answer, drop, close, help.
    Digest items are numbered and end with a footer of only the moves that fit (`1 yes`, `2 show`, `3 open`).
    Help lives in the terminal (`orc help`) so it never fills the thread.
11. **Contract lives in `/orc-report`**, not pasted into briefs. A brief says: run path, orchestrator link,
    "run /orc-report when you stop or change state".
12. **Name:** orc everywhere (`/orc`, `/orc-report`, `orc`). `orca` collides with Arch's screen reader;
    the installed Arch `orc` package ships no `orc` binary.
13. **Models and budget:** orc thread on whatever it was started with (normally Opus). Each launch names its
    model by task type (Sonnet default; Opus only for design, review, hard debugging; Haiku for search and
    mechanical work). 3+ launches at once: show the plan first. At most 4 orc-launched threads `working`;
    the rest queue in `run.md`. Adopted threads don't count.
14. **Defaults:** `stale?` after 4h `working` without a status; `close` lists unfinished threads with drop /
    carry to `NEXT.md` / keep run open; `close` ends with `/close-session` light.

## Out of scope for v1

Auto-polling or timers; orc doing worker tasks itself; cost tracking (llm-ledger has it); hosted pages.

## Build order

1. Format spec (done with this doc).
2. dojo handoff for the `orc` CLI (dojo `docs/work/2026-12-16-orc-cli-handoff.md`).
3. `/orc-report` and `/orc` skills (in this PR); the user merges.
4. Proposal to agent-config: install `orc` and `orc-report` from this repo on both machines.

## Checks (2026-12-16)

- T3 thread links do **not** open from a local `index.html`; a local file linked in the thread does open.
  So `index.html` shows thread names as text, and the orc thread's inline links are the way into threads.
- alfa is linked to ganbare (`t3_environment_links`: reachable, approval-required), so an orc on alfa can
  launch and message threads on ganbare. The reverse link (ganbare → alfa) is not verified: a worker whose
  ping fails falls back to the board file and says so.
