---
title: "练习 5：迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在整个练习中，你与 GitHub Copilot 协作完成了多项改善用户体验和添加功能的任务：为代码添加文档、为设计团队构建可供迭代的相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。现在查看代码更改，并在需要时向 Copilot 提供反馈，进一步完善结果。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。现在先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提供的建议，然后再邀请团队其他成员参与审查。

## GitHub Copilot 云智能体的安全机制

由于 Copilot 云智能体会在后台无人监督地执行任务，因此设有安全限制：

- Copilot 只能读取存储库，并且只能写入它使用的分支。
- 云智能体在 GitHub Actions 中运行，并在独立、临时的环境中工作。
- GitHub Actions 工作流必须经过人工批准后才能运行。
- [默认会限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个 PR，也就是为代码添加文档的 PR。你将使用 GitHub.com 上的标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器调用。你可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 查看拉取请求列表。
3. 打开标题类似 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会有 **[WIP]** 标记。此时请等待 Copilot 完成工作，这可能需要几分钟。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增的 TSDoc 文档注释和其他文档。具体更改可能会不同。

   查看更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自练习 2 开始时查看的自定义说明文件。

6. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会显示在 PR 的检查部分并开始运行。正常情况下，针对这个单一 Astro 应用的项目检查应该都会通过。完成检查可能需要几分钟。

## 请求 GitHub Copilot 修改

你不必只能单向使用 Copilot。你可以像提及团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。它会读取评论并启动新会话来处理请求。由于结果具有非确定性，无法给出固定的提示词。可以要求 Copilot：

- 在每个代码文件顶部添加简短说明文件用途的注释头；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建 README，介绍 Astro 应用的结构。

1. 在评论中使用 **@copilot** 提出文档更改请求。可以使用上述建议，也可以提出其他希望在代码库中看到的文档改进。
2. 选择 **View Session**，观察 Copilot 如何启动新会话并应用更改。选择 **Back to pull request** 可返回 PR。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

3. Copilot 完成更改后，PR 中应会出现新的提交。
4. 选择 **Files changed** 选项卡，审查更改。

可以继续迭代，直到满意为止。之后，可将 PR 从草稿转换为准备审查状态，再合并到主分支。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来返回 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流。
7. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流会显示在 PR 的检查部分并开始运行。正常情况下，针对这个单一 Astro 应用的项目检查应该都会通过。完成检查可能需要几分钟。
9. **可选：**你也可以在 Codespace 中切换到该分支，手动测试相关游戏功能。打开 Codespace 终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能！与之前一样，你可以通过迭代向云智能体提出更新请求。例如，可以要求它调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住：分配此任务时，你还没有更新自定义说明）。只需在 **Conversation** 选项卡中添加评论，Copilot 就会启动新会话处理请求。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 在任务控制中心要求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会有 **[WIP]** 标记。此时请等待 Copilot 完成，可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 检查实现，尤其留意：
   - 用于切换模式的 UI 组件；
   - 使用本地存储保存用户偏好的方式；
   - 高对比度和浅色模式对应的 CSS 或样式更改；
   - 无障碍属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查完毕并确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会显示在 PR 的检查部分并开始运行。正常情况下，针对这个单一 Astro 应用的项目检查应该都会通过。完成检查可能需要几分钟。
10. **可选：**你也可以在 Codespace 中切换到该分支，手动测试无障碍功能。打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换，并确认设置在重新加载页面后仍然保留。

无障碍自定义智能体帮助 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍问题或改进机会，可以像处理前面 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习——继续委派工作

云智能体最适合处理真实待办事项，让你可以转而处理其他工作。可以在自己的存储库中创建更多议题并分配给 Copilot，逐步养成这种工作方式。例如：

- 在游戏详情页创建支持者意向表单；
- 在游戏列表页实现分页；
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。本系列课程中，你已经：

- **查看存储库自带的自定义说明文件**，以便了解它们之后如何影响云智能体的输出；
- **将议题分配给 Copilot 云智能体**，观察它设置环境、制定计划并异步执行任务；
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换；
- **使用 Copilot 智能体页面作为任务控制中心**，监控并引导无障碍会话；
- **审查并迭代云智能体创建的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾与后续步骤

云智能体学习路径已完成。若要继续探索，其他学习路径可以补充本次练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)**——在终端中交付两项经过审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体委派。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体；
- 为其他领域创建自定义智能体；
- 为其他技术栈配置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
