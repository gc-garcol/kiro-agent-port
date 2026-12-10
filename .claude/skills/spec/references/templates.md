# Spec templates

Formats for the files in `.claude/specs/{feature-name}/`. Used by the `spec` and `quick-spec` skills. Write the content in the user's language; keep the IDs (`1.2`, `TC-1.2`, `P-1`) as they are, they are how the files point at each other.

## requirements.md

```markdown
# Requirements Document

## Introduction
[Short summary of the feature and its purpose]

## Glossary
- **Term**: definition (only if useful)

## Requirements

### Requirement 1
**User Story:** As a [role], I want [feature], so that [benefit]

#### Acceptance Criteria
1. WHEN [event] THEN THE [system] SHALL [response]
2. IF [precondition] THEN THE [system] SHALL [response]
3. WHILE [state] THE [system] SHALL [response]
```

- EARS syntax for every criterion. Cover edge cases, errors, UX and technical constraints.
- Every criterion must be testable: it names an observable input and an observable result. If you cannot imagine the assertion, rewrite the criterion.

## design.md

Sections:

- Overview
- Architecture (Mermaid diagram when it helps)
- Components and Interfaces
- Data Models
- Error Handling
- Testability: seams that make the behavior testable without mocking everything (injected `Clock`, ports for external services, in-memory fakes), and where each boundary is tested (unit / integration / e2e)
- Correctness Properties: rules that hold for all valid inputs, each with an ID and the requirements it validates, e.g. `P-1: For any valid cart, total equals the sum of line items. Validates: 2.1, 2.3`

Give the rationale for key decisions. Every requirement must be addressed.

## test-plan.md

The test list written before any code. It is the executable form of the requirements.

```markdown
# Test Plan

## Test environment
- Stack: [language, build tool, test framework, assertion and mocking libraries]
- Focused test command: `[e.g. ./mvnw test -Dtest=CartServiceTest#addsItem]`
- Full suite command: `[e.g. ./mvnw verify]`
- Baseline: [result of the full suite before any change, or "not run yet"]

## Test cases

| ID | Req | Level | Given / When / Then | Test (file#method) |
|---|---|---|---|---|
| TC-1.1 | 1.1 | unit | Given an empty cart, when an item is added, then the cart holds 1 line with qty 1 | `CartServiceTest#addsFirstItemAsNewLine` |
| TC-1.2 | 1.1 | unit | Given a cart with item A, when A is added again, then qty becomes 2 | `CartServiceTest#incrementsQuantityForExistingItem` |
| TC-1.3 | 1.2 | unit | Given qty 0, when adding, then a validation error "Quantity must be positive" | `CartServiceTest#rejectsNonPositiveQuantity` |
| TC-2.1 | 2.1 | integration | Given a saved cart, when GET /carts/{id}, then 200 with its lines | `CartControllerIT#returnsSavedCart` |

## Property tests

| ID | Property | Validates | Approach |
|---|---|---|---|
| TC-P1 | P-1 | 2.1, 2.3 | Parameterized / property-based over generated carts |

## Coverage matrix
| Criterion | Test cases |
|---|---|
| 1.1 | TC-1.1, TC-1.2 |
| 1.2 | TC-1.3 |

## Not automated
- [Anything checked manually, and why it cannot be automated]
```

Rules:

- Every acceptance criterion has at least one test case; the coverage matrix shows it. Every correctness property has a test.
- For each criterion think through happy path, boundaries (empty, one, max, off-by-one), invalid input, error and failure of dependencies, and state that must stay unchanged.
- One behavior per test case. Names describe the behavior, not the method (`rejectsNonPositiveQuantity`, not `testAdd2`).
- Follow the test pyramid: mostly unit tests, integration tests only for real boundaries (DB, HTTP, queue), e2e only for critical flows.
- Prefer real implementations and in-memory fakes over mocks. Mock only slow, non-deterministic or side-effecting boundaries.
- Use the repository's real commands. Discover them (build files, wrappers, README, CI config) rather than assuming defaults.

## tasks.md

```markdown
# Implementation Plan

Focused test: `[command]` · Full suite: `[command]`

Definition of done for every task:
1. Its test cases were written first and seen failing for the expected reason (RED).
2. The minimal code makes them pass (GREEN), then the code is cleaned up with tests still green (REFACTOR).
3. The full suite passes. No test is skipped, disabled or weakened.

- [ ] 0. Establish the test baseline
  - Run the full suite and record the result in test-plan.md
  - Add the test harness or dependencies only if missing (the one task allowed without a failing test)

- [ ] 1. [Behavior slice, e.g. Add an item to the cart]
  - Tests: TC-1.1, TC-1.2
  - RED: write the tests in `src/test/.../CartServiceTest.java`; expected failure: [e.g. addItem returns an empty cart]
  - GREEN: implement in `src/main/.../CartService.java`
  - REFACTOR: [what to look at, or "none expected"]
  - _Requirements: 1.1_

- [ ] 2. [Next slice]
- [ ] 2.1 [Sub-slice]
  - Tests: TC-1.3
  - RED: ...
  - GREEN: ...
  - _Requirements: 1.2_

- [ ] N. Final verification
  - Full suite, build, lint; every TC in test-plan.md maps to a passing test
```

Rules:

- Coding tasks only. No deployment, user testing, metrics or docs-only work.
- Each task is a thin vertical slice of behavior, driven by the test cases it lists. Not "write the model", then "write the tests": tests and code for a behavior belong to the same task, tests first.
- Every test case in test-plan.md is listed by exactly one task.
- Order so each task builds on passing earlier tasks, with the core behavior first. Nothing is left unwired at the end.
- Max two levels (`1.`, `1.1`). Tests are never optional: do not mark test work with `*`.
