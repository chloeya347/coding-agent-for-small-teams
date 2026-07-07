# Skills in this kit

Skills are on-demand workflows. They are not always-on rules.

Use `rules/` for baseline behavior Claude should always follow. Use `skills/`
when a task calls for a specific workflow.

This starter includes a general development loop plus a V2 data platform
workflow layer.

## General development skills

- **feature-dev** - Implement a change from the feature doc: tests where they pay
  off, verify real behavior, reconcile the doc, ship via PR.
- **tdd** - Optional test-first RED-GREEN-REFACTOR loop: best for pure logic and
  contract edges, and always for bug reproductions.
- **code-review** - Review a diff for bugs and quality, measured against the feature
  doc. For non-trivial changes, run independently: a fresh reviewer gets only the
  doc and the diff.
- **verify-change** - Run the app or relevant checks and confirm the change
  behaves as intended, not just that tests pass.
- **clarify-task** - Clarify goal, risk, and verification, then write the one-page
  feature doc (what + how) the other skills consume. Also the entry step for debug
  or risky operations, where an inline plan is enough.

## Data platform V2 skills

- **platform-debug-loop** - Use when an upload, ingest, export, job, API, storage,
  or deployment behavior is failing and the failing layer is unclear.

## How the skills connect

Each skill stands alone; call any of them directly. For a non-trivial change the
default flow is:

```text
/clarify-task -> /feature-dev -> /code-review -> PR
  feature doc      implement +     independent
  (what + how)     verify          check of the diff
```

- The feature doc is the connective tissue: `/clarify-task` writes it, `/feature-dev`
  implements and reconciles it, `/code-review` measures the diff against it.
- `/code-review` runs independently for non-trivial changes: a fresh reviewer
  (subagent or teammate) gets only the feature doc and the diff, forms its own
  expectations from the criteria, and devises the tests they imply - the implementer
  never grades their own homework.
- `/tdd` and `/verify-change` are standalone tools: `/tdd` where test-first pays
  (pure logic, contract edges, always bug repros), `/verify-change` to confirm
  observed behavior.
- `/platform-debug-loop` is the off-ramp when something breaks and the layer is unclear.

One bar holds regardless of route: every success criterion in the doc is checked by
something before the PR - a test or an observed run. "It should work" is neither.

The feature doc stays one page and one file, never a spec/plan/tasks bundle. Durable
contracts (schemas, API shapes, export formats) graduate into project docs and become
the authority the implementation must mirror.

## Routing guide

For ordinary code development:

- `/clarify-task` for non-trivial work; it writes the feature doc.
- `/feature-dev` to implement it: tests where they pay off, verify per the doc's plan.
- `/code-review` before the PR - independent for non-trivial changes (fresh reviewer,
  doc + diff only).
- `/tdd` and `/verify-change` any time on their own; bug fixes always start with a
  reproducing test.

Trivial changes: build directly, keep review and verify.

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
/clarify-task -> feature doc
/feature-dev  -> implement, verify, reconcile the doc
/code-review  -> independent check (doc + diff only), then open the PR
/tdd, /verify-change, /platform-debug-loop as needed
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
