# kanban-code-orchestrator

> [!IMPORTANT]
> 必须在 Hermes 的**交互式 TUI session** 或由正在运行的 **Gateway 承载的 chat session** 中调用本 Skill。当前 chat session 本身就是 workflow Orchestrator，并负责创建 Task、接收通知、读取结果和推进流程。不要从 `chat -q`、cron、脚本、一次性 CLI 或 Dispatcher worker 中启动。

一个由当前 Hermes chat 编排的多 Profile 软件开发 Skill：

```text
Current TUI/Gateway chat (Orchestrator)
                  │
                  ▼
        kanban-code-coder
                  │
                  ▼
        kanban-code-tester
                  │
                  ▼
       kanban-code-reviewer
```

本设计只创建三个 Worker Profile，不创建 `kanban-code-orchestrator` Profile，也不创建 Orchestrator Task。

## How it works

第一次调用时，Skill 会检查三个 Worker、SOUL、模型认证、Kanban toolset、Dispatcher 和订阅配置。发现缺项时才加载首次配置流程并询问用户选择。

以后调用时，若配置已就绪，Skill 会跳过配置，由当前 chat 直接承担 Orchestrator：

1. 收集 Workspace、需求和 acceptance criteria；
2. 创建 `kanban-code-coder` Task；
3. 接收 terminal-event 通知并读取结构化结果；
4. 按 Coder → Tester → Reviewer 状态机推进；
5. 在 QA/Review 失败时创建对应 Fix Task；
6. Review 通过后报告 `WORKFLOW_DONE`。

## Skill layout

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

- [`SKILL.md`](./skills/kanban-code-orchestrator/SKILL.md)：运行入口、session 前提和首次配置检测。
- [`first-run-setup.md`](./skills/kanban-code-orchestrator/references/first-run-setup.md)：仅在配置缺失时加载。
- [`workflow-protocol.md`](./skills/kanban-code-orchestrator/references/workflow-protocol.md)：状态机、Task、结果、订阅和恢复协议。
- [`templates/souls/`](./skills/kanban-code-orchestrator/templates/souls/)：三个 Worker 的 SOUL 模板。

## Install

从 GitHub 安装：

```bash
hermes skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

或在 Hermes chat 中安装：

```text
/skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

作为 Skill Tap：

```bash
hermes skills tap add lichenrobo/kanban-code-orchestrator
hermes skills install lichenrobo/kanban-code-orchestrator/kanban-code-orchestrator
```

本地安装时复制完整目录：

```text
$HERMES_HOME/skills/kanban-code-orchestrator/
```

先运行 `hermes config path` 确认当前 Profile 的真实配置根目录。不能只复制 `SKILL.md`，否则首次配置、协议和 SOUL 模板不可用。

## Invoke

在持续运行的 TUI/Gateway chat 中输入：

```text
/kanban-code-orchestrator
```

也可以直接附带需求：

```text
/kanban-code-orchestrator 在 C:\projects\example 中实现登录 API，验收条件是……
```

`/skills` 是 Skill 管理命令；本 Skill 的调用命令是 `/kanban-code-orchestrator`。

## First use

首次配置只创建：

```text
kanban-code-coder
kanban-code-tester
kanban-code-reviewer
```

Skill 会询问：

- 已有同名 Profile 如何处理；
- Worker 继承当前/指定 Profile 的模型与 API 配置，还是手动配置；
- 三个 Worker 共用模型还是分别配置；
- API 认证方式；
- 业务重试与 Worker 基础设施重试上限；
- 唯一 Dispatcher owner；
- 是否允许执行可能产生模型费用的 smoke test。

API Key、OAuth token 和平台 bot token 不应粘贴进聊天。Skill 会让用户在本地 setup、环境变量或 Profile `.env` 中完成秘密配置，只检查“已设置/缺失”。

三个 Worker 不需要 Gateway channel。克隆 Profile 时会先说明风险，并在获得授权后清除 Worker 的 Gateway/platform 启用配置，避免复制同一 bot token 导致冲突。

## Session ownership

当前 chat session 在 workflow 内同时是 initiator、owner 和 Orchestrator。它直接调用 `kanban_create`，不能通过 `hermes kanban create` 或其他 CLI fallback 创建 Worker Task。

每张 Task 携带当前 workflow 的 owner、Workspace、acceptance criteria 和重试计数。当前 session 不直接修改项目代码；Coder、Tester、Reviewer 也不能创建下一阶段或接管编排。

session 断线或 Gateway 重启不会自动转移 ownership。只有用户可以授权新的 TUI/Gateway session 接管；接管前必须读取完整 Task/run/parent 链并确认最后合法阶段。

## Notification mode

本 Skill 接受：

```text
delivery_mode = notify
delivery_mode = notify+wake
```

不要求 `notify+wake`。`notify` 足以让当前 chat 收到被动终态通知，但不保证 Agent 自动获得新推理轮次；用户可能需要在同一 session 中输入：

```text
/kanban-code-orchestrator continue <workflow_id>
```

因此，`notify` 模式可以监控工作流，但不应被描述为完全无人值守自动推进。

## Fixed workflow rules

- 当前 chat 是唯一 Orchestrator；没有 Orchestrator Profile/Task。
- Worker Profile 固定为 `kanban-code-coder`、`kanban-code-tester`、`kanban-code-reviewer`。
- 每张 Worker/Fix Task 只能由当前 owner chat 直接调用 `kanban_create` 创建。
- 每张 Task 显式使用当前 workflow 的绝对 Workspace；不修改 Worker 永久 `terminal.cwd`。
- Worker 只能 complete/block 自己当前的 Task。
- Task `done` 不等于业务通过，只读取最新 completed run 的 `metadata.result`。
- `QA_FAIL` 必须返回 Coder。
- 所有 Coder 修改后必须重新 Tester。
- `REVIEW_REJECT` 后固定执行 Coder → Tester → Reviewer。
- 只有 `REVIEW_APPROVE` 才进入 `WORKFLOW_DONE`。

完整字段和状态转换见 [内部工作流协议](./skills/kanban-code-orchestrator/references/workflow-protocol.md)。

## Verify installation

```bash
hermes skills list
```

列表中应出现：

```text
kanban-code-orchestrator
```

如果当前 session 尚未看到新安装的 Skill，按本机支持方式即时加载，或执行 `/reset` 后重试。重置后必须仍从 TUI/Gateway chat 调用。

## Security

- 不提交真实 `.env`、API Key、Token、Profile sessions、memories 或 Kanban 数据库。
- 不自动删除现有 Profile；重建前必须备份并再次确认。
- smoke test 可能产生模型 API 费用，执行前必须征得用户同意。
- Skill 不修改当前 Orchestrator Profile 的 `SOUL.md`。

## Official references

- [Hermes Skills System](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/skills.md)
- [Hermes Profiles](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/profiles.md)
- [Hermes Kanban](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/kanban.md)
