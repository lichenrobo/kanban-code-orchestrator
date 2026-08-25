# 面向 Hermes Agent 的 Kanban Code Orchestrator

[English](./README.md) | **中文版**

**一个通过 Kanban 编排可靠多 Agent 软件开发工作流的 Hermes Agent Skill：Coder → Tester → Reviewer。**

Kanban Code Orchestrator 将一个持久运行的 Hermes chat 转变为事件驱动 AI 编程工作流的 owner。它负责协调三个专业 Worker Profile、校验结构化结果、在 QA 失败或代码审查拒绝时将任务退回 Coder，并且只有在独立测试和代码审查均通过后才结束工作流。

[安装](#安装) · [快速开始](#快速开始) · [工作原理](#工作原理) · [工作流规则](#工作流规则) · [文档](#文档)

> [!IMPORTANT]
> 本 Skill 只能在 Hermes 的交互式 TUI session，或由正在运行的 Gateway 承载的 chat session 中运行。当前活跃 chat 是工作流 Orchestrator，并且必须能够持续接收 terminal-event 通知。不要从 `chat -q`、cron、脚本、一次性 CLI 命令或 Dispatcher worker 中启动。

## 为什么使用 Kanban Code Orchestrator？

AI 编程 Agent 可以快速实现代码变更，但可靠交付还需要独立验证、明确交接、受控重试和清晰的完成条件。本 Skill 提供这些控制能力，同时不创建单独的 Orchestrator Profile，也不会错误地将 Task 完成视为代码已经通过 QA。

核心能力：

- **多 Agent 编程工作流：**专用 Coder、Tester 和 Reviewer Profile 具有独立的职责与权限。
- **Hermes Kanban 编排：**当前持久 chat 创建 Task、拥有工作流、接收 terminal event 并推进状态机。
- **独立软件测试：**Coder 的每一次修改都必须经过 Tester，包括 QA 修复和 Review 修复。
- **强制代码审查：**只有收到 `REVIEW_APPROVE`，工作流才能进入 `WORKFLOW_DONE`。
- **结构化 Agent 交接：**分支决策使用最新 completed run 的 `metadata.result`，而不是 Task 标题、摘要或看板顶层状态。
- **受控重试循环：**`QA_FAIL` 和 `REVIEW_REJECT` 会将工作退回 Coder，并分别使用可配置的重试上限。
- **事件驱动执行：**通过 Task 订阅替代轮询和阻塞式 `sleep` 循环。
- **可恢复工作流状态：**Task body 保留 Workspace、acceptance criteria、owner identity、parent chain 和重试计数器。
- **跨平台 Skill 包：**Skill metadata 支持 Linux、macOS 和 Windows。

## 工作原理

当前 TUI 或 Gateway chat 是唯一的 Orchestrator。它为三个固定的 Hermes Worker Profile 创建 Task：

```text
当前 TUI/Gateway chat（工作流 owner 和 Orchestrator）
                         │
                         ▼
               kanban-code-coder
                         │ IMPLEMENTATION_COMPLETE
                         ▼
               kanban-code-tester
                  │              │
               QA_FAIL        QA_PASS
                  │              │
                  └──► Coder     ▼
                        修复  kanban-code-reviewer
                                │             │
                         REVIEW_REJECT  REVIEW_APPROVE
                                │             │
                                └──► Coder    ▼
                                      修复  WORKFLOW_DONE
```

本 Skill 只创建以下 Worker Profile：

```text
kanban-code-coder
kanban-code-tester
kanban-code-reviewer
```

它**不会**创建 `kanban-code-orchestrator` Profile 或 Orchestrator Task。当前 chat 直接拥有编排权，而每个 Worker 只能处理被分配的实现、测试或审查 Task。

## 工作流规则

工作流遵循严格的状态机：

| 当前阶段 | 结构化结果 | 下一步操作 |
| --- | --- | --- |
| Coder | `IMPLEMENTATION_COMPLETE` | 创建 Tester Task |
| Tester | `QA_FAIL` | 创建 Coder QA Fix Task，然后重新测试 |
| Tester | `QA_PASS` | 创建 Reviewer Task |
| Reviewer | `REVIEW_REJECT` | 创建 Coder Review Fix Task，然后重新测试和审查 |
| Reviewer | `REVIEW_APPROVE` | 报告 `WORKFLOW_DONE` |

重要不变量：

- 每个 Worker Task 都由 owner chat 通过 `kanban_create` 创建。
- 每个 Task 都显式接收项目的绝对 Workspace 和原始 acceptance criteria。
- Worker 只能 complete 或 block 自己当前的 Task，不能创建下一阶段。
- Task 状态 `done` 不是业务批准信号。Orchestrator 必须读取最新 completed run 的 `metadata.result`。
- Coder 的每次修改都必须返回 Tester。
- Review 被拒绝后始终执行 Coder → Tester → Reviewer，不能跳过 QA。
- 业务重试计数器与 Worker 基础设施重试上限相互独立。

Task contract、结果 schema、订阅、恢复、失败处理和终态的完整说明，请参阅[工作流协议](./skills/kanban-code-orchestrator/references/workflow-protocol.md)。

## 运行要求

运行开发工作流前，你需要：

- 支持 Skills、Profiles、Kanban 和 Gateway/Dispatcher 的 [Hermes Agent](https://github.com/NousResearch/hermes-agent)；
- 一个交互式 TUI session 或持久运行的 Gateway chat；
- 为每个 Worker Profile 配置 model/provider 和认证；
- 为三个 Worker 启用 `coding` toolset；
- 让当前 Orchestrator chat 可以使用 `kanban` toolset；
- 设置 `auto_decompose = false` 和 `auto_subscribe_on_create = true`；
- 相关 Kanban board 只能有一个 Dispatcher owner。

首次调用会检查这些前提条件，并且只在配置缺失时加载首次配置指南。

## 安装

### 从 GitHub 安装

```bash
hermes skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

也可以在 Hermes chat 中安装：

```text
/skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

### 作为 Skill Tap 安装

```bash
hermes skills tap add lichenrobo/kanban-code-orchestrator
hermes skills install lichenrobo/kanban-code-orchestrator/kanban-code-orchestrator
```

### 本地安装

将完整目录复制到：

```text
$HERMES_HOME/skills/kanban-code-orchestrator/
```

先运行 `hermes config path`，确认当前 Profile 的真实配置根目录。不要只复制 `SKILL.md`；本 Skill 还需要首次配置指南、工作流协议和 Worker SOUL 模板。

验证安装：

```bash
hermes skills list
```

列表中应包含 `kanban-code-orchestrator`。如果当前 session 没有检测到新安装的 Skill，请使用当前 Hermes 版本支持的即时加载方式，或执行 `/reset`，然后从 TUI 或 Gateway chat 再次调用本 Skill。

## 快速开始

在持久运行的 Hermes TUI 或 Gateway chat 中调用：

```text
/kanban-code-orchestrator
```

也可以直接附带项目需求：

```text
/kanban-code-orchestrator 在 C:\projects\example 中实现登录 API。验收条件：...
```

为了获得最佳结果，请提供：

1. 项目的绝对 Workspace；
2. 完整的实现需求；
3. 可衡量的 acceptance criteria；
4. 可选的 Tester、Reviewer 和基础设施重试上限。

`/skills` 用于管理已安装的 Skill，`/kanban-code-orchestrator` 用于运行本工作流。

## 首次配置

首次使用时，本 Skill 会先执行只读 readiness 检查，再提出配置变更。如果配置不完整，它会引导你完成：

- 复用、更新或明确重建同名 Worker Profile；
- 继承或分别配置 model 和 provider；
- 选择本地 setup、环境变量、Profile `.env` 或 OAuth 认证；
- 使用默认或自定义重试上限；
- 选择唯一的 Dispatcher owner；
- 可选执行一个可能产生模型 API 费用的最小 smoke test。

API Key、OAuth token 和平台 bot token 不应粘贴进 chat。秘密信息只保存在本地 setup、环境变量或 Profile `.env` 文件中；本 Skill 只报告必需的值是否已经配置。

克隆 Profile 时，Hermes 也可能复制 Gateway 或平台设置。首次配置流程会说明这个风险，并且在清理可能复用同一 bot token 的 Worker channel 配置前请求授权。

请阅读完整的[首次配置指南](./skills/kanban-code-orchestrator/references/first-run-setup.md)。

## 通知与继续工作流

支持的 delivery mode：

```text
delivery_mode = notify
delivery_mode = notify+wake
```

`notify` 是有效模式，可以被动投递 terminal event，但它不一定会自动触发下一次 Agent 推理。需要时，请在同一个 owner session 中继续：

```text
/kanban-code-orchestrator continue <workflow_id>
```

因此，本项目将工作流描述为事件驱动并且可持久运行，但不会声称 `notify` 模式可以完全无人值守。

## 项目结构

```text
skills/kanban-code-orchestrator/
├── SKILL.md
├── references/
│   ├── first-run-setup.md
│   └── workflow-protocol.md
└── templates/
    └── souls/
        ├── kanban-code-coder.md
        ├── kanban-code-reviewer.md
        └── kanban-code-tester.md
```

- [`SKILL.md`](./skills/kanban-code-orchestrator/SKILL.md) 定义 session 验证、readiness 检查、编排和停止条件。
- [`workflow-protocol.md`](./skills/kanban-code-orchestrator/references/workflow-protocol.md) 定义状态机、Task contract、结构化结果、重试、订阅和恢复。
- [`first-run-setup.md`](./skills/kanban-code-orchestrator/references/first-run-setup.md) 只在需要配置或修复时加载。
- [`templates/souls/`](./skills/kanban-code-orchestrator/templates/souls/) 包含 Coder、Tester、Reviewer 的角色和权限模板。

## 适用场景

Kanban Code Orchestrator 适合有以下需求的团队和开发者：

- 在 Hermes Agent 中建立可重复的 AI 辅助软件开发生命周期；
- 将代码生成、软件测试和代码审查 Agent 相互分离；
- 为自主或半自主编程设置明确的 QA 和 Review 门禁；
- 使用结构化的多 Agent 交接，而不是自由格式的状态消息；
- 为 Bug Fix 和 Review Fix 循环设置重试上限；
- 为长时间运行的编程工作流保留可恢复的 Kanban Task 历史。

## 安全与运行保障

- 不要提交真实 `.env` 文件、API Key、Token、Profile session、memory 或 Kanban 数据库。
- 不会自动删除已有 Profile；破坏性重新配置需要明确确认，并且应该提前备份。
- Smoke test 可能消耗付费模型 API 额度，必须获得用户授权。
- 本 Skill 不修改当前 Orchestrator Profile 的 `SOUL.md`。
- Session 断开、Gateway 重启、通知失败和 Worker 基础设施失败不会自动转移工作流 ownership。

## 文档

- [Skill 入口](./skills/kanban-code-orchestrator/SKILL.md)
- [Hermes Kanban 工作流协议](./skills/kanban-code-orchestrator/references/workflow-protocol.md)
- [首次运行 Worker Profile 配置](./skills/kanban-code-orchestrator/references/first-run-setup.md)
- [Coder SOUL 模板](./skills/kanban-code-orchestrator/templates/souls/kanban-code-coder.md)
- [Tester SOUL 模板](./skills/kanban-code-orchestrator/templates/souls/kanban-code-tester.md)
- [Reviewer SOUL 模板](./skills/kanban-code-orchestrator/templates/souls/kanban-code-reviewer.md)

Hermes 官方参考资料：

- [Hermes Skills System](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/skills.md)
- [Hermes Profiles](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/profiles.md)
- [Hermes Kanban](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/kanban.md)

## 许可证

本项目采用 [MIT License](./LICENSE)。
