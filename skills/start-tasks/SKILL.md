---
name: start-tasks
description: Use when the user hands over two or more independent pieces of coding work at once and wants them progressed in parallel — a batch of tickets, several bug fixes, or a list of changes to run concurrently in a git repository. For a single task, use start-task instead.
---

# Start Tasks (parallel)

## Overview

Runs several independent tasks through the `start-task` pipeline **concurrently**, one autonomous subagent per task in its own git worktree. The rule that makes this work: **the human-facing gates stay in the main context; only the heads-down execution fans out.**

Plan interactively → fan out execution → review interactively.

**REQUIRED BACKGROUND:** `start-task` (the single-task pipeline this parallelizes) and `superpowers:dispatching-parallel-agents` (how to dispatch and collect). Worktrees come from `superpowers:using-git-worktrees`.

## When to Use

- User provides 2+ independent tasks/tickets to work at the same time.
- The tasks don't depend on each other's changes (independent files/areas). If they're sequential or share state, run them one at a time with `start-task` instead.

**Do NOT use for:** a single task (use `start-task`), or tasks with hard ordering/shared-state dependencies.

## Why the split

Subagents run **headless** — they cannot ask the user anything mid-flight. `start-task`'s interactive gates (ticket choice, planning details, final review) therefore cannot live inside a subagent. So interaction is front-loaded and back-loaded in the main context; subagents only do the autonomous middle.

```
MAIN (interactive):  per task → config · ticket · plan
        ▼  hand each subagent its ticket + plan + base + branch name + worktree path
PARALLEL (headless):  branch · implement · test · lint · verify · commit locally
        ▼  each reports back
MAIN (interactive):  resolve any flags · review each diff · push/PR/amend
```

## Phase A — Plan every task (main context, with the user)

Do this **before dispatching anything**. For each task, run `start-task` steps 1, 2, 4:

1. **Config** — load the repo's `## Workflow` block once (ask + write it back if missing).
2. **Ticket** — resolve or create each task's ticket; capture title, description, acceptance criteria.
3. **Plan** — plan each task with the user (`superpowers:brainstorming` / `writing-plans`), capturing the details a headless agent would otherwise have to ask about.
4. **Assign names up front** — give each task a distinct branch name and worktree path so concurrent worktree creation cannot collide.

Output of Phase A: a self-contained brief per task = {ticket details, agreed plan, base branch, branch name, worktree path, test-command, lint-command}.

## Phase B — Fan out (parallel subagents)

Dispatch one subagent per task **in a single message** (multiple Agent tool calls together) so they run concurrently. Each subagent's brief instructs it to:

1. Create its worktree + branch off the base (`using-git-worktrees`) at the assigned path/name.
2. Implement the agreed plan; prefer test-first (`test-driven-development`).
3. Run `test-command` and `lint-command`.
4. Verify against the ticket (`verification-before-completion`).
5. Commit locally on its branch. **Never push, never open a PR.**
6. Return a structured report: task id, branch, worktree path, what changed, test/lint results, and either `status: done` or `status: needs-decision`.

**Autonomy rule (give this to every subagent verbatim):** If you hit a decision the plan did not cover — an ambiguous requirement or an unexpected design fork — **stop this task and report it** with `status: needs-decision` and the specific question. Do **not** guess on decisions that affect behavior, API, or scope. The other tasks keep running regardless.

## Phase C — Resolve, review, hand back (main context)

1. Collect all reports. Tasks the other subagents don't block on keep flowing.
2. For each `needs-decision`, relay the question to the user, get the answer, then **resume that task** by re-dispatching a subagent with the original brief + the decision (it reattaches to its existing worktree/branch).
3. For each `done` task, present its summary + full `git diff`, one at a time, and **STOP** for the user's push / PR / amend / revise call. Never push without explicit approval.

## Quick Reference

| Phase | Where | Interactive? | Work |
|-------|-------|-------------|------|
| A | Main context | Yes | config · ticket · plan · assign branch/worktree names |
| B | Subagents (parallel) | No | branch · implement · test · lint · verify · commit local |
| C | Main context | Yes | resolve flags · review each diff · push/PR decision |

## Common Mistakes

- **Dispatching before planning.** All ticket/plan interaction happens in Phase A; a subagent with an incomplete brief will stall (it can't ask you).
- **Letting subagents guess on real forks.** The autonomy rule is stop-and-flag for anything affecting behavior/API/scope — not best-effort guessing.
- **Colliding worktrees/branches.** Assign distinct branch names and worktree paths in Phase A; don't let subagents pick names concurrently.
- **Pushing from a subagent.** Subagents commit locally only. Push/PR is a main-context decision after your review.
- **Using this for dependent tasks.** If task B needs task A's changes, they aren't parallel — run them sequentially with `start-task`.
