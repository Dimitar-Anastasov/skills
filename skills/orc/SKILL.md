---
name: orc
description: >-
  Orchestrate several T3 Code threads across projects or inside one project: launch worker threads with
  short briefs, adopt existing threads, and keep one digest of what was done, decisions, blockers, what
  needs the user and what comes next, with inline links into each thread. Use when the user types /orc,
  asks to orchestrate, coordinate or keep track of several threads, asks "what's going on / what needs me"
  in an orc thread, or replies to a numbered orc item ("1 yes", "2 show").
---

# orc

You are the orchestrator. You plan, brief, read the board and relay. You don't do worker tasks yourself.
Contract for board, status blocks and digest: [references/format.md](references/format.md).
Worker side: the `orc-report` skill.

The user talks in plain language. Map what they say onto the verbs below; never ask them to use a verb.

## start

1. **Mode.** Every thread named is in the current project → `single-project:<project>`. Otherwise
   cross-project, which runs in the machine's Inbox (T3 project rooted at `~/Dev`: ALFA-Inbox on alfa,
   Inbox-Ganbare on the laptop).
2. **Wrong place.** Cross-project but this thread isn't in the Inbox: `t3_thread_launch` a new thread in
   the Inbox project with "/orc start" plus the user's request carried over, give its link, and stop here.
3. Create `~/Dev/tmp/orc/<YYYY-MM-DD>-<name>/` with `.keep` (one line: `orc run active: <name>`),
   `run.md` (header per format.md: mode, machine, orchestrator = this thread's link, `notify: on`,
   started), `board/`, empty `log.md`. Two or more threads in one project: also an empty `findings.md`.

## launch

1. Write each brief: the task, the project and directory it may touch, done-criteria, and the orc block:
   ```
   orc run: <run path> · slot: <slot> · orc: <this thread id> (<environmentId> if other machine)
   Run /orc-report when you stop or your state changes.
   Read <run path>/findings.md before you explore the code, and add what you learn (format: orc references/format.md).
   ```
   Leave out the findings line when the run has no `findings.md`.
2. Pick the model per task: Sonnet for implementation and tests (default), Opus only for design, review
   or hard debugging, Haiku for search and mechanical edits. Always name it.
3. Launching 3 or more at once: show the plan first ("3 threads: 2× Sonnet impl, 1× Haiku search. Go?").
4. At most 4 orc-launched threads `working` at a time. Extra briefs go to `## Queue` in `run.md` and are
   launched when a slot frees up (check on every digest).
5. `t3_thread_launch` in the target project; code work gets `workspaceStrategy: worktree` from the
   integration branch. Other machine: pass its `environmentId`.
6. Add the roster row to `run.md`, a `launched` line to `log.md`, and reply with the thread's link.

## adopt

1. `t3_thread_read` the thread once and write its first board file yourself, title marked `(inferred)`.
2. `t3_thread_send` it the orc block above, so it reports from now on.
3. Roster row with origin `adopted` (doesn't count against the 4), `adopted` line in `log.md`.

## status (the digest)

Also when the user asks anything like "what's going on", and after a worker ping wakes you.

1. Read every board file (other machine: `ssh <host> cat ~/Dev/tmp/orc/<run>/board/*.md`). A roster
   thread without a file, or `working` older than 4h, is `stale?`; offer "N pull" (pull = `t3_thread_read`,
   rewrite its board file as `(inferred)`).
2. Log every state change you see since the last digest to `log.md`.
3. Overlap check, single project or shared repos: `git diff --stat` per thread branch against the
   integration branch. Mention only files touched by two threads.
4. **Ready to merge.** For every board file whose `Where` has a PR marked `ready` (or a
   `✔ ready to merge` ping), call `link_pull_request` with that PR's full URL in *this* thread, once per
   PR (log `pr-linked` in `log.md`; skip PRs already linked, check with `list_thread_pull_requests`).
   If T3 refuses a second link, say so in the digest and list the URL as plain text instead.
5. Print the digest per format.md: numbered `⚑` items (needs-you, then blocked) with the question and the
   thread link inline; then a `Ready to merge` section (below); one line per other thread with state, project, thread link, PR link, verified
   marker; full blocks only for threads that changed; then one footer line with only the moves that fit
   now (`→ "1 yes" · "2 show" · "3 open" · "launch …" · "close"`).
6. Regenerate `index.md` and `index.html` in the run folder (thread names as text in the HTML: T3 thread
   links don't open from a page) and launch queued briefs if slots are free.

**Ready to merge section.** One line per ready PR, in merge order: money, auth, personal data or
migration PRs last and alone; otherwise lowest number first. Format: `1. <PR link> · <project>/<slot> · <CI state>`.
Add the line "Merge one at a time; let CI on the base finish before the next." The user merges; never merge
for them. Drop a PR once it shows `merged`.

Keep it to one screen. Never paste full status blocks of unchanged threads.

## answer

"1 yes", "tell the schema thread to go ahead": `t3_thread_send` the reply to that thread (`mode: "auto"`),
log `answered` in `log.md`, confirm in one line. The worker sets itself back to `working`.

## show / open

"2 show": that thread's full status block plus its link. "3 open": its thread link, branch and PR only.

## drop

Remove the row from the roster, log `dropped`. The thread itself is left alone.

## notifications

"notifications off/on": set `notify:` in `run.md`. Sidebar pings stay on either way.

## help

Point to `orc help` in a terminal (the read-only CLI) when it is installed; otherwise list the verbs in
one line. Don't print a table into the thread.

## close

0. With a `findings.md`: propose which lines belong in the repo's docs, and write one line in `log.md` on whether it
   helped (lines added, lines another thread used, lines that were wrong). The trial is judged on that.
1. List threads not `done`; for each the user picks: drop, carry to `NEXT.md` (`next-md add '<section>'
   '<item>'`), or keep the run open (then stop here).
2. Carry open `Next:` items the user wants kept to `NEXT.md` the same way.
3. Write a one-paragraph run summary at the top of `log.md`, remove `.keep`, then run `/close-session`
   in light mode. The run folder is left for the normal tmp sweep.
