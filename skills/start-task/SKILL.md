---
name: start-task
description: Use when the user begins substantive coding work in a git repository without already naming both a ticket and a branch — feature requests, bug fixes, refactors, or any change worth tracking, planning, testing, and reviewing. Skip for trivial one-line edits, pure questions, non-repo directories, or when the user says to just do it.
---

# Start Task

## Overview

A conductor for starting a piece of work correctly: confirm the project's workflow, tie the work to a ticket, branch off the right base (isolating parallel work in worktrees), plan with the user, implement with tests, verify, then **commit locally and stop for review**. It orchestrates existing skills — it does not reimplement them.

Nothing is pushed and no PR is opened without the user's explicit go-ahead.

## When to Use

- User describes a feature, bug fix, or change in a git repo without specifying both a ticket and a branch.
- User invokes `/start-task` explicitly (optionally with the task description).

**Do NOT use for:** trivial one-line edits, answering questions, directories that are not git repos, or when the user explicitly says "just do it" / "skip the process."

**Multiple independent tasks at once?** Use `start-tasks` (plural) instead — it plans each task interactively, then runs them in parallel subagents.

## The Pipeline

Run these steps in order. Confirm at each gate; do not silently skip.

### 1. Load project workflow

Read the current repo's `CLAUDE.md` for a `## Workflow` block:

```markdown
## Workflow
- tracker: jira          # jira | asana
- project-key: WEB        # Jira project key or Asana project name
- base-branch: develop    # default branch to branch off
- test-command: npm test
- lint-command: npm run lint
```

- **Block present** → use its values; skip the questions it answers.
- **Block missing** → ask the user for tracker, project-key, base-branch, test-command, and lint-command (one prompt is fine). Then **write the block into that repo's `CLAUDE.md`** so it is never asked again. Confirm the write with the user.

### 2. Ticket

Ask which ticket this work belongs to.

- **User gives an ID/URL** → fetch its title, description, and acceptance criteria (Jira via the Atlassian/Rovo MCP tools; Asana via the Asana MCP tools) and use them to shape the plan.
- **No ticket yet** → offer to create one in the configured tracker/project-key from the task description. Only create it on the user's yes.
- **User declines a ticket** → proceed from the typed task description.

### 3. Branch

Branch off the configured `base-branch` (confirm the base; the user may override per task).

- **Single task in flight** → create the task branch in the current checkout.
- **Two or more concurrent tasks** (or user asks for isolation) → create an isolated worktree per task so they run in parallel without colliding. **REQUIRED SUB-SKILL:** use `superpowers:using-git-worktrees`.

### 4. Plan

Plan the work with the user, asking for the details that aren't obvious from the ticket. **REQUIRED SUB-SKILL:** use `superpowers:brainstorming`; for multi-step work follow with `superpowers:writing-plans`.

### 5. Implement + test

Do the work. Prefer test-first where it fits — **REQUIRED SUB-SKILL:** `superpowers:test-driven-development`. Run the project's `test-command`; run `lint-command` before handing back.

### 6. Verify

Confirm the work actually does what the ticket asked before claiming completion. **REQUIRED SUB-SKILL:** use `superpowers:verification-before-completion`.

### 7. Commit locally + hand back for review

Once tests and lint pass:

1. Commit to the task branch **locally** — never push, never open a PR at this step.
2. Show the user: a summary of what changed and why, the commit(s), and the full `git diff`.
3. **STOP.** Wait for the user to review and choose: push / open a PR / amend / revise.

## Quick Reference

| Step | Action | Skill used |
|------|--------|-----------|
| 1 | Load/ask/save `## Workflow` block | — |
| 2 | Reference or create ticket | Jira/Asana MCP |
| 3 | Branch off base; worktree if parallel | using-git-worktrees |
| 4 | Plan, asking details | brainstorming, writing-plans |
| 5 | Implement + run tests/lint | test-driven-development |
| 6 | Verify against ticket | verification-before-completion |
| 7 | Commit locally, show diff, STOP | — |

## Common Mistakes

- **Pushing or opening a PR at step 7.** The pipeline stops at a local commit + review. Pushing needs explicit user approval.
- **Skipping the `## Workflow` write-back.** When the block is missing, you MUST save the answers into the repo's `CLAUDE.md`, not just use them for this run.
- **Working on the base branch.** Always branch off first; if the repo is on the base branch, create the task branch before committing.
- **Spawning a worktree for a single task.** Worktrees are for parallel/concurrent tasks or on request — not the default for one-off work.
- **Inventing tickets.** Only create a ticket when the user says yes.
