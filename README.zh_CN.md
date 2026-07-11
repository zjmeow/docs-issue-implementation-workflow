# 文档到 Issue 实现工作流

[English](README.md) | 简体中文

这是一个 Codex 插件，打包了五个可组合的 skill，用于执行一套经过审查、以本地文件为中心的开发工作流：

1. 对照仓库术语和已有决策质询方案；
2. 将明确后的方案转换为可直接实现的本地 issue；
3. 由人工审核并提交规划产物；
4. 使用相互隔离的 TDD agent 和独立 reviewer，按顺序实现 AFK issue。

插件刻意不提供一键执行的包装 skill。规划和实现之间的人工审核与提交是必须保留的工作流边界。

## 包含的 skill

| Skill | 职责 |
| --- | --- |
| `grill-with-docs` | 对照代码、`CONTEXT.md` 和 ADR 质询方案；明确领域术语，并在决策形成时更新文档。 |
| `to-issues` | 在 `docs/issues/` 下创建编号的 AFK/HITL 垂直切片，并通过一个全新、上下文隔离的 readiness reviewer 审核文档。 |
| `orchestrate-issue-implementation` | 强制要求已提交的 READY issue 和干净工作树；按顺序执行 issue、独立审查、逐 issue 提交，并完成最终批次审查。 |
| `tdd` | 通过 RED → GREEN → 重构，每次实现一个可观察行为。 |
| `review-issue-implementation` | 以只读方式执行 issue、修复、closure 和批次合并门禁，并提供验收证据与工作树变更检查。 |

## 工作流

### 1. 质询需求

调用 `$grill-with-docs`。逐个与用户解决问题；只有满足 glossary 或 ADR 条件时，才让它更新领域文档。

### 2. 生成经过审查的本地 issue

在同一对话中调用 `$to-issues`。它会探索仓库、起草编号的垂直切片、把每个 issue 分类为 AFK 或 HITL，并委派一个全新的 implementation-readiness review。

本地 issue 文档标记为 `READY` 后停止。不要自动暂存、提交或开始实现。

### 3. 保留人工规划门禁

用户审核所有规划变更，包括 `CONTEXT.md`、ADR 和 `docs/issues/*.md`，然后提交或以其他方式处理这些变更。开始实现前，`git status --short` 必须为空，并且 READY issue 文档必须存在于 `HEAD` 中。

### 4. 实现已批准的范围

调用 `to-issues` 输出的精确命令，例如：

```text
Use $orchestrate-issue-implementation to implement docs/issues/topic.md issues 1-3 in order.
```

主 agent 始终只担任协调者。它委派代码和测试变更、按顺序执行 issue，并且只有在用户另行要求时才 push 或创建 pull request。

## Agent 拓扑

### 规划阶段

- 主 agent 以交互方式运行 `grill-with-docs`。
- `to-issues` 使用 `fork_turns="none"` 启动一个全新的 readiness reviewer，只向它提供仓库、已提交文档、输出路径、完整草稿和 review contract。
- 用户审核并提交规划产物，然后才开始实现。

### 实现阶段

对于每个 AFK issue，orchestrator 会：

1. 使用 `fork_turns="none"` 启动一个全新的 TDD implementer；
2. 要求使用 `$tdd`，提供 RED→GREEN 证据、相关验证结果以及完整的文件/hunk ownership manifest；
3. 使用相同的原始 review contract，依次运行全新的 Reviewer A 和 Reviewer B，两者均使用 `fork_turns="none"`；
4. 确保两个 reviewer 看不到对方的报告；
5. 将 findings 的并集交回同一个 implementer，并且只在各 reviewer 自己的累计复审中复用它；
6. 如果发生过修复循环，再增加一个全新的 closure reviewer；
7. 每个 issue 获得全部批准后，创建一个带有 `Issue-Source` 和 `Issue` trailers 的提交。

完成 issue 范围后，orchestrator 会运行批次验证，然后依次启动全新的 Batch Reviewer A 和 Batch Reviewer B。不同 issue 和 reviewer 不会并发修改共享工作树。Agent 配置不会硬编码模型名称、模型参数、用户特定路径、固定端口或缓存调优。

## 安装

将这个 Git 仓库添加为 Codex marketplace，然后安装插件：

```bash
codex plugin marketplace add zjmeow/docs-issue-implementation-workflow
codex plugin add docs-issue-implementation-workflow@docs-issue-implementation-workflow
```

安装后新建一个 Codex 任务，以加载这五个 skill。

也可以从本地 clone 安装：

```bash
git clone https://github.com/zjmeow/docs-issue-implementation-workflow.git
codex plugin marketplace add ./docs-issue-implementation-workflow
codex plugin add docs-issue-implementation-workflow@docs-issue-implementation-workflow
```

## 许可证

MIT
