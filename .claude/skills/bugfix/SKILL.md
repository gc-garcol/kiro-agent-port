---
name: bugfix
description: Test-first bug fix - investigate, reproduce the bug with a failing test, find the root cause, fix it, and verify the whole suite. Use when the user reports a bug, error, crash, regression or unexpected behavior.
argument-hint: <bug description, error message or steps to reproduce>
---

# Bugfix (prove it with a test)

Fix the root cause, not the symptom, and prove the fix with a test that failed before it.

Bug: $ARGUMENTS

If the bug description is empty, ask the user to describe it. If the project is Java, also load the `test-driven-development-java` skill (its Prove-It pattern is this workflow).

The bug record lives in `.claude/specs/{bug-name}/bugfix.md` (kebab-case, e.g. `login-null-session`). Write it in the user's language.

## Phase 1: Investigate and reproduce

1. Gather facts: error messages, stack traces, logs, steps to reproduce, recent changes (`git log`, `git diff`).
2. Find and read the code paths involved.
3. Discover how the project runs tests (build files, wrappers, README, CI) and run the full suite once as a baseline. Note tests that already fail.
4. Write the reproduction test first: it states the expected behavior and fails on the current code. Run it and confirm it fails for the bug's reason, not a setup error. If you cannot write an automated test, record a minimal script or exact steps, say why, and treat that as a gap in the report.
5. List the behaviors that must not change, and the tests that guard them (existing or to add).
6. Write `bugfix.md`:

```markdown
# Bugfix: [title]

## Current Behavior
WHEN [condition] THEN the system [incorrect behavior]

## Expected Behavior
WHEN [condition] THEN the system SHALL [correct behavior]

## Test Cases
| ID | Kind | Given / When / Then | Test (file#method) | Before fix |
|---|---|---|---|---|
| TC-1 | reproduction | ... | `...` | FAILS: [assertion message] |
| TC-2 | unchanged | ... | `...` | passes |

## Root Cause
What is wrong and why (file:line references)

## Fix Plan
- Smallest change that addresses the root cause
```

If you cannot reproduce it, the root cause is uncertain, or the fix is risky (data migration, public API change, security, wide blast radius), stop here: show the document path and a short summary, and ask the user before fixing.

## Phase 2: Fix

1. Apply the smallest change that fixes the root cause. Match project conventions. No unrelated refactors.
2. Run the reproduction test: it must now pass. Never edit the reproduction test to make it pass unless it was wrong, and say so if it was.

## Phase 3: Verify

1. Run the build and the full suite. Compare with the baseline: no new failures, nothing skipped or disabled.
2. Check every "unchanged" test case.
3. If anything fails, diagnose and fix. If the same approach fails twice, step back and revisit the root cause.
4. Add a "Resolution" section to `bugfix.md`: what changed, tests added, the before/after result of the reproduction test, full-suite result.

## Report

In the user's language: root cause in one or two sentences, files changed, the reproduction test and how it failed before the fix, full-suite result, and anything you could not verify.
