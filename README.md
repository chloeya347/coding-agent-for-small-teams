# Team Dev Starter - V2 Data Platform

A small, language-agnostic starter bundle for internal development teams using
Claude Code. Copy it into a target repo to give Claude a consistent baseline for
how your team writes, reviews, debugs, and verifies work.

This is a starter kit, not an application project. It contains Markdown guidance,
rules, and skills that teams adapt for their own repos. There is no build step,
package manager, test runner, or runtime dependency in this repo.

V2 replaces the V1 robotics layer (see `team-dev-starter-v1-delivery`) with a
data platform layer for repos that manage storage, databases, jobs, dataset
exports, and shared deployments.

## Core idea: context engineering

This starter separates project context into layers:

- `rules/` = always-on guardrails. These are the baseline behaviors Claude should follow throughout the project.
- `skills/` = on-demand workflows. These are task-specific procedures Claude can use when a type of work is triggered.

Project-specific details (services, buckets, schemas, commands, deployment
boundaries) belong in the target repo's `CLAUDE.md`, created from
`CLAUDE.md.template`.

## What's in here

```text
team-dev-starter-v2-data-platform/
|-- README.md
|-- CLAUDE.md.template
|-- SKILLS.md
|-- rules/
|   |-- coding-style.md
|   `-- behavioral-guidelines.md
`-- skills/
    |-- feature-dev/
    |-- tdd/
    |-- code-review/
    |-- verify-change/
    |-- clarify-task/
    `-- platform-debug-loop/
```

## V2 data platform extension

V2 adds a lightweight layer for data platform work: services that ingest, store,
label, and export data, backed by a database, object storage, background jobs,
and a shared deployment.

It is not an ops manual. It gives the team a shared operating model: what must
always be respected around hard-to-reverse state, and which workflow to use when
something in the stack is failing.

### Always-on rules (kept minimal)

Rules are deliberately limited to two files: `coding-style.md` and
`behavioral-guidelines.md`. Everything workflow-shaped lives in skills, and the
safety boundary (storage, databases, migrations, exports, deployments) lives in
the target repo's `CLAUDE.md`, which is always loaded anyway. This keeps the
always-on context small.

### On-demand skills

- `skills/clarify-task/` - The planning stage of the pipeline
  (`clarify-task -> tdd -> feature-dev -> code-review -> PR`). Clarifies goal,
  risk, and verification for any non-trivial work, then writes the one-page
  feature doc (what + how) the rest of the pipeline consumes.
- `skills/platform-debug-loop/` - Use when an upload, ingest, export, job, API,
  storage, or deployment behavior is failing and the failing layer is unclear.

## How to use it in a repo

1. Copy the rules into the target repo:

   ```bash
   mkdir -p <repo>/.claude/rules
   cp team-dev-starter-v2-data-platform/rules/*.md <repo>/.claude/rules/
   ```

   If the repo already has rules of its own, copy selectively instead of
   overwriting.

2. Copy the skills into the target repo:

   ```bash
   mkdir -p <repo>/.claude/skills
   cp -R team-dev-starter-v2-data-platform/skills/* <repo>/.claude/skills/
   ```

3. Create the project guide:

   ```bash
   cp team-dev-starter-v2-data-platform/CLAUDE.md.template <repo>/CLAUDE.md
   ```

4. Fill in the project-specific blanks in `CLAUDE.md`: services, storage layout,
   safety boundaries, commands, and entrypoints.

5. Skim `SKILLS.md` and agree which skills the team should use for common work.

## How to think about the layers

Use `rules/` sparingly, for things Claude should always remember (style and
behavioral baselines only).

Use `skills/` for repeatable workflows that should be triggered by task type.

Use the target repo's `CLAUDE.md` for project safety boundaries and concrete
facts; it is always loaded, so it plays the always-on role without a separate
rule file.

For example, a debugging loop belongs in `skills/` because it is triggered by a
failure, while "never remove volumes on the shared stack" belongs in the target
repo's `CLAUDE.md` safety boundary.

## Scope notes

- Internal development focus. This kit gives teams a practical baseline, not a
  complete ops, backup, compliance, CI, or MLOps system.
- Generic by design. The base kit does not assume a language, framework,
  database, or storage system.
- The data platform V2 layer is intentionally lightweight. It protects
  hard-to-reverse state and structures debugging without turning this starter
  into an ops manual.
- Add project-specific details in the target repo's `CLAUDE.md`, not in this
  shared starter.
