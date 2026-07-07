---
name: platform-debug-loop
description: Use this skill when debugging a data platform issue where the failing layer is unclear - frontend, API, services, worker jobs, wrapped tools, database, object storage, deployment, or timing. Guides an evidence-first loop to reproduce, isolate, and verify issues across the stack.
metadata:
  origin: team-dev-starter
---

# Platform Debug Loop

Use this when platform behavior is wrong and the cause is not obvious. The goal is to
reproduce the issue, collect evidence, isolate the failing layer, and verify the fix
without guessing.

## When to Activate

- An upload, ingest, labeling, export, or browse flow is failing
- A background job hangs, fails, retries forever, or produces wrong output
- API responses, database state, and stored objects point in different directions
- Behavior differs between the local stack and the shared deployment
- A wrapped external tool (converter, exporter) produces unexpected results
- The next debug check is unclear

## Safety and Delegation

- Debugging stays read-only against shared databases, object storage, and deployments
  unless the user explicitly allows changes.
- Respect the safety boundary in the repo's `CLAUDE.md`.
- If delegating, pass the task goal, boundaries, forbidden actions, and verification
  requirements explicitly; a subagent only knows the prompt it is given.

## The Loop

### 1. Reproduce

- State expected behavior and actual behavior.
- Reproduce the smallest case that shows the issue.
- Say which environment the repro runs in: unit test, local stack, or shared deployment.
- Do not move to fixes until the failure mode is clear enough to test.

### 2. Gather evidence

Collect exact evidence before changing things:

- Commands run and outputs observed
- Service logs per container, worker/job logs, browser or HTTP errors
- Job records: state, timestamps, error fields, retry counts
- Relevant database rows and storage object listings (read-only)
- Configs, env vars, versions, and paths in play
- Recent changes that could affect the behavior

### 3. Pick the layer

Identify the most likely failing layer before editing:

- **Frontend / UI** - rendering, state, requests sent from the browser
- **API** - routes, validation, serialization, status codes, auth
- **Service logic** - business rules between the API and storage
- **Worker / jobs** - job pickup, state transitions, retries, partial failures
- **Wrapped tools** - the external CLI or library the platform wraps: its version,
  config, inputs, and outputs
- **Database** - schema, migrations, data content, queries, connections
- **Object storage** - buckets, object keys, presigned URLs, permissions, missing or
  partial blobs
- **Deployment / infrastructure** - containers, networking, env vars, volumes, disk
  space, resource limits
- **Timing / async** - polling intervals, races between job states, stale reads, caching
- **Logs / evidence** - missing, misleading, or incomplete instrumentation

### 4. Test one hypothesis

- Change one variable at a time.
- Prefer read-only checks and the local stack before touching the shared deployment.
- Keep the test small enough that the result can confirm or reject the hypothesis.
- If the test fails, preserve the evidence and update the hypothesis.

### 5. Verify the fix

- Re-run the original repro.
- Say what changed, what was observed, and whether the issue is fixed.
- Say which environment the verification ran in; local-stack verification does not prove
  the shared deployment is fixed.
- Record unresolved risks and the next check if the fix is incomplete.

## Output

Report:

- Repro steps and environment
- Evidence collected
- Most likely failing layer
- Hypothesis tested
- Change made, if any
- Verification result and environment
- Remaining risk or next check

## Anti-patterns

- Guessing the cause before reproducing the issue
- Changing multiple layers at once
- Mutating shared databases, storage, or deployments while "just debugging"
- Treating local-stack behavior and shared-deployment behavior as equivalent
- Claiming a debug conclusion without logs, commands, job records, or observed behavior
- Expanding the debug pass into a full schema review or data-quality audit
