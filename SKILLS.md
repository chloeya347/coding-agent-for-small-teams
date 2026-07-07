# Skills in this kit

Skills are on-demand workflows. They are not always-on rules.

Use `rules/` for baseline behavior Claude should always follow. Use `skills/`
when a task calls for a specific workflow.

This starter includes a general development loop plus a V2 data platform
workflow layer.

## General development skills

- **feature-dev** - The implementation stage: make the failing tests pass, verify
  real behavior, reconcile the feature doc, then hand off to code-review and the PR.
- **tdd** - The spec-to-tests stage: turn the feature doc's success criteria into
  failing tests before implementation; also the RED-GREEN-REFACTOR cycle for any
  new code or bug fix.
- **code-review** - Review your working diff for bugs, regressions, missing
  tests, and quality issues before pushing.
- **verify-change** - Run the app or relevant checks and confirm the change
  behaves as intended, not just that tests pass.
- **clarify-task** - The planning stage: clarify goal, risk, and verification, then
  write the one-page feature doc (what + how) the rest of the pipeline consumes.
  Also the entry step for debug or risky operations, where an inline plan is enough.

## Data platform V2 skills

- **platform-debug-loop** - Use when an upload, ingest, export, job, API, storage,
  or deployment behavior is failing and the failing layer is unclear.

## How the skills connect

The skills form one pipeline: state what success looks like before building, then check
the result against that statement honestly. One artifact - the feature doc - flows
through every stage.

```text
/clarify-task    plan: clarify goal, risk, verification, then write the
                 FEATURE DOC (one page: what + how; updated in place, never forked)
       |
/tdd             spec -> tests: the doc's success criteria become failing
                 tests (RED), before any implementation exists
       |
/feature-dev     implement: make the tests pass (GREEN), verify real behavior
                 via /verify-change per the doc's verification plan, reconcile
                 the doc with what was actually built
       |
/code-review     final gate: the diff against the doc's intent, plus
                 correctness and quality
       |
PR               submit: focused branch, conventional commit, summary +
                 test plan, link the feature doc

/platform-debug-loop  off-ramp at any stage: behavior diverges and the
                      failing layer is unclear
```

The thread that ties the stages together is the feature doc's success criteria:

- `/clarify-task` forces them to exist, in writing, before any code.
- `/tdd` turns them into executable checks; the failing test is the spec made runnable.
- `/feature-dev` implements to green and reconciles the doc with reality.
- `/verify-change` (inside feature-dev's verify step) observes the running system
  against them (code that *runs* wrong).
- `/code-review` reads the final diff against them (code that *reads* wrong).
- `/platform-debug-loop` is the same reasoning in reverse: state expected behavior,
  then search for the layer that violates it.

Spec-first, kept lightweight: the feature doc is one page and one file, not a
spec/plan/tasks bundle with its own lifecycle. The spec lives in three places matched
to their lifetimes: the feature doc (per change, ends up matching what was built), the
tests (permanent and executable), and the project docs (permanent prose). Scale it by
contract lifetime: a one-liner needs no doc; a feature needs the doc plus tests; a
schema, API shape, or export format that other systems consume should be written down
in project docs first and treated as the authority the implementation must mirror.

## Routing guide

For ordinary code development, follow the pipeline in order:

1. `/clarify-task` - writes the one-page feature doc.
2. `/tdd` - turns the doc's success criteria into failing tests.
3. `/feature-dev` - implements to green, verifies behavior (`/verify-change`),
   reconciles the doc.
4. `/code-review` - final gate on the diff.
5. Submit the PR.

Trivial changes skip the pipeline: build directly, keep review and verify.
`/verify-change` and `/tdd` also work standalone for bug fixes and small changes.

For platform work touching object storage, shared databases, migrations, dataset
exports, jobs, or shared deployments, start with `/clarify-task` unless the task
is already narrow, safe, and well-scoped.

- Use `/platform-debug-loop` when something is failing and you do not yet know
  which layer is responsible.

If a task touches shared databases, object storage, exported datasets, or the
shared deployment, follow the safety boundary in the repo's `CLAUDE.md`.

## Install into a repo

```bash
mkdir -p <repo>/.claude/skills
cp -R team-dev-starter-v2-data-platform/skills/* <repo>/.claude/skills/
```

Each skill becomes invocable as `/<name>`, for example:

- `/feature-dev`
- `/tdd`
- `/code-review`
- `/verify-change`
- `/clarify-task`
- `/platform-debug-loop`

## Suggested team norm

For normal code changes:

```text
/clarify-task   -> writes the feature doc
/tdd            -> doc criteria become failing tests
/feature-dev    -> implement to green, verify, reconcile the doc
/code-review    -> final gate on the diff
open the PR
```

For platform changes touching storage, databases, jobs, or deployments:

```text
/clarify-task first when the task is unclear or risky
/platform-debug-loop when the failing layer is unclear
/code-review and /verify-change before shipping
```

## Not in this starter

- Full ops runbooks, backup/restore procedures, or disaster recovery.
- Full MLOps, experiment tracking, or CI automation.
- Language-specific packs for TypeScript, Python, Go, React, or other stacks.
- Project-specific service, schema, bucket, or deployment details.

Put project-specific details in the target repo's `CLAUDE.md`.
