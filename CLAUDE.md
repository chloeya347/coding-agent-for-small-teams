# CLAUDE.md

This file guides Claude Code when maintaining this starter repository.

## What this repo is

This is a distributable starter kit, not an application. It bundles Markdown guidance that
teams copy into other repos to give Claude a consistent baseline for writing, reviewing,
debugging, verifying, and documenting work.

There is no build step, package manager, test runner, runtime dependency, or application code
in this repo. Working here means editing the starter content itself.

## Context layers

The repo is organized around context engineering. Know which layer you are editing:

- `rules/*.md` are always-on guardrails. They install to `.claude/rules/` in a target repo and
  should stay short, durable, and broadly applicable.
- `skills/<name>/SKILL.md` files are on-demand workflows. They install to `.claude/skills/` and
  should describe when to activate a workflow, what steps to follow, and what output to produce.
- `CLAUDE.md.template` is the target repo project guide. It is copied to a target repo as
  `CLAUDE.md` and filled with project-specific services, storage layout, safety boundaries,
  commands, entrypoints, and skill routing.

`README.md` documents the starter and installation flow. `SKILLS.md` documents the available
skills and routing guidance. Keep these entry files consistent with the actual files under
`rules/` and `skills/`.

## Current V2 data platform layer

This starter replaces the V1 robotics layer with a lightweight data platform extension for
repos that manage storage, databases, jobs, dataset exports, and shared deployments:

- Always-on rules are deliberately minimal: `coding-style` and `behavioral-guidelines` only.
- On-demand skills are independent tools with a light default flow:
  `clarify-task -> feature-dev -> code-review -> PR`. `clarify-task` writes the one-page
  feature doc (what + how); `feature-dev` implements it (tests where they pay off,
  verify via `verify-change`) and reconciles the doc; `code-review` is an independent
  check - for non-trivial changes a fresh reviewer gets only the doc and the diff.
  `tdd` is a standalone tool; `platform-debug-loop` is the off-ramp when behavior
  diverges.
- The feature doc is the only per-change artifact: one file, one page, updated in place.
  Do not reintroduce spec/plan/tasks bundles.
- The safety boundary (storage, databases, migrations, exports, deployments) lives in the
  target repo's `CLAUDE.md`, filled from `CLAUDE.md.template`, not in a rule file.

Do not turn the starter into an ops manual, and do not grow `rules/` back; workflow content
belongs in skills, project safety boundaries belong in the target `CLAUDE.md`.

## Editing conventions

- Keep changes surgical and consistent across mirrored entry points.
- Use ASCII punctuation and simple Markdown; avoid terminal-rendered tables and fancy symbols.
- Skill frontmatter is load-bearing: `name` and `description` must stay valid and clear.
- Put durable baseline behavior in `rules/` and repeatable task workflows in `skills/`.
- When adding or renaming a skill, update `SKILLS.md`, `README.md`, and `CLAUDE.md.template`
  routing if the change affects users.
- Respect the scope: no ops runbooks, backup/restore procedures, full MLOps system,
  language-specific pack, or CI automation unless explicitly requested.

## Following its own rules

This repo's own `rules/` apply to work done here. Safety and delegation guidance lives
inside the skills (`clarify-task`, `platform-debug-loop`) and in `CLAUDE.md.template`'s
safety boundary section; keep those consistent when editing.
