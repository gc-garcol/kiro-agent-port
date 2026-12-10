# kiro-agent

Kiro-style workflows for [Claude Code](https://docs.claude.com/en/docs/claude-code/skills), packaged as skills, with test-driven development built in: test cases are written before tasks are planned, and every task must go red → green and leave the full suite passing before the next one starts.

## Skills

| Skill | Slash command | Purpose |
|---|---|---|
| `spec` | `/spec` | Gated workflow: requirements → design → **test plan** → tasks → implementation, with user approval after each phase. Each task runs red-green-refactor. |
| `quick-spec` | `/quick-spec` | One round of clarification, then requirements, design, test plan and tasks in one pass. |
| `bugfix` | `/bugfix` | Reproduce the bug with a failing test, find the root cause, fix, verify the full suite. |
| `planner` | `/planner` | Read-only plan: test cases first, then ordered steps that make them pass. No file changes. |
| `test-driven-development-java` | `/test-driven-development-java` | Java TDD reference (JUnit 5, Mockito, AssertJ, Maven/Gradle). The other skills load it when the project is Java. |

The plan skill is called `planner` because Claude Code already has a built-in `/plan` command.

Skills run in the main conversation, so they can ask you questions and wait for your approval directly. Claude can also pick one on its own when your request matches its description.

## How TDD fits in

Specs are written to `.claude/specs/{feature-name}/`:

| File | Content |
|---|---|
| `requirements.md` | User stories, EARS acceptance criteria, each one testable |
| `design.md` | Architecture, interfaces, testability seams, correctness properties |
| `test-plan.md` | Test commands, test cases (`TC-x.y`) per criterion with level and Given/When/Then, coverage matrix |
| `tasks.md` | Task 0 = test baseline; each task is a behavior slice listing its test cases, expected RED failure and where GREEN goes |
| `bugfix.md` | (bugfix) current/expected behavior, reproduction test, root cause, resolution |

Rules each task follows (`.claude/skills/spec/references/tdd-execution.md`):

1. The full suite is green before the task starts.
2. **RED**: write only the task's tests; they must fail for the expected reason.
3. **GREEN**: minimal code until they pass.
4. **REFACTOR**: clean up; the full suite passes, nothing skipped or disabled.
5. The task is marked `[x]` with an evidence line only then. The next task cannot start while an earlier one is unchecked.

## Install

Per project:

```sh
mkdir -p /path/to/your-project/.claude/skills
cp -r .claude/skills/* /path/to/your-project/.claude/skills/
```

Globally:

```sh
mkdir -p ~/.claude/skills
cp -r .claude/skills/* ~/.claude/skills/
```

Install `spec` and `quick-spec` together: `quick-spec` uses the templates in `spec/references/`.

Claude Code reads skills when a session starts. After you install, add, or edit one, start a new session to load the change.

Upgrading from the subagent version: delete the old `agents/{spec,plan,bugfix,quick-spec}.md` and `commands/{spec,planner,bugfix,quick-spec}.md`, since a command with the same name as a skill conflicts with it.

## Usage

```
/spec build user authentication
/spec approved              # requirements → design → test plan → tasks → task 0
/spec <feedback>            # revise the current phase
/spec run task 3
/quick-spec CSV export feature
/bugfix login fails when the session expires
/planner migrate to PostgreSQL
```

Or in plain words: `> Use the spec skill to build user authentication`.

`spec` does one phase, or one task, per step and stops for you. It reads the existing spec files to work out where it left off, so you can continue in a new session.

## Managing skills

- **Create**: add a folder with a `SKILL.md` to `.claude/skills/` (project) or `~/.claude/skills/` (global). Frontmatter needs `name` and `description`; `argument-hint` is optional. Use the files here as templates.
- **Edit**: change the file, then start a new session.
- **Remove**: delete the folder.
