# kiro-agent

Kiro-style built-in agents for [Claude Code](https://docs.claude.com/en/docs/claude-code/sub-agents), packaged as subagents.

## Agents

| Agent | Purpose |
|---|---|
| `spec` | Structured feature development: requirements → design → tasks → implementation, with an approval gate after each phase. |
| `plan` | Plan-only mode. Explores the codebase and returns an implementation plan without changing any files. |
| `bugfix` | Investigate, reproduce, find the root cause, fix with a regression test, and verify. |
| `quick-spec` | One round of clarification, then generates requirements, design, and tasks in a single pass. |

Specs are written to `.claude/specs/{feature-name}/` (`requirements.md`, `design.md`, `tasks.md`, or `bugfix.md`). Acceptance criteria use EARS syntax.

## Install

Per project:

```sh
cp -r .claude/agents /path/to/your-project/.claude/
```

Globally:

```sh
mkdir -p ~/.claude/agents && cp .claude/agents/*.md ~/.claude/agents/
```

Claude Code reads agent files when a session starts. After you install, add, or edit an agent, start a new session to load the change.

## Managing agents

Claude Code no longer has the interactive `/agents` wizard. (`claude agents` now manages background sessions, not subagents.) To manage subagents, work with the files directly:

- **Create**: add a Markdown file to `.claude/agents/` (project) or `~/.claude/agents/` (global). It needs `name`, `description`, and optionally `tools` and `model` in YAML frontmatter, followed by the system prompt. Use the files in this repo as templates.
- **Edit**: change the file, then start a new session.
- **Remove**: delete the file.
- **Check what's loaded**: ask Claude in a session, e.g. `> Which subagents are available?`
- **Run one as the main agent**: `claude --agent spec`.

## Usage

```
> Use the spec agent to build user authentication
> Use the spec agent: approved
> Use the plan agent to plan migrating to PostgreSQL
> Use the bugfix agent: login fails when the session expires
> Use the quick-spec agent for a CSV export feature
```

Subagents run in an isolated context and can't prompt you mid-run. `spec` does one phase per call and reads the existing spec files to work out where it left off. Reply `approved` or give feedback to move it along.
