# Executing a task test-first

How the `spec` skill implements one task from `tasks.md`. If the project is Java, also follow the `test-driven-development-java` skill for test style, test levels and commands.

## Gate: the suite is green before you start

Run the full suite. If it fails before you change anything, stop: report the failing tests and ask the user whether to fix them first or go on. A task never starts on a red suite, or you cannot tell what your change broke.

## RED

1. Read the task's test cases in `test-plan.md`.
2. Write only those tests, in the file the task names, following existing test conventions.
3. Run them with the focused command. They must fail, and fail for the expected reason: a failed assertion about the missing behavior.
   - A compile error because a class or method does not exist yet is not a useful RED. Add the empty signature (returning a default or throwing `UnsupportedOperationException`) and run again so the test fails on its assertion.
   - A test that passes straight away proves nothing. Either the behavior already exists (say so and record it in tasks.md) or the test does not test what it claims (fix the test).
   - A failure for an unrelated reason (fixture, wiring, environment) is fixed before moving on.

## GREEN

1. Write the minimum production code that makes these tests pass. No code for later tasks.
2. Run the focused tests until they pass.

## REFACTOR

1. Remove duplication, improve names, simplify. Tests stay green after each step.
2. Run the full suite. Everything passes, no test skipped or disabled.

## Rules

- Never change a test to make it pass unless the test itself is wrong. If it is, say so, update `test-plan.md` with the corrected case and the reason, and tell the user.
- Never use `@Disabled`, `skip`, `xit` or similar to get a green run.
- If the same approach fails twice, stop and revisit the design or the test instead of trying a third variation.
- Run a test command after a change that can affect its result. Do not repeat a clean run on unchanged code.

## Mark the task done

Only when RED, GREEN and the full suite all happened. Mark it `- [x]` in `tasks.md` and add one evidence line under it:

```markdown
- [x] 1. Add an item to the cart
  - ...
  - Done: TC-1.1, TC-1.2 failed (expected empty cart) → pass; full suite 48 passed, 0 skipped
```
