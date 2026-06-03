---
name: conductor-lite
disable-model-invocation: true
argument-hint: <plan.md> [--resume] [--stage=X] [--skip=X] [--max-workers=N] [--dry-run] [--no-codemap] [--strict]
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task
---

# Multi-Agent Build Conductor (Lite)

Lighter variant of `/conductor` for slices where exhaustive per-stage red-teaming is overkill. Same plan parsing, dispatch loop, worker, and verifier — only the audit layer changes. Most slices in normal use don't need the full audit pipeline.

## When to use this vs. /conductor

| Slice character | Pick |
|---|---|
| Greenfield additions, isolated modules, low cross-coupling | `/conductor-lite` |
| Slice + task specs are tight and well-aligned | `/conductor-lite` |
| Refactor-heavy, cross-cutting changes | `/conductor-lite --strict` (or `/conductor`) |
| High-stakes work where silent correctness bugs are expensive | `/conductor` |

When in doubt, run `/conductor-lite` and trust the auto-escalation: the haiku tier-1 check escalates to a full sonnet red-team whenever it spots drift, and the arbiter still fires when sonnet flags blocking issues.

## What's different from /conductor

| Layer | `/conductor` | `/conductor-lite` |
|---|---|---|
| Per-stage audit | Sonnet red-team on every stage | **Haiku faithfulness check** on every stage; sonnet red-team only when haiku flags `DIVERGENT` |
| Arbiter | 3 branches: SYNTHESIZE / PROCEED / ESCALATE; **full plan inlined** | 2 branches: SYNTHESIZE / ESCALATE; **plan path passed**, arbiter reads on demand |
| Worker / verifier | Identical |
| Stage extraction / code map / dispatch | Identical |
| Resume protocol | Adds reset for `faithfulness-checking` status |

Why these changes:
- Across 55 historical stages, sonnet red-team flagged only ~9% — the rest was overhead. Haiku tier-1 catches textual divergences (param names, filenames, deliverable shape) for ~30K tokens; sonnet tier-2 fires on the ~10% that need deeper investigation (helper internals, type-shape mismatches).
- Arbiter PROCEED branch never fired in user history; collapsing to SYNTHESIZE-or-ESCALATE removes dead code.
- Inlining the full plan added ~13K opus tokens per arbiter call but the arbiter rarely needed it. Passing the path lets it pull the plan only when scope/intent verification is actually required.

## Argument Parsing

Parse `$ARGUMENTS` for:
- **Plan path** (required, first positional): path to a markdown implementation plan
- `--resume`: resume from saved state
- `--stage=X`: run only stage X (and dependencies if not complete)
- `--skip=X`: skip stage X (comma-separated for multiple)
- `--max-workers=N`: max concurrent workers (default: 2)
- `--dry-run`: parse + show stage graph, do not execute
- `--no-codemap`: skip code map operations
- `--strict`: skip the haiku tier-1 audit and run sonnet red-team on every stage (mirrors `/conductor` audit behavior). Use for refactor-heavy slices.

If no arguments provided:
```
Usage: /conductor-lite <plan.md> [--resume] [--stage=X] [--skip=X] [--max-workers=N] [--dry-run] [--no-codemap] [--strict]
```

## Initialization

### 1. Check for existing state

Look for `.claude/conductor/progress.json` (lite shares state directories with `/conductor` so you can switch between them).

- **Absent** → fresh run
- **Present + `--resume`** → resume; reset stale workers (no log activity >5 min) to `pending`; reset any stage stuck in `faithfulness-checking`, `red-teaming`, or `flagged` to `pending`; re-run any stage in `verifying`
- **Present + no flag** → ask the user whether to resume or start fresh

### 2. Fresh run: parse the plan

Read the plan file. Extract stages using the strategy in `~/.claude/skills/conductor/references/stage-extraction.md` (shared with full conductor — extraction logic is identical).

#### Code map (unless `--no-codemap`)

Same as full conductor:
1. Determine project root (directory containing the plan, or working directory).
2. Run `$CODEMAP_CMD <project_path>` once.
3. For each stage, run `$CODEMAP_CMD <project_path> --select "<stage description>" --json` to populate the "Existing Context" section in the stage spec.
4. If code map fails, log a warning and continue without it.

#### Stage specs

Write each stage to `.claude/conductor/stages/{id}.md` per the format in `references/protocols.md`. Create `.claude/conductor/progress.json` (schema in `references/protocols.md` — adds `faithfulness-checking` to the status enum). Create `.claude/conductor/logs/`.

### 3. Show stage graph & get approval

Display the stage table. If `--dry-run`: show + stop without writing `progress.json`. Otherwise ask for approval before proceeding.

## Dispatch Loop

**CRITICAL: Re-read `progress.json` before every decision.** Never rely on conversation memory. This is the compaction-resilience guarantee.

### Finding ready stages

A stage is READY when:
- `status` is `pending`
- All `dependencies` have status `complete`
- It is not in the `--skip` list

### Audit pipeline

Each READY stage flows through this pipeline before a worker is spawned. Status transitions are recorded in `progress.json` so the audit layer survives compaction.

#### Tier 1: Haiku faithfulness check (skipped if `--strict`)

1. Set status to `faithfulness-checking`
2. Spawn a faithfulness reviewer via Task:
   - `subagent_type`: `"general-purpose"`
   - `model`: `"haiku"`
   - `max_turns`: `8`
   - Prompt: Faithfulness Check Prompt Template from `references/protocols.md`
3. Process the result:
   - **FAITHFULNESS: PASS** → set status to `running`, proceed to **Spawn Worker**
   - **FAITHFULNESS: DIVERGENT** → store `divergences` in the stage's `red_team_issues` field as starter context, fall through to Tier 2

The faithfulness reviewer compares the stage spec to the authoritative task spec (referenced from the stage spec itself) and flags textual divergences only. It does NOT read helper files or schemas — that's Tier 2's job.

#### Tier 2: Sonnet red-team (when haiku flags DIVERGENT, or always when `--strict`)

1. Set status to `red-teaming`
2. Spawn a red-team reviewer via Task:
   - `subagent_type`: `"general-purpose"`
   - `model`: `"sonnet"`
   - `max_turns`: `12`
   - Prompt: Red Team Prompt Template from `references/protocols.md` — runs **fresh** (does NOT receive haiku's findings as starter context). Anchoring testing showed independent review catches more issues at marginal extra cost.
3. Process the result:
   - **RED_TEAM: PASS** → clear `red_team_issues`, set status to `running`, proceed to **Spawn Worker**
   - **RED_TEAM: FLAG** → store issues in `red_team_issues`, set status to `flagged`, escalate to **Arbiter**

#### Arbiter Resolution

When a stage is `flagged`:

1. Spawn an arbiter via Task:
   - `subagent_type`: `"general-purpose"`
   - `model`: `"opus"`
   - `max_turns`: `15`
   - Prompt: Arbiter Prompt Template from `references/protocols.md` — provides the stage spec, the RT issues, and the **path** to the slice plan (NOT the inlined contents). Arbiter reads the plan on demand if any RT issue suggests scope or intent shift.

2. Process the result:
   - **ARBITER: SYNTHESIZE** → write the revised spec to `.claude/conductor/stages/{id}.md`, clear `red_team_issues`, reset status to `pending` so the stage re-enters the audit pipeline with the revised spec. Log: `[Conductor-Lite] Stage {id} flagged → arbiter synthesized → re-queued`.
   - **ARBITER: ESCALATE** → surface to the user:
     ```
     [Conductor-Lite] ESCALATION — Stage {id}: {title}
     Red team issues:
     - {issue 1}
     Arbiter assessment: {arbiter's reasoning}
     Severity: {NO_SYNTHESIS | INTENT_CHANGE}
     Action needed: (p)roceed anyway, (r)evise the stage spec, or (s)kip this stage?
     ```
     - `p` → set status to `running`
     - `r` → keep `flagged`; after user edits the spec file, reset to `pending`
     - `s` → set status to `skipped`
   - While waiting on user input for an escalated stage, continue dispatching other independent stages.

The faithfulness check, red team review, and arbiter resolution all count toward the `max_workers` concurrency cap (a stage in `faithfulness-checking`, `red-teaming`, or `flagged` occupies one slot).

### Spawn Worker

For each stage that reached status `running`:

1. Read the stage spec from `.claude/conductor/stages/{id}.md`
2. Gather context from completed dependencies (files created, notes)
3. Update `progress.json`: record `started_at`
4. Spawn a `build-worker` via Task:
   - `subagent_type`: `"general-purpose"`
   - `max_turns`: `60`
   - Prompt: Worker Prompt Template from `references/protocols.md`

### Process Worker Results

When the worker Task returns:

1. Read the worker's log file at `.claude/conductor/logs/{id}.log`
2. Parse the worker's structured result
3. **Success**:
   - Update `progress.json`: extract `files_created`, `files_modified`, `notes`
   - Set status to `verifying`
   - Spawn a `build-verifier` via Task: `subagent_type: "general-purpose"`, `model: "haiku"`, `max_turns: 20` (Verifier Prompt Template in `references/protocols.md`)
4. **Failure**:
   - Read error details
   - Increment `retry_count`
   - If `retry_count < 3`: reset status to `pending` (re-dispatched with retry context — this re-enters the audit pipeline; haiku will likely PASS the same spec a second time, so the audit cost on retry is just one haiku run)
   - If `retry_count >= 3`: set status to `fatal`, record error

### Process Verifier Results

1. **VERIFICATION PASS**:
   - Set status to `complete`, record `completed_at`
   - **Incremental code map update** (unless `--no-codemap`): run `$CODEMAP_CMD <project_path> --update-files file1 file2 ...` with all created/modified files. Log warning on failure; do not block.
   - Check for newly unblocked dependent stages.
2. **VERIFICATION FAIL**:
   - CRITICAL issues → treat as worker failure (increment retry_count, re-dispatch)
   - WARNING only → mark `complete` with warnings in `notes`

### Fatal stages

Mark all transitive dependents as `blocked`. Report the failure. Continue executing independent branches.

## Status Display

After each transition:

```
[Conductor-Lite] Stage 1a → complete (42s)

Stage | Title                        | Status                | Time
------|------------------------------|----------------------|------
0     | Setup                        | complete              | 1m12s
1a    | Core Module                  | complete              | 42s
1b    | Secondary Module             | running               | ...
1c    | Integration                  | faithfulness-checking | ...
1d    | Wiring                       | pending               | -
```

## Completion

```
[Conductor-Lite] Build complete!

Stages: 14 total, 12 complete, 0 failed, 2 skipped
Audit summary: 11 haiku-PASS, 3 sonnet-escalations, 1 arbiter-synthesize, 0 escalations
Time: 18m 22s
Files created: 28
Files modified: 4

Next steps:
- Review created files
- Run full test suite
- Check stage logs in .claude/conductor/logs/
```

The audit summary line is unique to `/conductor-lite` — it tells you whether the lite audit was sufficient for this slice, which informs whether to use lite vs full next time.

## Auto-Chaining

Same as `/conductor`. After processing each stage (complete, fatal, or retry), increment `stages_processed` (starts at 0). When `stages_processed >= 8` AND incomplete stages remain:

1. Read `chain_depth` from `progress.json` (default 0)
2. If `chain_depth >= 3`: stop and report with resume command
3. Otherwise spawn a continuation conductor-lite via Task: `subagent_type: "general-purpose"`, `max_turns: 200`, prompt below
4. Increment `chain_depth` before spawning
5. After continuation returns, read `progress.json` and report final state

### Continuation Prompt

```
You are a CONTINUATION CONDUCTOR-LITE. A previous conductor-lite hit its stage processing limit. You have a fresh context window.

## State
- Progress File: {absolute path to progress.json}
- Project Directory: {absolute path}
- Plan File: {absolute path to plan.md}
- Stage Specs: {absolute path to .claude/conductor/stages/}
- Logs: {absolute path to .claude/conductor/logs/}
- Strict mode: {true | false}

## How to Continue

1. Read progress.json — your single source of truth
2. Read references/protocols.md at ~/.claude/skills/conductor-lite/references/protocols.md for schemas and prompt templates
3. Set stages_processed = 0
4. Resume the dispatch loop (audit pipeline → worker → verifier per the lite skill)
5. When stages_processed >= 8 and stages remain: update progress.json and stop (let the parent chain if allowed)
6. When all stages complete: set completed_at, report success

Re-read progress.json before every decision. Never rely on conversation memory.
```

## Error Handling

- **Worker crash** (Task returns error): treat as failure, retry
- **Faithfulness/red-team/arbiter agent crash**: reset stage status to `pending`; re-enters the audit pipeline next dispatch loop iteration
- **File conflict** (two workers writing same file): should not happen if dependencies are correct. If detected, halt both and alert user.
- **User interrupt**: state is in `progress.json`, resume with `--resume`
- **Compaction**: re-read `progress.json` before every decision

## Resume Protocol

On `--resume`:
1. Read `progress.json`
2. Any stage in `running` with no log activity for >5 min → reset to `pending`
3. Any stage in `verifying` → re-run verification
4. Any stage in `faithfulness-checking` → reset to `pending` (haiku reviewer was interrupted)
5. Any stage in `red-teaming` → reset to `pending` (sonnet reviewer was interrupted)
6. Any stage in `flagged` → re-run arbiter resolution
7. Continue dispatch loop from current state
