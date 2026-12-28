---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你通过 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你已经：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题；
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）；
- 从筛选议题开始，在 Plan 模式中确定方案、在 Autopilot 模式中实现，并在 Interactive 模式中审查；
- 使用自定义说明引导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查；
- 添加 Playwright Model Context Protocol（MCP）服务器，在真实浏览器中探索筛选功能；
- 创建并选择质量保证（QA）自定义智能体，评估需求、覆盖范围、技能结果和浏览器证据；
- 审查完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR；
- 探索管理上下文、模型、共享和可选云委派的斜杠命令。

## 交付的更改

工作坊包含两个 PR 阶段，每个都从已更新的 `main` 分支创建独立分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：**实现筛选功能、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置并加入相关测试。

从规划筛选功能到创建 PR，你一直使用同一对话和分支。为简化工作坊，这些更改被合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、在浏览器中亲自检查，以及通过 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 汇总这些结果，并在 PR 创建前审查需求和测试覆盖范围。

新增测试应解决实际覆盖缺口；如果 QA 检查后认为不需要增加测试，也可能是合理结果。授权合并前，请审查代码和证据；更改后应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义技能、创建 QA 配置并设置 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需要进行调整。说明设定标准，技能描述可重复任务，自定义智能体定义专用角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑方案，使用 **Interactive** 对聚焦更改保持掌控，使用 **Autopilot** 处理范围明确的任务。常规编辑可选择更快的模型；复杂工作则可选择能力更强的模型。

上下文仍与基础设施同样重要。清楚说明要构建*什么*、*为什么*构建以及*如何*构建，会显著影响输出。

## 继续探索

你已掌握核心工作流。还可以了解一些其他 CLI 功能：

- `/review`：请代码审查智能体分析更改；
- `/rubber-duck`：讨论问题并获取另一种观点；
- `/fleet`：并行协调彼此独立的子任务；
- `/worktree`：隔离另一项任务；
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

熟练使用工具的最佳方式就是持续练习！可以用它编写生产代码、兴趣项目，或实现酝酿已久的小应用。与团队分享经验并向他人学习，同时继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，还可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
