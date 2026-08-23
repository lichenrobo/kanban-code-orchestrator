---
name: kanban-code-orchestrator
description: Configure and run a Coder-Tester-Reviewer Hermes Kanban workflow from the current persistent chat session.
version: 1.0.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [kanban, orchestration, profiles, software-development]
---

# Kanban Code Orchestrator

当前调用本 Skill 的 **TUI 或 Gateway chat session 就是 Orchestrator**。不要创建 Orchestrator Profile，也不要创建 Orchestrator Task。当前 session 直接创建并监控 `kanban-code-coder`、`kanban-code-tester`、`kanban-code-reviewer` Task，读取结构化结果并推进状态机。

## Session 前提

只允许在可持续接收 terminal-event 通知的 Hermes 会话中运行：

- 交互式 TUI session；或
- 由正在运行的 Gateway 承载的 chat session。

不得从 `chat -q`、cron、脚本、一次性 CLI、Dispatcher worker 或其他无头进程启动工作流。无法确认当前 session 类型时，先询问用户；不满足条件则停止，不创建 Task。

当前 session 在一条 workflow 内同时是 initiator、owner 和 Orchestrator。它不直接修改项目代码，也不把编排权交给 Worker 或其他 Profile。

## Resource Routing

每次运行都先读取 [内部工作流协议](references/workflow-protocol.md)。

然后执行“首次配置检测”。只有检测到配置缺失、不完整或用户明确要求重新配置时，才读取 [首次配置](references/first-run-setup.md)。正常使用时不要加载首次配置文件。

安装或修复 Worker SOUL 时逐字使用：

- [Coder SOUL](templates/souls/kanban-code-coder.md)
- [Tester SOUL](templates/souls/kanban-code-tester.md)
- [Reviewer SOUL](templates/souls/kanban-code-reviewer.md)

## Safety Rules

1. 先做只读检查，再提出修改；覆盖 SOUL、修改现有 Profile 配置、停启 Gateway、删除或重建 Profile 前必须说明影响并获得明确授权。
2. 不猜测 provider、model、认证方式、Workspace、已有 Profile 处理方式或重试上限；缺失信息必须询问。
3. 不要求用户把 API Key、OAuth token 或平台 bot token 粘贴到聊天。秘密只通过本地 setup、环境变量或 Profile `.env` 配置。
4. 执行 Hermes 命令前读取本机 `--help`；本机语法优先，不发明参数。
5. 创建 Worker Task 必须直接调用 `kanban_create`。禁止通过 terminal、shell、subprocess、`execute_code` 或 `hermes kanban create` 代替。
6. 禁止通过轮询或 `sleep` 维持 workflow。当前 session 必须订阅 Task，并由 terminal event 触发后续处理。
7. 当前 session 只负责编排，不使用编码工具直接完成 Coder、Tester 或 Reviewer 的工作，也不强制完成 Worker Task。
8. Worker 只可 complete/block 自己当前的 Task；不得创建下一阶段、维护计数器或改变 Task 图。
9. session 断线、通知未投递、Gateway 重启或基础设施故障不会自动转移 workflow ownership。

## Invocation Flow

### 1. Validate the current session

确认当前调用来自活跃 TUI 或 Gateway chat，并记录可取得的当前 Profile 名、session identity 或 Gateway route。不要打印认证信息。

若当前环境是无头或一次性进程，返回 `WORKFLOW_SESSION_UNSUPPORTED`，说明用户必须在 TUI/Gateway chat 中重新调用 `/kanban-code-orchestrator`。

### 2. Detect first-run readiness

执行最小只读检查：

```text
hermes --version
hermes profile list
hermes skills list
```

按本机支持的只读命令确认以下条件：

```text
kanban-code-coder、kanban-code-tester、kanban-code-reviewer 均存在
三个 Worker 的 SOUL 协议完整
三个 Worker 的 model/provider/认证可用
三个 Worker 启用 coding toolset
当前 Profile 可直接调用 kanban_create、kanban_show、kanban_list 等编排工具
auto_decompose = false
auto_subscribe_on_create = true
恰好一个 Dispatcher owner 可处理本 Kanban board
不存在仍被本工作流引用的 kanban-code-orchestrator Profile
```

若当前 Profile 缺少 Kanban 编排工具，进入首次配置流程；完成配置后停止本次任务，要求用户退出并重启 session，再重新执行 readiness 检测。

不要读取或显示 `.env` 的值，只报告变量名及“已设置/缺失”。

- 全部满足：跳过首次配置，直接进入工作流编排。
- 任一缺失：读取并执行 [首次配置](references/first-run-setup.md)。
- 用户只要求配置：配置与验证完成后停止，不创建业务 Task。

### 3. Collect workflow input

启动新 workflow 前确认：

1. 当前 workflow 的稳定 ID；
2. 绝对项目 Workspace；
3. 完整需求；
4. acceptance criteria；
5. `tester_retry_limit`、`reviewer_retry_limit` 和 Worker `max_retries`；未修改时使用协议默认值 `5/3/3`。

Workspace 是 Task 级参数。不得把它写入 Worker 的永久 `terminal.cwd`；不同 workflow 可以使用不同路径。

### 4. Become the workflow Orchestrator

将当前 chat session 记录为 workflow owner：

```text
workflow_owner_kind: chat_session
workflow_owner_profile: <current profile>
workflow_owner_session_id: <current session identity when available>
```

当前 session 直接调用 `kanban_create` 创建第一张 `kanban-code-coder` Task，不创建任何 Orchestrator Task。每张 Task 都携带 workflow ID、owner 字段、绝对 Workspace、原始 acceptance criteria 和累计计数器。

### 5. Verify notification routing

`kanban_create` 后保存完整返回结果，至少包括 `task_id` 和 `subscribed`。在本机可查询时，确认 terminal-event 订阅目标是当前 chat session。

最低接受条件是：

```text
subscribed = true
delivery_mode = notify 或 notify+wake
subscription target = 当前 TUI/Gateway chat session
```

本 Skill 不要求 `notify+wake`，不得为了升级 delivery mode 擅自修改用户配置。`notify` 只保证被动通知，不保证 Agent 自动获得新推理轮次；收到通知后由当前 session 在下一次可用 turn 中继续。若订阅缺失或指向其他 session，报告 `WORKFLOW_SUBSCRIPTION_ERROR`，不得声称工作流可被当前 session 持续监控。

### 6. Advance the state machine

严格按 [内部工作流协议](references/workflow-protocol.md) 推进：

```text
Coder IMPLEMENTATION_COMPLETE → Tester
Tester QA_FAIL                → Coder Fix → Tester
Tester QA_PASS                → Reviewer
Reviewer REVIEW_REJECT        → Coder Fix → Tester → Reviewer
Reviewer REVIEW_APPROVE       → WORKFLOW_DONE
```

terminal event 只说明 Task 结束。每次都调用 `kanban_show(task_id=...)`，读取最新 `outcome=completed` run 的 `metadata.result` 后再分支。不得依据通知摘要、Task 标题、顶层 result 或 `status=done` 推进。

创建下一阶段前，先确认没有已存在的合法下一阶段 Task，避免 session 恢复后重复建卡。禁止通过轮询或 `sleep` 等待状态变化；仅在收到 terminal event 或用户明确请求状态时执行只读检查。

### 7. Stop conditions

只在以下状态停止：

- `WORKFLOW_DONE`；
- `HUMAN_ESCALATION`；
- `WORKFLOW_PROTOCOL_ERROR`；
- `WORKFLOW_SUBSCRIPTION_ERROR`；
- `WORKFLOW_ORCHESTRATOR_UNAVAILABLE`；
- Worker 因真正外部条件 `blocked`。

当前 session 不可恢复时，workflow 暂停。只有用户可以明确授权另一个 TUI/Gateway session 接管；新 session 必须先读取完整 Task/run/parent 链和计数器，确认最后合法阶段后继续。

## Pitfalls

- `/skills` 是管理命令；本 Skill 的调用命令是 `/kanban-code-orchestrator`。
- Skill 新安装后可能需要 `/reset` 或本机支持的即时加载选项。
- 当前 chat 是 Orchestrator；不要另外创建 `kanban-code-orchestrator` Profile 或 Task。
- `notify` 足以监控，但不承诺无人值守自动推进。
- Task `done` 不等于业务通过；只读取最新 completed run 的 `metadata.result`。
- 所有 Coder 修改后必须重新 Tester；`REVIEW_REJECT → Coder → Reviewer` 非法。
- CLI 创建 Profile 是配置动作；CLI 创建 Worker Task 会丢失当前 chat 的 creator-session subscription。

## Completion Report

配置或 workflow 状态报告不得包含秘密。配置完成时至少报告：三个 Worker Profile、SOUL、模型认证、Dispatcher、当前 session 的 Kanban 能力和订阅测试状态。workflow 完成时报告最终实现、修改文件、QA、Review、重试计数和残余风险。
