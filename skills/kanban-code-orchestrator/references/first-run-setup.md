# First-Run Setup

仅当 `SKILL.md` 的首次配置检测发现缺项，或用户明确要求重新配置时读取本文。配置完成后，后续 `/kanban-code-orchestrator` 调用应跳过本文，由当前 TUI/Gateway chat 直接承担 Orchestrator。

## 目标状态

只创建并维护三个 Worker Profile：

```text
kanban-code-coder
kanban-code-tester
kanban-code-reviewer
```

不得创建 `kanban-code-orchestrator` Profile。当前调用 Skill 的 TUI/Gateway chat session 就是 Orchestrator。

## 1. Read-only discovery

先按本机 `--help` 核对语法，再检查：

```text
hermes --version
hermes profile list
hermes profile create --help
hermes config --help
hermes skills list
```

对三个目标 Profile 运行本机支持的 `profile show`、`config path`、`config check` 或 `doctor`。解析真实 Profile home；不硬编码 `~/.hermes`，不读取或显示 `.env` 值。

同时检查当前 Profile 是否具有 `kanban` toolset、实际 Kanban board/config 作用域、Gateway/Dispatcher 状态。

## 2. Collect decisions

集中询问尚未确定的选项：

1. 同名 Worker 已存在时，复用并补齐、备份后更新，还是明确确认后重建；默认不覆盖、不删除。
2. 新 Worker 创建空白 Profile 后手动配置(推荐创建空白profile)还是从当前/指定 Profile 继承模型与 API 配置（说明不推荐原因是极易导致Gateway冲突，用户如果不清楚Gateway配置情况则不推荐此方法）。
3. 三个 Worker 共用模型，还是分别选择 provider/model。
4. 认证使用本地 setup、已有环境变量、Profile `.env` 还是 OAuth。
5. 是否采用默认 `tester_retry_limit=5`、`reviewer_retry_limit=3`、Worker `max_retries=3`。
6. 哪个 Gateway 是唯一 Dispatcher owner；它只负责调度，不因此成为 workflow owner。
7. 是否允许创建一个可能产生模型费用的最小 smoke-test Task。

先给出不含秘密的变更摘要并获得用户确认。覆盖 SOUL、修改 config、停启 Gateway、删除/重建 Profile 均需分别授权。

## 3. Create or prepare Worker Profiles

按本机支持的语法执行。典型继承形式：

```text
hermes profile create <name> --clone --clone-from <source> --description "<role>"
```

典型手动形式：

```text
hermes profile create <name> --description "<role>"
hermes -p <name> setup
```

角色说明：

```text
kanban-code-coder: 软件开发工程师；实现需求并修复 Tester/Reviewer 问题。
kanban-code-tester: 软件测试工程师；独立测试并返回 QA_PASS 或 QA_FAIL。
kanban-code-reviewer: 高级代码审查工程师；QA 通过后返回 REVIEW_APPROVE 或 REVIEW_REJECT。
```

`--clone` 可能复制 Telegram、Discord、Slack 等平台凭据和启用状态。三个 Worker 不需要接收聊天消息；经用户确认后清除新 Worker 的 Gateway/platform 启用配置，避免 channel/token 冲突。

已有 Profile 只补齐用户授权的部分。重建前先建议导出备份并再次确认；失败时保留现场，不自动删除半成品。

## 4. Install Worker SOUL templates

映射：

```text
templates/souls/kanban-code-coder.md    → kanban-code-coder/SOUL.md
templates/souls/kanban-code-tester.md   → kanban-code-tester/SOUL.md
templates/souls/kanban-code-reviewer.md → kanban-code-reviewer/SOUL.md
```

目标 SOUL 非空且不同于模板时，先展示差异摘要并询问是否备份/覆盖。写入后重新读取，验证固定状态名、metadata 字段和权限边界完整。

不得修改当前 Orchestrator chat 所属 Profile 的 `SOUL.md`。

## 5. Configure capabilities

根据本机 config schema，优先使用 `config set`；仅在 CLI 不支持时精确 patch YAML。

- 三个 Worker 启用 `coding` toolset。
- 三个 Worker 不需要 `kanban_create` 能力；其 SOUL 只允许 show/complete/block 当前 Task 所需的 Kanban 生命周期工具。
- 当前 Profile 必须能够在当前 chat 中直接调用 `kanban_create`、`kanban_show`、`kanban_list` 等编排工具。若缺失：
  1. 说明将修改当前 Profile 的 `config.yaml`，并获得用户授权；
  2. 将 `kanban` 合并到现有 `toolsets`，不得覆盖其他条目或创建重复的 `toolsets` 键。典型结构如下：

     ```yaml
     toolsets:
       - kanban
     ```

  3. 修改后停止本次任务，要求用户退出并重启当前 session，以加载 Kanban toolset；新 session 必须重新执行 readiness 检测。
- 不创建或配置专用 Orchestrator Profile。
- 不修改 Worker 的永久 `terminal.cwd`。Workspace 由当前 chat 在每次 `kanban_create` 时显式传入。

## 6. Configure Kanban and Dispatcher

在实际承载 board/Dispatcher 的配置作用域确认：

```text
auto_decompose = false
auto_subscribe_on_create = true
恰好一个 dispatch_in_gateway owner
```

不要把 Dispatcher owner 当成 workflow owner。workflow owner 始终是调用本 Skill 并创建 Task 的当前 TUI/Gateway chat session。

本设计不使用 `kanban.orchestrator_profile`。若发现它仍指向旧的 `kanban-code-orchestrator` Profile，先报告；经用户授权后清除该陈旧引用。对仍指向旧 Profile 的 `default_assignee` 或其他路由配置同样处理，不猜测替代值。

## 7. Validate readiness

对三个 Worker 运行本机支持的只读 health/config 检查，只输出 provider、model、所需变量名和状态。确认：

```text
[ ] kanban-code-coder、kanban-code-tester、kanban-code-reviewer 均存在
[ ] 三个 SOUL 模板语义一致
[ ] 三个 Worker 的 model/provider/认证 ready
[ ] 三个 Worker 启用 coding toolset
[ ] Worker Gateway/platform 不会产生凭据冲突
[ ] Worker terminal.cwd 未绑定到单条 workflow
[ ] 当前 Profile 可调用 Kanban 编排工具；若本次刚启用，session 已重启并重新验证
[ ] auto_decompose = false
[ ] auto_subscribe_on_create = true
[ ] Dispatcher 恰好一个 owner
[ ] 没有工作流配置依赖 kanban-code-orchestrator Profile
```

任何必需项缺失时暂停，不创建业务 Task。

## 8. Optional smoke test

只有用户明确同意费用后才创建最小 Worker Task。必须由当前 TUI/Gateway chat 直接调用 `kanban_create`，不得使用 CLI。

验证：

```text
task creator = 当前 chat
subscribed = true
subscription target = 当前 chat session
delivery_mode = notify 或 notify+wake
```

`notify` 即为合格，不要求改成 `notify+wake`。如果只有被动通知，应明确说明：当前 session 可以监控事件，但 Agent 可能需要用户发消息后才获得下一次推理轮次。
