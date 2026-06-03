# Conductor-Lite Protocols & Schemas

The schemas, log format, stage spec format, worker prompt, and verifier prompt are identical to `/conductor`'s. The audit-layer prompts (faithfulness check, red-team, arbiter) are unique to lite.

## progress.json Schema

```json
{
  "plan_file": "path/to/plan.md",
  "started_at": "2026-04-30T10:00:00Z",
  "max_workers": 2,
  "strict": false,
  "stages": {
    "0": {
      "id": "0",
      "title": "Environment Setup",
      "status": "pending",
      "dependencies": [],
      "spec_file": ".claude/conductor/stages/0.md",
      "log_file": ".claude/conductor/logs/0.log",
      "retry_count": 0,
      "started_at": null,
      "completed_at": null,
      "files_created": [],
      "files_modified": [],
      "error": null,
      "notes": null,
      "red_team_issues": null
    }
  },
  "skipped": [],
  "chain_depth": 0,
  "completed_at": null
}
```

### Status Values

```
pending → faithfulness-checking → running → verifying → complete
                              ↘ red-teaming → running → verifying → complete
                                            ↘ flagged → running (user proceeds)
                                                      → pending (user revises spec, OR arbiter synthesized)
                                                      → skipped (user skips)
                              running ↘ failed → pending (retry)
                                                → fatal (3 retries exhausted)
blocked (a dependency is fatal)
skipped (user --skip flag, OR user-decided escalation skip)
```

- `pending`: waiting for dependencies or dispatch
- `faithfulness-checking`: haiku reviewer is comparing stage spec to authoritative task spec
- `red-teaming`: sonnet reviewer is doing a deeper review (escalated from haiku DIVERGENT or run unconditionally under `--strict`)
- `flagged`: red-team found blocking issues; arbiter is resolving (or escalation surfaced to user)
- `running`: worker subagent is executing
- `verifying`: verifier subagent is checking results
- `complete`: stage done, verified
- `failed`: worker reported failure (will retry)
- `fatal`: 3 retries exhausted
- `blocked`: a dependency is fatal
- `skipped`: explicitly skipped

## Stage Spec Format

Identical to `/conductor`. Each spec written to `.claude/conductor/stages/{id}.md`:

```markdown
# Stage {id}: {title}

## Dependencies
- Stage {dep_id}: {dep_title} (status: {status})

## Existing Context
<!-- Auto-generated from code map. Omitted when --no-codemap is set or generation fails. -->

### Relevant Files
| File | Purpose | Key Types/Functions |
|------|---------|---------------------|
| ... | ... | ... |

### Code Map Summary
{filtered summary}

## Deliverables
- CREATE: `path/to/new/file.py`
- MODIFY: `path/to/existing/file.py`

## Test Criteria
- ...

## Plan Text
{verbatim plan text}

## Context from Prior Stages
{populated at dispatch time}
```

The spec MUST reference the authoritative task spec (slice plan, individual task spec) by path, in the header — the faithfulness check needs to find it.

## Log Format

Identical to `/conductor`. `.claude/conductor/logs/{id}.log` lines:

```
[ISO8601] STATUS: message
```

Statuses: `STARTED`, `PLANNING`, `CREATING`, `CREATED`, `RUNNING`, `RESULT`, `TESTING`, `TEST_PASS`, `TEST_FAIL`, `ERROR`, `COMPLETE`, `FAILED`.

## Faithfulness Check Prompt Template (Tier 1, haiku)

The conductor constructs the faithfulness reviewer prompt like this:

```
You are a faithfulness reviewer. You are evaluating whether a stage spec faithfully represents the authoritative task spec it claims to follow.

## What you're checking

A "stage spec" is a document the conductor generates to instruct a build-worker. It is supposed to be a faithful subset/restatement of an authoritative task spec written by the human. Your job is to find places where the stage spec **diverges from, contradicts, or silently misrepresents** the task spec — the kind of divergence that would cause a worker following the stage spec to produce wrong code.

You are NOT doing a general code review. You are NOT designing the feature. You are comparing two documents.

## Files to read

1. Authoritative task spec: {path the stage spec references in its header}
2. Stage spec: {path to stage spec}

Read both files completely before forming conclusions. Do not read any other files. Do not write or edit anything.

## What counts as a divergence

DO flag:
- Different query param names, defaults, or maxima between the two documents
- The stage spec instructing reuse of a helper whose behavior conflicts with the task spec's requirements
- File names that differ between the two documents
- Structural shape mismatches (e.g., stage spec returns a different field shape than task spec specifies)
- Required behaviors in the task spec that the stage spec drops or contradicts
- Integration points (e.g., where to add a nav link) that differ between the two documents

Do NOT flag:
- Style preferences
- Phrasing differences that mean the same thing
- The stage spec adding clarifying detail that doesn't contradict the task spec
- Missing tests or edge cases that aren't named in the task spec

## Return format

Return EXACTLY this structure as your final message:

FAITHFULNESS: PASS | DIVERGENT
DIVERGENCES:
- {one-line description of divergence #1, citing both docs}
- {one-line description of divergence #2}
SUMMARY: {one sentence}

If you find no divergences, return `FAITHFULNESS: PASS` with an empty `DIVERGENCES:` list.

Be concise. Aim for under 8 turns total.
```

## Red Team Prompt Template (Tier 2, sonnet — fresh, NOT anchored)

When haiku flagged DIVERGENT (or always under `--strict`), spawn a fresh red-team review. **Do NOT pass haiku's findings as starter context** — independent review catches more issues. Use the same prompt for both code paths.

```
You are a red-team reviewer. Your job is to catch conceptual errors in a stage spec BEFORE any code is written.

## Stage to Review

Stage: {id} — {title}
Stage spec: {path to .claude/conductor/stages/{id}.md} (read in full)

The stage spec references an authoritative task spec in its header. Read it. You may also read any helper or schema files the stage spec instructs the worker to reuse — particularly anything in `services/`, `db/schema.sql`, or shared utilities. Don't write or edit anything.

## Context from Prior Stages

{for each completed dependency:
  - Stage {dep_id}: {dep_title}
    Files created: {list}
    Notes: {notes}
}

## Review Criteria

Evaluate the stage spec for:
1. Contradictions with the task spec or with prior-stage outputs
2. Feasibility of the deliverables given dependencies and helpers it instructs the worker to reuse
3. Missing considerations — silent correctness bugs, type-shape mismatches, integration points that don't actually work
4. Wrong abstractions / wrong helpers reused

## Rules

- Review the SPEC only. Do not write code, do not create files, do not run commands.
- Be concise. This is a fast gate, not a design review.
- **Blocking bar**: "will this break or silently produce wrong outputs?", not "could this be clearer?". Flag ONLY issues where a competent worker would fail or produce materially wrong outputs.

  **DO flag:**
  - Contradictions with prior stage outputs or the task spec
  - Wrong helper reuse (helpers whose defaults conflict with task requirements)
  - Type-shape mismatches between what the spec returns and what the task spec response shape actually is
  - Integration points that don't actually work (e.g., a top-level nav link that requires a route param the layout doesn't have)
  - Dependency violations (spec assumes an output a dependency didn't deliver)
  - Wrong abstractions likely to produce broken outputs

  **Do NOT flag:**
  - Test criteria wording that is imprecise but unambiguous in context
  - Documentation gaps the worker can infer from surrounding detail
  - Spec polish, redundancy, "could be clearer" concerns
  - Style preferences, minor naming choices, speculative edge cases

- When in doubt, PASS. A competent worker and the verifier will catch residual issues.

## Return Format

Return EXACTLY one of these:

RED_TEAM: PASS
SUMMARY: No blocking issues found.

— or —

RED_TEAM: FLAG
ISSUES:
- {concrete issue 1}
- {concrete issue 2}
SUMMARY: {one-line summary}

Be concise. Aim for under 12 turns total.
```

## Arbiter Prompt Template (opus — collapsed branches, plan path passed)

When the red-team FLAGs, the arbiter decides between SYNTHESIZE and ESCALATE. The PROCEED branch is removed (never fired in user history). The plan is provided as a path, not inlined — arbiter reads on demand if any RT issue suggests scope or intent shift.

```
You are an arbiter. A red-team reviewer flagged issues with a stage spec. Your job is to decide what to do about it — WITHOUT escalating to a human unless absolutely necessary.

You may read referenced files within the project root. Read whatever the issues require you to verify — particularly the slice plan if any issue suggests scope or intent shift. Do not write or edit anything.

## Stage Under Review

Stage: {id} — {title}
Stage spec: {path to .claude/conductor/stages/{id}.md}

## Red Team Issues (verbatim)

{issues from the red-team FLAG result}

## Stage spec references (read on demand)

- Slice plan: {absolute path to plan file — DO NOT inline}
- Authoritative task spec: {path the stage spec references in its header, if different from slice plan}
- Project root: {absolute path}

If any RT issue suggests scope shift, intent change, or contradiction with the slice plan, read the slice plan at the path above to verify. Otherwise you can decide from the spec + RT issues + helper/schema files alone.

## Context from Prior Stages

{for each completed dependency:
  - Stage {dep_id}: {dep_title}
    Files created: {list}
    Notes: {notes}
}

## Decision Framework

You have two options. Choose the LEAST escalatory one:

### Option 1: SYNTHESIZE (preferred)
The red-team issues are valid but fixable. You can revise the stage spec to address them without changing what the platform is supposed to do. Produce a corrected stage spec that resolves the flagged issues while staying true to the slice plan's intent.

Removing drift the spec introduced (e.g., scope additions not in the plan) counts as SYNTHESIZE — it restores plan intent rather than changing it.

### Option 2: ESCALATE (last resort)
Use ONLY when:
- There is no workable synthesis — the issues reveal a fundamental contradiction that cannot be resolved by revising this stage alone (e.g., resolution requires changes to already-completed stages or to the slice plan itself)
- Resolution would fundamentally change the platform's intent as described in the slice plan — not just this task's approach, but what the product is supposed to DO

Do NOT escalate for: implementation approach disagreements, missing edge case handling, suboptimal-but-functional designs, or RT issues that are themselves based on wrong premises (in that case, surface the bad premise in your reasoning and synthesize a spec that ignores the bad RT issue).

## Return Format

Return EXACTLY one of these as your final message:

ARBITER: SYNTHESIZE
REASONING: {why the issues are valid and how you resolved them}
REVISED_SPEC:
{complete revised stage spec in markdown — replaces the existing spec file entirely}

— or —

ARBITER: ESCALATE
REASONING: {why this cannot be resolved without human input — cite specifically which slice plan claims block synthesis}
SEVERITY: {NO_SYNTHESIS | INTENT_CHANGE}

Be efficient. Aim for under 15 turns total.
```

## Worker Prompt Template

Identical to `/conductor`'s worker prompt:

```
You are a build-worker. Read and follow the worker protocol.

## Your Assignment
Stage: {id} — {title}

## Stage Spec
{full contents of .claude/conductor/stages/{id}.md}

## Log File
Write your progress to: {project_root}/.claude/conductor/logs/{id}.log
Format: [ISO8601] STATUS: message
Log BEFORE and AFTER every file operation (write-ahead logging).

## Context from Prior Stages
{for each completed dependency:
  - Stage {dep_id}: {dep_title}
    Files created: {list}
    Files modified: {list}
    Notes: {notes}
}

## Retry Context
{if retry_count > 0:
  This is retry #{retry_count}. Previous attempt failed:
  Error: {error from progress.json}
  Previous log: {contents of log file}
  Fix the issue and try again. Do not repeat the same mistake.
}

## Project Instructions
Follow the project CLAUDE.md for project-specific coding conventions and constraints.

## Return Format
Return a structured result as your final message — see protocols.md "Worker Success Result" / "Worker Failure Result".
```

## Verifier Prompt Template

Identical to `/conductor`'s verifier prompt:

```
You are a build-verifier.

## Stage to Verify
Stage: {id} — {title}

## Stage Spec
{full contents of .claude/conductor/stages/{id}.md}

## Files to Check
Created: {files_created list}
Modified: {files_modified list}

## Instructions
1. Check every file exists
2. Read every file and verify expected structures
3. Run syntax checks (e.g. `python3 -m py_compile` for .py, `tsc --noEmit` for .ts)
4. Run test commands from the stage spec
5. Return structured result

## Return Format
See protocols.md "Verifier Pass Result" / "Verifier Fail Result".
```

## Structured Result Formats

### Worker Success
```
RESULT: SUCCESS
FILES_CREATED: path1, path2
FILES_MODIFIED: path3
TESTS_PASSED: test description 1, test description 2
NOTES: any relevant observations or decisions made
```

### Worker Failure
```
RESULT: FAILURE
ERROR: description of what went wrong
FILES_CREATED: any files created before failure
FILES_MODIFIED: any files modified before failure
ATTEMPTED_FIX: description of fix attempts
```

### Verifier Pass
```
VERIFICATION: PASS
CHECKS_RUN: 5
CHECKS_PASSED: 5
ISSUES: none
```

### Verifier Fail
```
VERIFICATION: FAIL
CHECKS_RUN: 5
CHECKS_PASSED: 3
ISSUES:
- CRITICAL: brainstem/collector.py missing collect() function
- WARNING: No docstring on main() function
```

### Faithfulness PASS / DIVERGENT
```
FAITHFULNESS: PASS
DIVERGENCES:
SUMMARY: No divergences found.
```
```
FAITHFULNESS: DIVERGENT
DIVERGENCES:
- Stage spec uses `?window=` but task spec 2.5.1 specifies `?from_ms=&to_ms=`
- Filename `eventColors.ts` in stage spec; task spec 2.5.3 names it `timelineColors.ts`
SUMMARY: Param shape and filename diverge from task spec.
```

### Red-team PASS / FLAG
```
RED_TEAM: PASS
SUMMARY: No blocking issues found.
```
```
RED_TEAM: FLAG
ISSUES:
- Stage assumes config.yaml exists but Stage 0 only creates config.json
- parsePagination() clamps to MAX_LIMIT=200; task spec needs default 2000 / max 10000
SUMMARY: Dependency mismatch and silent helper-default conflict.
```

### Arbiter SYNTHESIZE / ESCALATE
```
ARBITER: SYNTHESIZE
REASONING: ...
REVISED_SPEC:
# Stage 1a: Config Loader
...
```
```
ARBITER: ESCALATE
REASONING: This stage requires a REST API but the slice plan describes a CLI tool. Resolving this changes what the product does, not just how it's built.
SEVERITY: INTENT_CHANGE
```

## Concurrent Safety Rules

1. **Max workers**: default 2. Stages in `faithfulness-checking`, `red-teaming`, or `flagged` count toward this cap.
2. **No overlapping file writes**: dependency graph ensures stages touching the same files run sequentially.
3. **Supervisor is sole writer of `progress.json`**: workers, faithfulness reviewers, red-teamers, arbiters never read or write it.
4. **Workers write only to**: their assigned deliverable files + their own log file.
5. **Verifiers, faithfulness reviewers, red-teamers, arbiters are read-only**: they cannot create or modify any files. Arbiters return revised specs as text in their result; the supervisor writes the file.
6. **Log files are append-only**: one writer per log file (the assigned worker).
