# codex-model-handoff

[English README](README.md)

`codex-model-handoff` 是一个 Codex skill，用于在规划/审查模型和执行模型之间进行显式、基于文件的任务交接。

它适合这样的工作流：一个模型负责任务规划、架构决策和代码审查，另一个模型负责范围明确的实现、局部修复或批量编辑。这个 skill 会把任务状态写入项目本地的 `docs/handoff/`，让切换模型后的下一轮工作可以从本地文件恢复上下文，而不是依赖原始对话历史。

## 触发方式

这个 skill 只应该在显式调用时启用：

```text
/handoff
```

或：

```text
Use codex-model-handoff ...
```

支持的阶段：

- `init`
- `plan`
- `execute`
- `capture-diff`
- `review`
- `fix`
- `complete`
- `status`

示例：

```text
Use codex-model-handoff plan
```

## 会创建什么

启用后，skill 会使用项目本地的交接文件：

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

它也可以向 `AGENTS.md` 添加持久化的模型交接规则。

## 安装

把 skill 目录复制到你的 Codex skills 目录中：

```text
codex-model-handoff/
  SKILL.md
```

然后在 Codex 中调用：

```text
Use codex-model-handoff status
```

如果你的 Codex 环境支持 slash prompt，可以使用 `/handoff` 作为显式工作流命令。如果不支持，请使用上面的文本调用方式。

## 隐私说明

这个 skill 会把交接状态、执行日志、审查报告和 Git diff 证据写入当前项目的 `docs/handoff/`。

在提交或发布任何使用过这个 skill 的项目之前，请先审查这些生成文件。它们可能包含本地路径、命令输出、diff 或任务细节。

不要提交密钥、API key、凭据、认证文件、私有日志或只应保留在本地的测试输出。

## 许可证

MIT
