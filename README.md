# codex-model-handoff

[中文说明](README.zh-CN.md)

`codex-model-handoff` is a Codex skill for explicit, file-based handoff workflows between planning/review models and execution models.

The skill is designed for workflows where one model handles planning, architecture decisions, and review, while another model handles bounded implementation. It keeps task state in local project files under `docs/handoff/` so the next model can recover context without relying on chat history.

## Activation

This skill should only be used when explicitly invoked:

```text
/handoff
```

or:

```text
Use codex-model-handoff ...
```

Supported stages:

- `init`
- `plan`
- `execute`
- `capture-diff`
- `review`
- `fix`
- `complete`
- `status`

Example:

```text
Use codex-model-handoff plan
```

## What It Creates

When activated, the skill uses project-local handoff files:

```text
docs/handoff/handoff_state.md
docs/handoff/implementation_plan.md
docs/handoff/execution_log.md
docs/handoff/review_report.md
docs/handoff/decision_log.md
docs/handoff/git_status.txt
docs/handoff/diff_stat.txt
docs/handoff/current.diff
```

It can also add persistent model handoff rules to `AGENTS.md`.

## Installation

Copy the skill directory into your Codex skills directory:

```text
codex-model-handoff/
  SKILL.md
```

Then invoke it in Codex with:

```text
Use codex-model-handoff status
```

If your Codex environment supports slash prompts, `/handoff` can be used as the explicit workflow command. If not, use the text invocation form above.

## Privacy Notes

This skill writes handoff state, execution logs, review reports, and Git diff evidence into the local project under `docs/handoff/`.

Before committing or publishing a project that used this skill, review those generated files. They may contain local file paths, command output, diffs, or task details from your working environment.

Do not commit secrets, API keys, credentials, auth files, private logs, or local-only test output.

## License

MIT
