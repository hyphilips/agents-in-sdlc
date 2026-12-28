---
title: "第 8 课 - 创建并合并功能 PR"
description: "共同审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都已保存在同一分支上。现在将它们一起审查并创建拉取请求。上一个星级评分 PR 是由你手动合并的；这次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 实际上，通常会将功能、说明更新、技能更新和 QA 智能体拆成几个 PR。为简化工作坊，这些筛选和质量工作都保留在一个对话和分支中，并通过此 PR 一起提交。

本课将：

- 了解 Agent Merge 及其如何自动化 PR 合并流程；
- 检查完整的功能更改和验证证据；
- 创建筛选功能 PR；
- 审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能工作流中，你使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动处理剩余 PR 工作，同时由开发人员掌握合并授权权。

## 了解 Agent Merge

**Agent Merge** 会自动处理合并拉取请求所需的剩余工作。启用后，Copilot 会解决阻止 PR 合并的问题，例如修复失败的持续集成（CI）检查、回应审查意见，以及在需要时变基；之后，如果存储库允许，还会启用 GitHub 自动合并。

之前一直由你手动选择 **Merge pull request**。Agent Merge 可以代为处理这一步。启用前仍需先审查工作并确认已准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部完成，现在一起审查、创建 PR，并让 Agent Merge 处理其余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建新的 PR。
5. 输入 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控 PR 的持续集成流程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示了类似“PR #14 was squash-merged successfully”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限限制。如果流程受阻，请查看报告的原因，并在存储库允许时手动完成审查后的合并。

## 总结与后续步骤

你已自动化开发流程中的多个部分，包括生成、测试和验证代码，以及处理拉取请求。你已经：

- 了解了 Agent Merge 及其如何自动化合并流程；
- 检查了完整的功能更改和验证证据；
- 创建了筛选功能 PR；
- 审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，了解上下文、模型、共享和可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
