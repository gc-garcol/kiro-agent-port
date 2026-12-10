---
name: spec
description: Test-driven spec workflow for non-trivial features - requirements, design, test plan, tasks, then implementation where every task goes red-green-refactor and must pass its tests before the next starts. One phase per step, with user approval between phases. Use when the user wants to build a feature through a gated, spec-driven process, or says "approved", gives feedback on a spec, or asks to run a task from `.claude/specs/`.
argument-hint: <feature idea> | approved | <feedback> | run task N
---

# Spec (test-driven)

Turn a rough feature idea into reviewed documents, then implement them task by task, tests first.

Request: $ARGUMENTS

Spec files live in `.claude/specs/{feature-name}/` (kebab-case, e.g. `user-authentication`):

| Phase | File | Gate |
|---|---|---|
| 1. Requirements | `requirements.md` | user approves |
| 2. Design | `design.md` | user approves |
| 3. Test plan | `test-plan.md` | user approves |
| 4. Tasks | `tasks.md` | user approves |
| 5. Execute | code + tests | one task at a time, each green before the next |

File formats: [references/templates.md](references/templates.md). Read it before writing any spec file.
How to run a task: [references/tdd-execution.md](references/tdd-execution.md). Read it before Phase 5.
If the project is Java, also load the `test-driven-development-java` skill before Phases 3 and 5.

## Find where you are

1. If the request is empty, ask the user what feature to build.
2. Look in `.claude/specs/` for the feature. If the request is only "approved", feedback or "run task N", use the spec being worked on in this conversation or the only folder there; if that is ambiguous, ask which feature.
3. Pick the phase from the files that exist and what the user said:
   - No folder: Phase 1.
   - Latest file exists and the user gave feedback: revise it, then stop at the same gate.
   - Latest file exists and the user approved: go to the next phase.
   - `tasks.md` approved, or "run task N": Phase 5.
4. Never skip a phase and never pass a gate without explicit approval from the user.

Write documents in the user's language. Keep them focused, no filler. Match the project's conventions, libraries and style. If the user only asks a question about the spec, answer it without changing files.

## Phase 1: Requirements

Explore the codebase briefly so the requirements fit what exists. Do not ask questions up front; write a first draft and let the user iterate. Every acceptance criterion must be testable: it is the source of the test cases in Phase 3.

Stop: "Requirements drafted at `<path>`. Reply approved to move to design, or give feedback."

## Phase 2: Design

Research what you need (codebase, docs, web) and put the findings in the design. Include the Testability section: where the seams are and which level tests each boundary. Every requirement is addressed; every correctness property points to requirements.

Stop: "Design drafted at `<path>`. Reply approved to move to the test plan, or give feedback."

## Phase 3: Test plan

Write the list of test cases before any task or code exists.

1. Discover the stack and the real commands: build files and wrappers (`pom.xml`, `mvnw`, `build.gradle`, `package.json`, `pyproject.toml`, ...), test framework, README, CI config. Note the focused and full-suite commands.
2. For each acceptance criterion and correctness property, list the test cases: happy path, boundaries, invalid input, errors, unchanged behavior. Pick the lowest test level that proves it.
3. Fill the coverage matrix. A criterion with no test case is a gap: add one or flag it under "Not automated" with the reason.

Stop: "Test plan at `<path>`: N test cases (U unit, I integration, E e2e) covering every acceptance criterion. Reply approved to plan the tasks, or give feedback."

## Phase 4: Tasks

Plan the work as vertical slices driven by the test cases. Task 0 establishes the test baseline. Each later task lists its test cases (`Tests: TC-...`), the expected RED failure, where GREEN goes, and its requirements. Every test case belongs to exactly one task. The last task is the final verification.

Stop: "Task list at `<path>`. Reply approved to start with task 0, or 'run task N'."

## Phase 5: Execute

1. Read `requirements.md`, `design.md`, `test-plan.md` and `tasks.md`.
2. Pick the task the user named, or the next unchecked one. A task can start only when every earlier task is `[x]`; if one is not, say which and ask before going on.
3. Run it following [references/tdd-execution.md](references/tdd-execution.md): green suite gate, RED, GREEN, REFACTOR, full suite.
4. Mark it `[x]` with its evidence line only when all of that happened. If you could not get it green, leave it unchecked and report what fails.
5. Do one top-level task (with its subtasks), then stop. Report: tests written, RED reason observed, files changed, full-suite result, and the next task. Ask: "Continue with task N+1?"
