---
name: feature-dev
description: Use this skill to implement a feature or non-trivial change, typically from a feature doc written by /clarify-task. Implement directly, add tests where they pay off, verify real behavior, reconcile the doc, and ship via PR. Works standalone; other skills are optional tools, not required stages.
metadata:
  origin: team-dev-starter
---

# Feature Development

The default flow for a non-trivial change: `/clarify-task` writes the feature doc, this
skill implements it, `/code-review` checks the diff, then submit the PR. Every skill also
works on its own; nothing here requires another skill to have run first. Scale the
ceremony to the size of the change.

## When to Activate

- Implementing a feature or non-trivial change; read the feature doc first when one
  exists (run `/clarify-task` to create one if the change is non-trivial and has none)
- Small changes work without a doc; keep the verify and review steps

## The Loop

### 1. Implement

- Follow the doc's "How" section when there is one. If reality contradicts the doc (the
  approach does not work, an assumption is wrong), update the doc before building on.
- Work in small, reviewable steps. Keep functions small and files focused.
- Follow the team coding-style rules (`.claude/rules/coding-style.md`).
- Prefer adopting a proven approach over net-new code; confirm API/library behavior
  against docs rather than guessing.

### 2. Test where it pays

- Not everything needs a test first. Concentrate tests where they are cheap to write and
  durable: pure logic, data transforms, contract edges. Use `/tdd` when building
  test-first helps.
- Bug fixes are the exception: always write the reproducing test first. It is the
  cheapest high-value test there is.
- UI, wiring, and glue code: skip heavy unit tests and lean on the verify step instead.

### 3. Verify

- Run the test suite.
- Follow the doc's verification plan with `/verify-change`: run the app, observe the
  real behavior.
- The bar, regardless of how you got here: every success criterion in the doc is checked
  by *something* before the PR - a test or an observed run. "It should work" is neither.

### 4. Reconcile the doc

- If what was built deviates from the doc, update the doc in the same change so it ends
  up matching reality. One doc per feature; update it, do not fork it.
- Mark the doc's status implemented.
- Do not rewrite the success criteria to match what got built; if a criterion was
  dropped or changed, say so explicitly in the doc.

### 5. Review and submit

- Run `/code-review` on the diff. For non-trivial changes, run it independently: a
  fresh reviewer (subagent or teammate) gets only the feature doc and the diff - not
  your implementation reasoning - and devises its own checks from the doc's criteria.
- Fix real bugs before submitting.
- Work on a focused branch, not the shared main branch; push new branches with `-u`.
- Conventional commit message: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`,
  `perf`, `ci`. Short imperative subject; use the body to explain *why* when it
  isn't obvious.
- Open the PR with a short summary and a test plan; link or mention the feature doc.

## Output

A working, verified change submitted as a PR, with the feature doc matching what was
actually built and every success criterion checked by a test or an observed run.

## Anti-patterns

- Declaring a success criterion done without either a test or an observed run behind it.
- Skipping the reproducing test on a bug fix.
- Reviewing your own non-trivial diff with the same context that wrote it.
- Quietly deviating from the doc and leaving it stale.
- Rewriting the doc's success criteria after building to match what got built.
- Marking done on green tests without running the actual feature.
