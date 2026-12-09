# Home

The home repo: shared rules, shared skills (`.agents/skills/`), and a map of
every other repo. Start here, then go to the repo the task is about. Once
inside a repo, its own `AGENTS.md` wins over this file.

## Rules

- Write every commit as a conventional commit.
- Create every worktree at `<root>/worktrees/<project>/<feature-title>`:
  `<root>` is `~/work` or `~/personal`, `<project>` is the repo directory name,
  and `<feature-title>` is two to four kebab-case words, ticket id first when
  there is one.
- Before starting work in a repo, pull its default branch.

## Skills and MCP servers

Every skill lives in `.agents/skills/`. Its links decide where it loads:

- Shared: linked from `~/.claude/skills/`, loaded in every session.
- Work only: linked from `plugins/work/skills/`.
- Personal only: linked from `plugins/personal/skills/`.

A plugin's `.mcp.json` holds the MCP servers for that side. The `claude`
shell function loads `plugins/work` under `~/work` and `plugins/personal`
under `~/personal`; `cw` and `cpe` pick one by hand.

## Other repos

Read the matching steering file before touching a repo:

- Work: `~/home/work.md`
- Personal: `~/home/personal.md`
