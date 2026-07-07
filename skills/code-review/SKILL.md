---
name: code-review
description: Use this skill to review a working diff before committing or opening a PR. Catches correctness bugs and quality issues (readability, duplication, error handling, obvious performance problems). Lightweight, internal-dev focused.
metadata:
  origin: team-dev-starter
---

# Code Review

A focused pass over the current change before it ships. Goal: catch real bugs and
meaningful quality issues, not to nitpick style a formatter already handles.

## When to Activate

- After writing or modifying a meaningful chunk of code
- Before committing to a shared branch or opening a PR

## Review independently

The reviewer should not be the mind that wrote the code. For non-trivial changes, run
this skill as a fresh, independent pass: spawn a subagent (or ask a teammate) and give
it exactly two inputs - the feature doc and the diff. Withhold the implementation
conversation and reasoning.

The independent reviewer:

1. Reads the doc's "What" and success criteria first and forms its own expectation of
   the behavior before reading any code.
2. Devises the test cases the criteria imply, then checks which of them exist in the
   diff. Missing ones are findings, not footnotes.
3. Walks the checklist below on the diff.

This restores the "no one grades their own homework" property without requiring the
implementer to write every test first.

## How to Run

1. If the change has a feature doc (from `/clarify-task`), read it first; it states the
   intent the diff is measured against.
2. Get the diff: `git diff` (uncommitted) or `git diff <base>...HEAD` (whole branch).
3. Read every changed hunk with intent; don't skim.
4. Walk the checklist below.
5. Run the relevant tests.

## What to Check

### Intent (when a feature doc exists)

- The diff implements what the doc's "What" section says, no more and no less.
- Nothing from the doc's "Out of scope" list crept in.
- Deviations from the doc's "How" section are either justified and reflected in the doc,
  or reverted; never silent.
- Each success criterion has a corresponding test (see `tdd` skill).

Without a doc, measure the diff against the stated task instead.

### Correctness (highest priority)

- Off-by-one, boundary, and empty-input cases
- Unhandled `null`/`undefined`/error paths
- Logic that doesn't match the stated intent
- Race conditions or ordering assumptions

### Quality

- Functions doing too much (split if > ~50 lines)
- Files that have grown unfocused (> ~800 lines)
- Deep nesting (> 4 levels); prefer early returns
- Duplicated logic that should be extracted
- Missing or swallowed error handling
- Leftover debug output (`console.log`, prints) or commented-out code
- New behavior without a test

### Performance (when relevant)

- N+1 queries; batch or join
- Unbounded / un-paginated queries
- Repeated expensive work that could be cached

### Basic hygiene

- No hardcoded secrets (keys, passwords, tokens)
- Input validated at system boundaries

## Severity & Action

| Level | Action |
|-------|--------|
| HIGH - bug or significant issue | Fix before merge |
| MEDIUM - maintainability | Fix when reasonable |
| LOW - minor/style | Optional |

## Output

A short list of findings grouped by severity, each with file:line and a concrete
suggestion. Confirm tests pass before approving.

> Deep security review (auth, payments, user data, external surfaces) is out of scope
> here; bring in dedicated security review when a project needs it.
