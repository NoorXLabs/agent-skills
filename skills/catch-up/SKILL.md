---
name: catch-up
description: >-
  Recover the goal of an existing task, check what has changed, and recommend
  the next step. Use when the user asks to "catch me up", "catch up",
  "catch me up and continue", "wrap this up" on an existing task, or "catch
  me up across projects". Skip unrelated uses such as wrapping up a document
  or discussing the skill itself.
---

# Catch up

Assume the user has forgotten the details. Find out whether the goal still
matters and what would move it forward. Use the user's current request to
choose the mode. A bare invocation means **catch me up**.

| Request | What to do |
|---|---|
| `catch me up` | Brief the user on this task. Read only. |
| `catch me up and continue` | Reassess this task, then resume authorized work through verification in the same turn. |
| `wrap this up` | Finish and verify the agreed scope, then clean up task-owned resources within existing permissions. |
| `catch me up across projects` | Prioritize unsettled threads across projects. Read only. |

## Reconstruct the task

- Recover the goal, definition of done, key decisions and last verified
  progress from the conversation or handoff. Respect later corrections.
- Check the evidence that could change the recommendation. For code, inspect
  the correct worktree, uncommitted changes, relevant implementation and
  current base. Check linked issues, PRs, reviews and CI live when available.
  For other work, inspect the latest relevant artifacts.
- Check whether the problem still exists, someone else solved it, or a change
  invalidated the approach. A closed PR alone doesn't establish completion.
  Distinguish verified facts from stale or unavailable evidence.

## Act within the selected mode

For a briefing, stop at the recommendation. Leave files, Git refs, running
work, external services and thread state unchanged.

For **continue** or **wrap up**, preserve unrelated edits and prior decisions.
Adapt routine details, run proportionate checks and report the outcome. If
the goal is already met or obsolete, skip unnecessary implementation. If a
decision changes scope or needs new authority, finish independent work first
and surface the specific choice.

During wrap-up, release only resources this task started and can still
identify, such as a dev server with a recorded handle. Leave shared or
uncertain resources alone. Neither phrase grants new permission to push,
rewrite history, post comments, close PRs or issues, or settle a thread.

## Across projects

In T3 Code, use `t3_thread_list` with `allProjects: true`, `settled: false`
and `includeSubagents: false`. Follow pagination. Exclude the briefing itself.
Resolve project names with `t3_project_list` as needed. Use `t3_thread_read`
for the threads you report and use each returned `link` verbatim. Check the
underlying work where it matters. A completed agent run can still leave an
unfinished task.

Prioritize decisions only the user can make, then blockers and reviews,
then resumable work. Group running or finished items that need no attention.
Give each actionable item a project, thread link, current state and concrete
next step. Direct follow-ups to the relevant thread. Never resume work in
bulk from a briefing.

Without a thread index, use available conversations, handoffs and project
evidence. Say what was covered and flag gaps. If only one task is visible,
brief that task and explain the limit.

## End every response with the options

Keep a single-task briefing scannable in 15 seconds. Lead with the verdict
and why. Give the goal, what changed, what remains and any verification gaps.
For execution modes, report the result and checks. Skip the activity log.

Make **Next steps** the very last section, even when blocked or done. Put
the recommended action first with its exact invocation and a task-specific
outcome. Include the other invocations as short reminders so all four are
always visible. For a cross-project recommendation, say which linked thread
to open first. If a decision is needed, give the suggested reply first.
If waiting or doing nothing is best, say so first and label the commands
optional. Put no sign-off, caveat or other text below the options.

Example ending for unfinished work

**Next steps**

1. **Recommended** — `catch me up and continue` to fix the failing import test and rerun the suite.
2. `wrap this up` to finish, verify and clean up this task.
3. `catch me up across projects` to see what else needs attention.
4. `catch me up` to refresh this briefing without making changes.
