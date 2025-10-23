# 03. Git 工作流与开发协作规范

## 3.1. 分支策略 (简化 GitFlow)

| 分支名称 | 目的 | 合并规则 |
| :--- | :--- | :--- |
| `main` | **生产环境**。永远保持稳定。 | **只允许**通过 `develop` 或 `hotfix/*` 分支的 **Pull Request** 合并。 |
| `develop` | **最新开发版本**。所有完成的功能都会先合并到这里。 | **只允许**通过 `feature/*` 或 `release/*` 分支的 **Pull Request** 合并。 |
| `feature/<功能名>` | **功能开发分支**。从 `develop` 拉取，用于开发单一功能。 | 完成后，向 `develop` 发起 **Pull Request**。 |
| `hotfix/<问题名>` | **紧急 Bug 修复**。直接从 `main` 拉取。 | 完成后，需合并回 `main` 和 `develop`。 |

## 3.2. 开发人员工作流程 (Issue 到合并)

每个开发任务都必须遵循以下三阶段流程：

### Phase I: 任务准备与规划

1.  **创建/选择 Issue：** 在 GitHub Projects 中领取或创建新的 Issue。
2.  **创建分支：** 从 `develop` 分支创建新的 `feature/<功能名>` 分支。
3.  **启动 AI 规划 (Phase 1)：**
    * 向 AI 智能体提交任务，要求它根据 **AGENTS.md** 启动规划。
    * 提示词示例：`请根据 Issue #X 的要求，并严格参考 'docs/01-Architecture'，生成任务规划 plan.md。`
4.  **人工审核：** 仔细审核 AI 产出的 `plan.md`，确认步骤、角色和依赖的文档，并回复 AI 确认执行。

### Phase II: 编码与原子化提交

1.  **AI 角色驱动执行：** 允许 AI 按照 `plan.md` 中定义的角色（Frontend/Backend Developer）进行编码。
2.  **强制引用：** AI 在编码过程中，必须在其内部报告中引用所依据的文档位置（例如：`根据 docs/02-Coding-Standards.md 第 12 行...`）。
3.  **原子化提交：** 开发者（或 AI）必须遵循 **Conventional Commits** 规范，将代码变更拆分成逻辑上独立的**原子化提交**。
    * *示例：* `feat(db): add user schema` → `feat(api): implement user register endpoint` → `test(api): add unit tests for register`。

### Phase III: 代码审查与交付

1.  **Pull Request (PR)：** 任务完成后，向 `develop` 分支发起 PR。
    * PR 描述必须包含 **AI 生成的 Summary 报告**，以及测试验证清单。
2.  **GitHub Actions (CI/CD)：** CI/Actions 自动运行，执行单元测试、代码格式检查。
3.  **QA 验证 (AI 角色)：** 如果配置了 AI，则触发 **QA Engineer** 智能体生成测试报告或建议。
4.  **人工审查：** 至少需要 **1 位组员批准**（需通过分支保护）。重点检查：
    * **功能完整性**
    * **代码规范性** (符合 `docs/02-Coding-Standards.md`)
    * **Git 提交历史** (是否清晰、原子化)
5.  **合并：** PR 批准且所有检查通过后，使用 **Squash and Merge (压缩合并)** 策略合并到 `develop`。

---
**提示：** 请在本地或 IDE 中配置 AI 工具，使其能够读取并遵循 `AGENTS.md` 的指令。