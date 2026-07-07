---
name: verify-change
description: Use this skill to confirm a change actually works by running the app and observing real behavior, not just that tests pass. Use before pushing, when validating a fix, or when checking a feature end-to-end.
metadata:
  origin: team-dev-starter
---

# Verify a Change

Passing tests prove the code does what the tests check. Verification proves the *feature*
works. Do this before claiming something is done.

## When to Activate

- Before pushing a change you want to call "working"
- Validating that a bug fix actually fixes the reported behavior
- Checking a feature end-to-end after building it

## How to Verify

1. **Start from the feature doc when there is one** - its "Verification plan" is the
   script for this pass, and its success criteria are what you check off. Without a doc
   (bug fix, small change), verify against the reported behavior instead.
2. **Run the tests** - unit/integration first. Green is necessary, not sufficient.
3. **Run the app** - start it the way it actually runs (dev server, CLI, etc.).
4. **Exercise the change** - reproduce the exact path the change affects:
   - For a feature: walk the user flow that uses it.
   - For a bug fix: reproduce the original repro steps and confirm it's gone.
5. **Observe, don't assume** - read the output/UI/logs and confirm the real behavior
   matches the intent. Check the error path too, not just the happy path.
6. **Note what you checked** - say which scenarios you ran and what you saw, so a
   reviewer knows the verification was real.

## Report

State plainly:

- What you ran (commands, flow)
- What you observed (actual result)
- Whether it matches intent — when a feature doc exists, per success criterion — and any
  caveat or untested edge

If something failed, say so with the output; don't paper over it.

## Anti-patterns

- "Tests pass, so it works" without running the actual feature.
- Verifying only the happy path.
- Claiming done on behavior you never observed.
