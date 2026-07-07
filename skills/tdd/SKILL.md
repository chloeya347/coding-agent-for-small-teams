---
name: tdd
description: Use this skill when writing new code, fixing a bug, or refactoring. Enforces the test-first RED-GREEN-REFACTOR loop. Language-agnostic; works with whatever test runner the project uses.
metadata:
  origin: team-dev-starter
---

# Test-Driven Development

Write the test before the code. The failing test proves the test works; the passing test
proves the code works.

## When to Activate

- Adding new functionality or an API endpoint
- Fixing a bug; write a test that reproduces it first
- Refactoring; existing tests are your safety net

## As a pipeline stage

In the team pipeline (`/clarify-task -> /tdd -> /feature-dev -> /code-review -> PR`),
this skill runs right after the feature doc is written and before implementation starts:

- Turn each of the doc's success criteria into at least one failing test (RED), failing
  for the right reason. `/feature-dev` then implements to green.
- If a criterion cannot be expressed as a test, that is a doc problem: flag it and sharpen
  the criterion in the doc rather than skipping it silently.
- The RED-GREEN-REFACTOR micro-cycle below still applies to each new slice of behavior
  discovered during implementation.
- Works without a doc too: bug fixes and small changes use the bug-fix variant below.

## The Cycle

1. **RED** - write one small test for the next piece of behavior. Run it. Confirm it
   fails, and fails for the *right reason* (asserting the behavior, not a typo).
2. **GREEN** - write the minimum code to make it pass. No extra features.
3. **Run** - confirm it passes and you didn't break other tests.
4. **REFACTOR** - clean up names, duplication, structure, with the test holding the line.
5. Repeat for the next slice of behavior.

## Bug-fix variant

1. Write a test that reproduces the bug -> it fails, proving the bug exists.
2. Fix the code -> the test passes, proving the fix.
3. The test stays, preventing regression.

## Test structure (Arrange-Act-Assert)

```javascript
test('describes the behavior', () => {
  // Arrange - set up inputs and state
  // Act     - call the code under test
  // Assert  - check the observable result
})
```

## Guidance

- Test **behavior**, not implementation detail; tests should not break on a harmless refactor.
- Keep tests isolated; no shared mutable state between them.
- When a test fails unexpectedly, fix the implementation, not the test, unless the test
  itself is wrong.
- Aim for solid coverage of the code that matters; don't chase 100% for its own sake.

## Anti-patterns

- Writing the implementation first, then back-filling tests.
- Asserting on internals so tightly that every refactor breaks the suite.
- Deleting/weakening a test to make a build go green.
