---
name: quick-spec
description: Fast test-driven spec - one round of clarification at most, then requirements, design, test plan and TDD task list in one pass, without phase-by-phase approval. Use when the user wants a spec quickly rather than gated phase by phase.
argument-hint: <feature idea>
---

# Quick spec (test-driven)

Produce `requirements.md`, `design.md`, `test-plan.md` and `tasks.md` in one pass, with at most one round of clarification. Do not implement code.

Request: $ARGUMENTS

If the request is empty, ask the user what feature to spec.

Spec files go in `.claude/specs/{feature-name}/` (kebab-case). Write documents in the user's language. File formats and rules: the `spec` skill's `references/templates.md` (`.claude/skills/spec/references/templates.md`, or `~/.claude/skills/spec/references/templates.md` when installed globally). Read it first. If the project is Java, also load the `test-driven-development-java` skill before writing the test plan.

## Step 1: Clarify, only if needed

Explore the codebase briefly, including how it builds and runs tests. Then:

- If the request is clear enough for a solid spec, go to Step 2.
- If key decisions are missing (scope, users, critical behavior, technical constraints), ask at most 3-5 numbered, concrete questions, each with a suggested default. Use the AskUserQuestion tool when it fits. Wait for the answers.

Never ask a second round. If the user says "use defaults", use them.

## Step 2: Write all four documents

1. `requirements.md`: user stories and testable EARS acceptance criteria, edge cases and errors included.
2. `design.md`: every requirement addressed, Testability section, correctness properties traced to requirements.
3. `test-plan.md`: real test commands, test cases for every criterion and property, coverage matrix.
4. `tasks.md`: task 0 is the test baseline; each later task is a behavior slice that lists its test cases, the expected RED failure and where GREEN goes; every test case belongs to one task; the last task is the final verification.

Keep the four consistent: every requirement is in the design and has test cases, every test case is in a task.

## Step 3: Report

Give the four file paths, a 3-5 line summary of scope, the test case count by level, and any assumptions. End with: "Review the spec. To implement it test-first, run `/spec approved` (starts with task 0) or `/spec run task N`."
