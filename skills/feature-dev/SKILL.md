---
name: feature-dev
description: Use this skill to implement a feature after /clarify-task has written the feature doc and /tdd has turned its success criteria into failing tests. Implements to green, verifies real behavior, reconciles the doc, then hands off to /code-review before the PR.
metadata:
  origin: team-dev-starter
---

# Feature Development (implementation)

The team pipeline is:

```text
/clarify-task -> /tdd -> /feature-dev -> /code-review -> PR
```

This skill is the implementation stage. Planning lives in `/clarify-task` (the feature
doc), the failing tests come from `/tdd`, and the final gate before the PR is
`/code-review`. Scale the ceremony to the size of the change; a one-line fix skips the
pipeline entirely.

## When to Activate

- Implementing a feature that has a feature doc and failing tests
- If the doc is missing, run `/clarify-task` first; if the failing tests are missing,
  run `/tdd` first
- Trivial changes skip the doc and the RED stage; build directly and keep review

## Inputs

- **The feature doc** - its success criteria are the contract, its "How" section is the
  plan, its verification plan drives the verify step.
- **The failing tests from `/tdd`** - at least one per success criterion, failing for
  the right reason.
- If reality contradicts the doc (the approach does not work, a file does not exist, an
  assumption is wrong), stop and update the doc before continuing to build.

## The Loop

### 1. Implement to green

- Make the failing tests pass one at a time: minimum code, no extra features.
- Refactor with the tests holding the line.
- Work in small, reviewable steps. Keep functions small and files focused.
- Follow the team coding-style rules (`.claude/rules/coding-style.md`).
- Prefer adopting a proven approach over net-new code; confirm API/library behavior
  against docs rather than guessing.
- New behavior discovered mid-build goes through the same door: add it to the doc,
  lay down its failing test, then implement it.

### 2. Verify

- Run the full test suite; green is necessary, not sufficient.
- Follow the verification plan in the feature doc: actually run the app and confirm the
  behavior (see `verify-change` skill). Passing tests are not the same as a working
  feature.

### 3. Reconcile the doc

- If what was built deviates from the doc, update the doc in the same change so it ends
  up matching reality. One doc per feature; update it, do not fork it.
- Mark the doc's status implemented.
- Do not rewrite the success criteria to match what got built; if a criterion was
  dropped or changed, say so explicitly in the doc.

### 4. Hand off to review

- Run `/code-review` on the diff; it checks the diff against the doc's intent as well
  as correctness and quality.
- Fix real bugs and meaningful quality issues before submitting.

### 5. Submit the PR

- Work on a focused branch, not the shared main branch; push new branches with `-u`.
- Conventional commit message: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`,
  `perf`, `ci`. Short imperative subject; use the body to explain *why* when it
  isn't obvious.
- Before opening the PR, review the full diff against the base branch
  (`git diff <base>...HEAD`) and make sure tests and lint pass.
- Open the PR with a short summary and a test plan; link or mention the feature doc.

## Output

A working, reviewed, verified change submitted as a PR, with the feature doc matching
what was actually built; not just code that compiles.

## Anti-patterns

- Implementing before the failing tests exist; that inverts the pipeline back to
  code-first.
- Building a non-trivial feature without a feature doc.
- Quietly deviating from the doc and leaving it stale.
- Rewriting the doc's success criteria after building to match what got built.
- Opening the PR without the code-review pass.
- Marking done on green tests without running the actual feature.
