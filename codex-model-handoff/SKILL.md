---
name: codex-model-handoff
description: Explicit file-based handoff mode for Codex workflows that switch between GPT and DeepSeek through CCSwitch. Use this skill only when the user explicitly invokes `/handoff` or says `Use codex-model-handoff`; do not activate it for ordinary coding questions, small edits, explanations, or implicit continuity needs. It manages `docs/handoff/` as the source of truth for planning, execution, review, fixes, completion, status, and Git diff evidence.
---

# Codex Model Handoff

This skill implements an explicit collaborative model handoff mode for Codex projects where GPT and DeepSeek are used through CCSwitch. It solves context continuity problems by writing task state into local project files instead of relying on Codex conversation history.

## Activation Rule

Use this workflow only when the user explicitly invokes one of these forms:

- `/handoff`
- `/handoff init`
- `/handoff plan`
- `/handoff execute`
- `/handoff capture-diff`
- `/handoff review`
- `/handoff fix`
- `/handoff complete`
- `/handoff status`
- `Use codex-model-handoff ...`

If the user asks a normal coding question, requests a small edit, asks for an explanation, or mentions handoff concepts without explicitly invoking `/handoff` or `Use codex-model-handoff`, do not create or update handoff files and do not enforce this workflow.

In Chinese notes this may be described as "协作模式", but the actual command remains `/handoff`. Do not create or suggest Chinese slash command aliases such as `/协作` or `/交接`.

## Core Files

Use `docs/handoff/` under the project root as the source of truth. Create it when needed.

Required files:

- `AGENTS.md`
- `docs/handoff/handoff_state.md`
- `docs/handoff/implementation_plan.md`
- `docs/handoff/execution_log.md`
- `docs/handoff/review_report.md`
- `docs/handoff/decision_log.md`
- `docs/handoff/git_status.txt`
- `docs/handoff/diff_stat.txt`
- `docs/handoff/current.diff`

Keep `handoff_state.md` compact. Put detailed plans, execution records, review details, decisions, and Git evidence in the dedicated files.

## Stage Preflight

For every handoff stage except `status`:

1. Treat the current working directory as the project root unless the user explicitly names another root.
2. Create `docs/handoff/` if it is missing.
3. Create any missing required handoff files before doing stage-specific work.
4. Preserve unrelated existing content in `AGENTS.md` and handoff files unless the current stage explicitly updates that file.

For `status`, do not create or modify files. If required handoff files are missing, report that as the current blocker and recommend `/handoff init`.

## Roles

- GPT is responsible for planning, architecture decisions, and review.
- DeepSeek is responsible for bounded execution, local fixes, and batch edits.
- After switching providers, do not rely on Codex conversation history.
- Always recover task context from `docs/handoff/handoff_state.md`.
- Git diff and test results are stronger evidence than model self-reports.

## Stage Selection

When activated, first determine the intended stage from the user's message.

Supported stages:

1. `init`
2. `plan`
3. `execute`
4. `capture-diff`
5. `review`
6. `fix`
7. `complete`
8. `status`

If the user invokes `/handoff` without a stage:

1. Read `docs/handoff/handoff_state.md` if it exists.
2. Infer the current stage and recommend the next action.
3. If no handoff state exists, initialize the workflow.

Do not automatically enter `execute`, `fix`, `review`, or `complete` from an inferred stage if `handoff_state.md` is missing required fields, has a blocker, or conflicts with the plan. In that case, report the status and the minimal next action instead.

## Output Behavior

After every handoff-related action, report only:

- Files created or updated
- Current stage
- Next action
- Blockers, if any

Do not paste long file contents or full diffs into chat unless the user explicitly asks.

## Stage 1: Init

When invoked with `init`:

1. Create `docs/handoff/` if missing.
2. Create any missing required handoff files.
3. Create or update `AGENTS.md` with persistent model handoff rules.
4. Do not modify source code.

`AGENTS.md` should include these persistent rules, preserving unrelated existing instructions:

- GPT is responsible for planning, architecture decisions, and review.
- DeepSeek is responsible for bounded execution, local fixes, and batch edits.
- Do not rely on Codex conversation history after switching providers.
- Always recover task context from `docs/handoff/handoff_state.md`.
- Plans must be saved to `docs/handoff/implementation_plan.md`.
- Execution records must be saved to `docs/handoff/execution_log.md`.
- Reviews must be saved to `docs/handoff/review_report.md`.
- Do not modify files outside the implementation plan unless explicitly approved.
- Do not perform unrelated refactors.
- Git diff and test results are stronger evidence than model self-reports.

Initialize `handoff_state.md` with:

- Current stage
- Current task
- Current owner
- Source-of-truth files
- Next action
- Allowed files
- Forbidden changes
- Blocking issues
- Last updated time

## Stage 2: Plan

When invoked with `plan`:

1. Run the non-status preflight.
2. Do not modify source code.
3. Inspect the project structure.
4. Understand the task goal from the user's request and existing handoff state.
5. Identify relevant files.
6. Identify files that must not be modified.
7. Produce a detailed implementation plan.
8. Save it to `docs/handoff/implementation_plan.md`.
9. Update `docs/handoff/handoff_state.md`.

`implementation_plan.md` must include:

- Goal
- Background
- Relevant files
- Planned changes
- Forbidden changes
- Execution steps
- Acceptance criteria
- Risks
- Instructions for the execution model

If the goal is unclear, stop after updating `handoff_state.md` with a blocker and ask the user for the missing task definition.

## Stage 3: Execute

When invoked with `execute`:

1. Run the non-status preflight.
2. Read `docs/handoff/handoff_state.md`.
3. Read `docs/handoff/implementation_plan.md`.
4. Execute only the planned changes.
5. Do not expand scope.
6. Do not modify files outside the implementation plan.
7. Do not perform unrelated refactors.
8. Do not change public interfaces unless the plan explicitly allows it.
9. If the plan is unclear, stop and update `handoff_state.md` with the blocker instead of guessing.

After execution:

1. Update `docs/handoff/execution_log.md`.
2. Update `docs/handoff/handoff_state.md`.
3. Automatically run Stage 4.

## Stage 4: Capture Diff

When invoked with `capture-diff`, or after any `execute` or `fix` stage, run the non-status preflight and capture Git evidence from the project root when possible.

First check whether the project root is inside a Git work tree, for example with:

```bash
git rev-parse --is-inside-work-tree
```

If the project is inside a Git repository, run:

```bash
git status --short > docs/handoff/git_status.txt
git diff --stat > docs/handoff/diff_stat.txt
git diff > docs/handoff/current.diff
```

`git diff` does not include untracked files. If `git_status.txt` contains `??` entries, keep those entries visible in `git_status.txt`, add a short "Untracked files require direct review" note to `diff_stat.txt`, and make the review stage read those untracked files directly from the worktree before reaching a verdict.

If the diff is large, still save the full diff to `docs/handoff/current.diff`. Do not paste the full diff into chat unless the user explicitly asks.

If the project is not inside a Git repository:

1. Write a clear note to `docs/handoff/git_status.txt`.
2. Update `docs/handoff/handoff_state.md` with a warning or blocker.
3. Tell the user that Git diff capture was skipped because the project is not inside a Git repository.
4. Keep `docs/handoff/diff_stat.txt` and `docs/handoff/current.diff` present, with brief notes if useful.

## Stage 5: Review

When invoked with `review`, read:

- `docs/handoff/handoff_state.md`
- `docs/handoff/implementation_plan.md`
- `docs/handoff/execution_log.md`
- `docs/handoff/git_status.txt`
- `docs/handoff/diff_stat.txt`
- `docs/handoff/current.diff`

Review the actual diff, not just the execution log.

If `git_status.txt` lists untracked files with `??`, read those files directly from the worktree as part of the review because `current.diff` will not contain their contents. If an untracked file is too large or binary, record that limitation in `review_report.md` and treat verification as incomplete unless another artifact covers it.

Check:

- Whether the original goal was completed.
- Whether the implementation follows the plan.
- Whether any unplanned files were modified.
- Whether public interfaces were broken.
- Whether hidden bugs or edge cases were introduced.
- Whether verification is sufficient.
- Whether unnecessary changes or refactors were made.

Save the result to `docs/handoff/review_report.md`.

`review_report.md` must include:

- Review inputs
- Overall verdict: Accept / Needs Fix / Reject
- Plan compliance
- Problems found
- Minimal fix instructions
- Tests or verification still needed
- Final notes

The review should not rewrite all code. It should provide minimal fix instructions only.

## Stage 6: Fix

When invoked with `fix`:

1. Run the non-status preflight.
2. Read `docs/handoff/review_report.md`.
3. Read `docs/handoff/implementation_plan.md`.
4. Read `docs/handoff/current.diff`.
5. Check the review verdict before editing.
6. Apply only the minimal fixes requested in the review report.
7. Do not expand scope.

Only edit files during `fix` when `review_report.md` has verdict `Needs Fix` or `Reject` and includes concrete minimal fix instructions. If the verdict is `Accept`, or if the fix instructions are missing or ambiguous, do not edit source files; update `handoff_state.md` with the no-op or blocker instead.

After fixing:

1. Update `docs/handoff/execution_log.md`.
2. Update `docs/handoff/handoff_state.md`.
3. Automatically run Stage 4 to regenerate:
   - `docs/handoff/git_status.txt`
   - `docs/handoff/diff_stat.txt`
   - `docs/handoff/current.diff`

## Stage 7: Complete

When invoked with `complete`:

1. Mark `docs/handoff/handoff_state.md` as Done.
2. Summarize the completed task briefly.
3. Recommend a Git commit.
4. Do not automatically commit unless explicitly asked.

## Stage 8: Status

When invoked with `status`:

1. Read `docs/handoff/handoff_state.md`.
2. Summarize the current stage, current task, owner, blockers, and next action.
3. Do not modify code.

## Decision Log

Use `docs/handoff/decision_log.md` for durable architecture or workflow decisions that future model sessions need. Keep entries concise and dated.

## Slash Command Support

If the current Codex environment clearly supports custom slash prompt files, create a reusable prompt command for `/handoff` that invokes this skill. If no supported command directory or convention is present, do not fail. The workflow must still work through explicit text invocation:

```text
Use codex-model-handoff ...
```
