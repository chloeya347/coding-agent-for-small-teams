---
name: clarify-task
description: Use this skill as the entry clarification step for any task when the goal, risk, inputs/outputs, or verification method is unclear. For implementation work it ends by writing the one-page feature doc (what the feature is + how it will be implemented) that feeds the pipeline /tdd -> /feature-dev -> /code-review -> PR. Use before non-trivial implementation, commands, data work, schema or migration changes, integration, debugging, or work that touches hard-to-reverse state such as shared databases, object storage, exported datasets, or shared deployments.
metadata:
  origin: team-dev-starter
---

# Clarify Task

Use this before any non-trivial work where the task, risk, or verification path is not
already clear. The goal is to clarify the next step before changing code, data, schemas,
infrastructure, or deployment state.

## When to Activate

- Starting a non-trivial task, including data ingest, labeling, export, or pipeline work
- Touching hard-to-reverse state: shared databases, object storage, exported datasets,
  shared deployments, or production-like systems
- Preparing schema changes, migrations, or component integration
- Debugging a system, job, dataset, or result when the next check is unclear
- Any task where the expected outcome, risk, inputs, outputs, or verification method is fuzzy

## Clarify the Task

Start by classifying the task:

- **Code** - implementation, refactor, interface change, script change
- **Data** - ingest, conversion, labeling, cleaning, dataset export, dataset migration,
  inspection
- **Schema** - database schema, migrations, API contracts, storage layout
- **Integration** - connecting services, APIs, storage, or wrapped external tools
- **Jobs / pipeline** - workers, job state, retries, long-running processing
- **Deployment / infrastructure** - containers, compose stacks, env vars, volumes,
  networking, shared servers
- **Debug** - identifying why a system, job, dataset, or result is wrong

## Ask Before Acting

**IMPORTANT: DO NOT MAKE ASSUMPTIONS**
Clarify only what matters for the next step:

- Ask only the minimum blocking questions needed for the next step. If the answer can be
  found by inspecting files, commands, logs, configs, or docs, inspect them instead of
  asking the user.
- What is the desired outcome?
- What files, commands, services, databases, buckets, datasets, or jobs are involved?
- Is this reversible or not: code-only, local stack, or shared deployment / shared data?
- What can change, and what must not change?
- What would count as success?
- How should the result be verified?
- What evidence should be reported back?

## Safety and Delegation

- Before touching hard-to-reverse state (shared databases, object storage, exported
  datasets, shared deployments), read the safety boundary in the repo's `CLAUDE.md` and
  respect it.
- Default posture for shared state: start read-only, prefer dry runs and previews, and
  call out any delete or overwrite plainly before it runs.
- If delegating to a subagent, treat it as knowing only its prompt: pass the task goal,
  relevant context, safety boundaries, forbidden actions, and verification requirements
  explicitly, and review its result critically.

## Output: the feature doc

For implementation work (Code, Data, Schema, Integration, Jobs, Deployment), end the
clarification pass by writing one document: the feature doc. It is the spec for the
change and feeds the rest of the pipeline
(`/clarify-task -> /tdd -> /feature-dev -> /code-review -> PR`): `/tdd` turns its
success criteria into failing tests, `/feature-dev` implements to green and reconciles
it, and `/code-review` and `/verify-change` check the result against it.

- One document per feature, one page. No separate spec/plan/tasks files.
- Location: wherever the target repo's `CLAUDE.md` says feature docs live
  (default: `plans/<yyyy-mm-dd>-<short-slug>.md`).
- Update it in place as understanding changes; never fork it. It should end up
  matching what was actually built.
- Do not rewrite the success criteria after building to match what got built.

Template:

```markdown
# <feature name>

Status: draft | building | implemented (<date>)

## What

- Problem / goal:
- User-visible behavior:
- Success criteria:
- Out of scope:

## How

- Approach (a few sentences):
- Components / files touched:
- Phases (only if more than one):
- Risks / unknowns:
- Safety boundary (shared state touched, if any):
- Verification plan (how /verify-change will confirm it):
```

For non-implementation tasks (a debug entry point, a small risky operation), skip the
doc; a short inline plan is enough:

- Task type, risk level and safety boundary
- Inputs and artifacts involved
- Success criteria and verification method
- Next action

If the task is still ambiguous or unsafe, stop and ask for confirmation instead of guessing.

## Anti-patterns

- Jumping into changes before identifying whether hard-to-reverse state such as shared
  databases, object storage, exported datasets, or shared deployments can be affected
- Treating local-stack verification and shared-deployment verification as the same thing
- Running a migration or data operation without stating what it changes and how to undo it
- Delegating to a subagent without passing the relevant boundaries and context
- Turning the clarification step into a full debug session or tutorial
- Letting the feature doc grow past one page, or splitting it into spec/plan/tasks files
