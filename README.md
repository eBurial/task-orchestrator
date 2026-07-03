# task-orchestrator

A Claude Code plugin with two skills that conduct coding work through a
consistent pipeline: **ticket → branch → plan → test → verify → review** — one
task at a time, or several in parallel.

It doesn't reinvent anything. It's a thin *conductor* over skills you already
get from the [superpowers](https://github.com/obra/superpowers) plugin
(`brainstorming`, `writing-plans`, `using-git-worktrees`,
`test-driven-development`, `verification-before-completion`) plus your connected
**Jira** or **Asana** MCP server.

## Skills

| Skill | Use when | What it does |
|-------|----------|--------------|
| **`start-task`** | You start one substantive change without naming a ticket + branch | Runs the full pipeline interactively in one context, stopping at each gate |
| **`start-tasks`** | You hand over 2+ independent tasks to run at once | Plans each with you, then fans execution out to one parallel subagent per task, each in its own git worktree |

### The pipeline (`start-task`)

1. **Config** — read the repo's `## Workflow` block; if missing, ask once and write it back.
2. **Ticket** — fetch details from Jira/Asana for a given ID, or offer to create one.
3. **Branch** — branch off the configured base (worktree if parallel).
4. **Plan** — plan with you, asking for details.
5. **Implement + test** — build it (test-first where it fits), run the project's test + lint commands.
6. **Verify** — check the work against the ticket.
7. **Hand back** — commit locally on the branch, show the diff, **stop for your review**. Nothing is pushed without your OK.

### Parallel execution (`start-tasks`)

Subagents run headless, so they can't ask you questions mid-flight. The pipeline
is split so interaction stays with you:

```
MAIN (interactive):  per task → config · ticket · plan
        ▼
PARALLEL (headless):  branch · implement · test · lint · verify · commit locally
        ▼
MAIN (interactive):  resolve any flagged decisions · review each diff · push/PR
```

If a subagent hits a decision the plan didn't cover, it **stops that task and
flags it** (the others keep running); you resolve it and that task resumes.

## Per-project configuration

Each repo declares its own workflow in its `CLAUDE.md`. The skills read this and
only ask when it's missing — then write it back so they never ask again:

```markdown
## Workflow
- tracker: jira          # jira | asana
- project-key: WEB        # Jira project key or Asana project name
- base-branch: develop    # default branch to branch off
- test-command: npm test
- lint-command: npm run lint
```

## Install

On any machine with Claude Code:

```
/plugin marketplace add SamuelPrimus/task-orchestrator
/plugin install task-orchestrator
```

The two skills become available immediately; their descriptions let Claude
auto-invoke them.

### Optional: stronger auto-triggering

For Claude to *proactively* run the skills when you describe work (not just when
it recognizes the skill applies), add this to your global `~/.claude/CLAUDE.md`:

```markdown
## Starting work
When I describe substantive coding work in a git repo (a feature, bug fix, or
change worth tracking) without already naming both a ticket and a branch, run
the `start-task` skill before starting. If I hand over two or more independent
tasks to run at once, use `start-tasks` (plural) instead. Skip both for trivial
one-line edits, pure questions, non-repo directories, or when I say to just do it.
```

## Requirements

- Claude Code with the **superpowers** plugin installed (provides the sub-skills).
- A connected **Jira** (Atlassian/Rovo) or **Asana** MCP server for the ticket step (optional — you can proceed from a typed task description).

## License

MIT
