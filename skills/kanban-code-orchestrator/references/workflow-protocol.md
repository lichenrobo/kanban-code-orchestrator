# Hermes Kanban Code Workflow Protocol

本文定义当前 TUI/Gateway chat session 与三个 Worker Profile 之间的运行协议。配置流程见 [`first-run-setup.md`](first-run-setup.md)，Skill 入口见 [`SKILL.md`](../SKILL.md)。

## 1. Architecture

当前调用 `/kanban-code-orchestrator` 的持久 chat session 直接充当 Orchestrator：

```text
Current TUI/Gateway chat session (Orchestrator)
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

本设计没有 `kanban-code-orchestrator` Profile，也没有 Orchestrator Task。当前 session 直接创建当前阶段唯一需要的 Worker Task，接收 terminal-event 通知，读取结构化结果并决定下一阶段。

Hermes Kanban 不是声明式 Pipeline 引擎。不得一次性预建 Coder、Tester、Reviewer 三张 Task，也不得把 `done` 当成业务通过。

## 2. Session and role boundaries

| Actor | Responsibilities | Forbidden |
| --- | --- | --- |
| Current chat session | 接收需求、创建 Worker Task、监控终态、读取结果、维护计数器、决定下一阶段 | 直接修改项目代码、代替 Worker 执行实现/测试/审查、强制完成 Worker Task |
| `kanban-code-coder` | 初始实现、QA 修复、Review 修复、开发者验证 | 宣布 QA/Review 结论、完成他人 Task、创建下一阶段 |
| `kanban-code-tester` | 独立测试并报告可复现缺陷 | 修复生产代码后自行通过、完成他人 Task、创建下一阶段 |
| `kanban-code-reviewer` | QA 通过后的最终工程审查 | 修复生产代码后自行批准、完成他人 Task、创建下一阶段 |

Worker 的详细规则：

- [`templates/souls/kanban-code-coder.md`](../templates/souls/kanban-code-coder.md)
- [`templates/souls/kanban-code-tester.md`](../templates/souls/kanban-code-tester.md)
- [`templates/souls/kanban-code-reviewer.md`](../templates/souls/kanban-code-reviewer.md)

## 3. Workflow ownership

每条 workflow 保存：

```text
workflow_id: <stable id>
workflow_owner_kind: chat_session
workflow_owner_profile: <current profile>
workflow_owner_session_id: <session identity when available>
```

规则：

1. 当前 session 从创建第一张 Coder Task 起拥有该 workflow 的 mutation authority。
2. 只有 owner session 可以创建 Coder、Tester、Reviewer、QA Fix、Review Fix Task，维护计数器、选择分支或改变 parent 链。
3. Worker 只能 complete/block 自己当前被分配的 Task；不得创建、重试、重新分配、链接或完成其他 Task。
4. Dispatcher 只负责认领和启动 Worker，不是 workflow owner，也不能替代当前 session 选择业务分支。
5. session 断线、Gateway 重启、terminal event 未投递、`gave_up`、`crashed` 或 `timed_out` 都不是 ownership transfer event。
6. owner session 暂时不可用时，workflow 暂停并报告 `WORKFLOW_ORCHESTRATOR_UNAVAILABLE`。
7. 只有用户可明确授权新的 TUI/Gateway session 接管。新 session 必须先重建完整状态并确认不存在已创建的下一阶段 Task。

Skill 只在当前 session 中生效，不修改当前 Profile 的 `SOUL.md`，也不安装永久 ownership guard。

## 4. State machine

```text
START
  │
  ▼
CODER
  │ IMPLEMENTATION_COMPLETE
  ▼
TESTER ── QA_FAIL ─────────────► CODER FIX ─► TESTER
  │
  │ QA_PASS
  ▼
REVIEWER ── REVIEW_REJECT ─────► CODER FIX ─► TESTER ─► REVIEWER
  │
  │ REVIEW_APPROVE
  ▼
DONE
```

状态转换：

| Current stage | `run.metadata.result` | Action |
| --- | --- | --- |
| Coder | `IMPLEMENTATION_COMPLETE` | 创建 Tester Task |
| Tester | `QA_FAIL` | `tester_retry += 1`；未超限则创建 QA Fix Coder Task |
| Tester | `QA_PASS` | 创建 Reviewer Task |
| Reviewer | `REVIEW_REJECT` | `reviewer_retry += 1`；未超限则创建 Review Fix Coder Task，之后必须重新 Tester |
| Reviewer | `REVIEW_APPROVE` | 报告 `WORKFLOW_DONE` |

唯一合法业务状态：

```text
Coder:     IMPLEMENTATION_COMPLETE
Tester:    QA_PASS | QA_FAIL
Reviewer:  REVIEW_APPROVE | REVIEW_REJECT
```

未知或缺失状态不得推进。

## 5. Retry model

默认业务上限：

```text
TESTER_RETRY_LIMIT = 5
REVIEWER_RETRY_LIMIT = 3
```

- `tester_retry` 从 `0` 开始，只在 `QA_FAIL` 时加一；`QA_PASS` 不增加也不清零。
- `reviewer_retry` 从 `0` 开始，只在 `REVIEW_REJECT` 时加一；后续 `QA_PASS` 不清零。
- `tester_retry <= tester_retry_limit` 时可以创建 QA Fix；超过后报告 `HUMAN_ESCALATION`。
- `reviewer_retry <= reviewer_retry_limit` 时可以创建 Review Fix；超过后报告 `HUMAN_ESCALATION`。

Worker `max_retries` 默认 `3`，只用于 spawn failure、crash、API 运行异常或 protocol failure 等基础设施熔断，不替代业务计数器。

## 6. Task creation contract

所有 Worker Task 必须：

1. 由 owner chat session 直接调用 `kanban_create` 创建；不得使用 CLI 或 shell fallback。
2. 显式使用当前 workflow 的绝对 Workspace；同一 workflow 内保持一致。
3. 尽可能把直接上游 completed Task 设为 `parent`。
4. 在 body 中保留原始需求、acceptance criteria、workflow/owner 字段和累计计数器。
5. 设置用户确认的 Worker `max_retries`。
6. 创建后保存完整返回结果，尤其是 `task_id` 和 `subscribed`。

不得为单条 workflow 修改 Worker 的永久 `terminal.cwd`。

每张 Task body 至少携带：

```text
workflow_id: login-api-001
workflow_owner_kind: chat_session
workflow_owner_profile: <current profile>
workflow_owner_session_id: <when available>
workspace: dir:/workspace/myproject

tester_retry: 0
tester_retry_limit: 5
reviewer_retry: 0
reviewer_retry_limit: 3
```

### Initial Coder Task

```text
assignee: kanban-code-coder
workspace: dir:/workspace/myproject
max_retries: 3
task_type: INITIAL_IMPLEMENTATION
```

Body 包含完整需求和 acceptance criteria，并要求 `metadata.result = IMPLEMENTATION_COMPLETE`。

### Tester Task

仅当最新 completed Coder run 的 `metadata.result` 严格等于 `IMPLEMENTATION_COMPLETE` 时创建：

```text
assignee: kanban-code-tester
parent: <CODER_TASK_ID>
workspace: dir:/workspace/myproject
max_retries: 3
```

要求 Tester 读取 Parent Task Results、Coder metadata 和原始 acceptance criteria，返回 `QA_PASS` 或 `QA_FAIL`。

### QA Fix Coder Task

收到 `QA_FAIL` 后先增加 `tester_retry`。未超限时创建：

```text
assignee: kanban-code-coder
parent: <FAILED_TESTER_TASK_ID>
workspace: dir:/workspace/myproject
max_retries: 3
task_type: QA_FIX
```

要求修复全部有效缺陷、不得删除或弱化有效测试、执行开发者验证并返回 `IMPLEMENTATION_COMPLETE`。之后必须重新 Tester。

### Reviewer Task

仅当最新 completed Tester run 的 `metadata.result` 严格等于 `QA_PASS` 时创建：

```text
assignee: kanban-code-reviewer
parent: <PASSED_TESTER_TASK_ID>
workspace: dir:/workspace/myproject
max_retries: 3
```

要求检查正确性、架构、安全、错误处理、可维护性、兼容性和测试充分性，返回 `REVIEW_APPROVE` 或 `REVIEW_REJECT`。

### Review Fix Coder Task

收到 `REVIEW_REJECT` 后先增加 `reviewer_retry`。未超限时创建：

```text
assignee: kanban-code-coder
parent: <REVIEWER_TASK_ID>
workspace: dir:/workspace/myproject
max_retries: 3
task_type: REVIEW_FIX
```

Body 包含全部 Reviewer findings 和 required corrections。Coder 完成后固定进入 Tester；不得直接返回 Reviewer。

## 7. Worker result contracts

Worker 成功执行其职责后必须调用 `kanban_complete`。自然语言声明不能代替工具调用；顶层 `result` 与 `metadata.result` 必须一致。

### Coder

```json
{
  "result": "IMPLEMENTATION_COMPLETE",
  "task_type": "INITIAL_IMPLEMENTATION | QA_FIX | REVIEW_FIX",
  "changed_files": [],
  "verification": [],
  "retry_notes": "...",
  "residual_risk": []
}
```

Summary 以 `IMPLEMENTATION_COMPLETE：` 开头。

### Tester QA_PASS

```json
{
  "result": "QA_PASS",
  "tests_executed": [],
  "tests_passed": 0,
  "tests_failed": 0,
  "important_scenarios_covered": [],
  "remaining_risks": []
}
```

### Tester QA_FAIL

代码缺陷是正常业务结果，仍调用 `kanban_complete`，不得 block：

```json
{
  "result": "QA_FAIL",
  "tests_executed": [],
  "tests_passed": 0,
  "tests_failed": 0,
  "failing_tests": [],
  "reproduction_steps": [],
  "expected_result": "...",
  "actual_result": "...",
  "relevant_logs": [],
  "suspected_location": [],
  "severity": "..."
}
```

### Reviewer REVIEW_APPROVE

```json
{
  "result": "REVIEW_APPROVE",
  "findings": [],
  "reviewed_files": [],
  "qa_evidence_checked": [],
  "residual_risk": []
}
```

### Reviewer REVIEW_REJECT

Reviewer Task 正常完成，再由 Orchestrator 创建独立 Fix Task；不得调用 `kanban_request_changes`：

```json
{
  "result": "REVIEW_REJECT",
  "findings": [
    {
      "severity": "...",
      "file": "...",
      "function": "...",
      "problem": "...",
      "why_it_matters": "...",
      "required_correction": "..."
    }
  ]
}
```

## 8. Terminal events and subscription

创建 Task 后，owner session 等待 terminal event；禁止通过轮询或 `sleep` 维持 workflow：

```text
completed | blocked | gave_up | crashed | timed_out
```

`auto_subscribe_on_create` 应建立指向当前 TUI/Gateway chat 的 creator-session subscription。最低要求：

```text
subscribed = true
delivery_mode = notify 或 notify+wake
target = owner chat session
```

`notify` 是合格模式：它提供被动通知，但可能不会自动触发 Agent turn。收到通知后，当前 session 在下一次 turn 中继续；用户也可以在同一 session 中调用 `/kanban-code-orchestrator continue <workflow_id>`。本协议不要求或擅自升级为 `notify+wake`。

`subscribed=true` 不是充分条件；可查询订阅时还要确认目标确实是 owner session。订阅缺失或误指向其他 session 时报告 `WORKFLOW_SUBSCRIPTION_ERROR`。

## 9. Reading completed results

terminal event 不保证包含完整 run metadata。收到 `completed` 后必须：

```text
event.task_id
  → kanban_show(task_id)
  → latest run where outcome=completed
  → run.summary + run.metadata
  → branch only on run.metadata.result
```

不得依据通知文本、event payload、Task 顶层 `result`、`status=done`、summary、标题或截断输出判断业务状态。

若最新 completed run 缺少或包含未知 `metadata.result`：停止推进并报告 `WORKFLOW_PROTOCOL_ERROR`。

## 10. Parent chain and state recovery

正常 parent 链：

```text
Coder #1                    → Tester #1
Tester #1 (QA_FAIL)         → Coder Fix #1
Coder Fix #1                → Tester #2
Tester #2 (QA_PASS)         → Reviewer #1
Reviewer #1 (REVIEW_REJECT) → Coder Review Fix #1
Coder Review Fix #1         → Tester #3
Tester #3 (QA_PASS)         → Reviewer #2
```

每张新 Task 仍显式携带原始 acceptance criteria、owner 字段和计数器；不能只依赖 parent 或模型记忆。

session 恢复或接管时：

1. 读取 workflow 所有 Task、run、parent 和 terminal event。
2. 找到最后一个合法 completed run。
3. 从 Task body 恢复计数器和 Workspace。
4. 检查下一阶段是否已经存在。
5. 只有不存在时才创建下一 Task。

## 11. Blocked and infrastructure failures

只有 Worker 无法自行解决的外部条件才使用 `kanban_block`，例如缺少权限、测试环境不可用、必需外部服务不可达或需要用户决策。

普通代码 bug、`QA_FAIL` 和 `REVIEW_REJECT` 都不是 blocked。

`gave_up`、`crashed`、`timed_out` 属于基础设施失败，不得伪装为业务失败。当前 session 报告状态并根据用户决定恢复；不得由 Worker 或 Dispatcher 擅自补建下一阶段。

## 12. Terminal states

- `WORKFLOW_DONE`：仅由 `REVIEW_APPROVE` 触发。
- `HUMAN_ESCALATION`：业务重试超过用户确认的上限。
- `WORKFLOW_PROTOCOL_ERROR`：缺少或未知结构化结果，或 Task 图不符合协议。
- `WORKFLOW_SUBSCRIPTION_ERROR`：当前 session 无法可靠接收 Task 终态通知。
- `WORKFLOW_ORCHESTRATOR_UNAVAILABLE`：owner session 不可恢复。
- `WORKFLOW_SESSION_UNSUPPORTED`：Skill 运行在无头或一次性会话。

## 13. Invariants

1. 当前 TUI/Gateway chat 是唯一 Orchestrator；不存在 Orchestrator Profile 或 Orchestrator Task。
2. 所有 Worker Task 由 owner session 直接调用 `kanban_create` 创建。
3. Worker Profile 固定为 `kanban-code-coder`、`kanban-code-tester`、`kanban-code-reviewer`。
4. 每张 Task 显式使用当前 workflow 的绝对 Workspace，不修改 Worker 永久 `terminal.cwd`。
5. Worker 只能 complete/block 自己当前的 Task。
6. `done` 不等于业务通过；只使用最新 completed run 的 `metadata.result`。
7. `QA_FAIL` 必须回到 Coder。
8. 所有 Coder 修改后必须重新 Tester。
9. `REVIEW_REJECT` 后固定执行 Coder → Tester → Reviewer。
10. 只有 `REVIEW_APPROVE` 进入 `WORKFLOW_DONE`。
11. 业务重试与 Worker `max_retries` 独立。
12. `notify` 即满足通知要求；不保证无人值守自动推进。
13. ownership 不因断网、通知失败或基础设施故障自动转移。
