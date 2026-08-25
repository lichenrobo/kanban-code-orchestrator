# Kanban Code Orchestrator for Hermes Agent

English | [中文版](./README.zh-CN.md)

**A Hermes Agent skill for orchestrating a reliable multi-agent software development workflow with Kanban: Coder → Tester → Reviewer.**

Kanban Code Orchestrator turns a persistent Hermes chat into the owner of an event-driven AI coding workflow. It coordinates three specialized worker profiles, validates structured results, routes failed QA or rejected reviews back to the coder, and only finishes after independent testing and code review succeed.

[Installation](#installation) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Workflow rules](#workflow-rules) · [Documentation](#documentation)

> [!IMPORTANT]
> Run this skill only from an interactive Hermes TUI session or a chat session hosted by a running Gateway. The active chat is the workflow orchestrator and must remain able to receive terminal-event notifications. Do not start it from `chat -q`, cron, scripts, one-shot CLI commands, or Dispatcher workers.

## Why use Kanban Code Orchestrator?

AI coding agents can implement changes quickly, but reliable delivery also needs independent verification, explicit handoffs, controlled retries, and a clear completion condition. This skill provides those controls without creating a separate orchestrator profile or pretending that a completed task automatically means the code passed QA.

Key capabilities:

- **Multi-agent coding workflow:** dedicated Coder, Tester, and Reviewer profiles have separate responsibilities and permissions.
- **Hermes Kanban orchestration:** the active persistent chat creates tasks, owns the workflow, receives terminal events, and advances the state machine.
- **Independent software testing:** every coder change goes through the Tester, including QA fixes and review fixes.
- **Mandatory code review:** a workflow reaches `WORKFLOW_DONE` only after `REVIEW_APPROVE`.
- **Structured agent handoffs:** decisions use the latest completed run's `metadata.result`, not task titles, summaries, or top-level board status.
- **Controlled retry loops:** `QA_FAIL` and `REVIEW_REJECT` return work to the Coder with separate configurable limits.
- **Event-driven execution:** task subscriptions replace polling and blocking `sleep` loops.
- **Recoverable workflow state:** task bodies retain the workspace, acceptance criteria, owner identity, parent chain, and retry counters.
- **Cross-platform skill package:** the skill metadata supports Linux, macOS, and Windows.

## How it works

The current TUI or Gateway chat acts as the only Orchestrator. It creates tasks for three fixed Hermes worker profiles:

```text
Current TUI/Gateway chat (workflow owner and Orchestrator)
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
                        Fix  kanban-code-reviewer
                                │             │
                         REVIEW_REJECT  REVIEW_APPROVE
                                │             │
                                └──► Coder    ▼
                                      Fix  WORKFLOW_DONE
```

The skill deliberately creates only these worker profiles:

```text
kanban-code-coder
kanban-code-tester
kanban-code-reviewer
```

It does **not** create a `kanban-code-orchestrator` profile or an Orchestrator task. The active chat directly owns orchestration, while workers are restricted to their assigned implementation, testing, or review task.

## Workflow rules

The workflow follows a strict state machine:

| Current stage | Structured result | Next action |
| --- | --- | --- |
| Coder | `IMPLEMENTATION_COMPLETE` | Create a Tester task |
| Tester | `QA_FAIL` | Create a Coder QA-fix task, then test again |
| Tester | `QA_PASS` | Create a Reviewer task |
| Reviewer | `REVIEW_REJECT` | Create a Coder review-fix task, then test and review again |
| Reviewer | `REVIEW_APPROVE` | Report `WORKFLOW_DONE` |

Important invariants:

- Every worker task is created by the owner chat through `kanban_create`.
- Every task explicitly receives the absolute project workspace and original acceptance criteria.
- Workers can complete or block only their own current task; they cannot create the next stage.
- Task status `done` is not a business approval signal. The Orchestrator reads the latest completed run's `metadata.result`.
- Every Coder modification must return to the Tester.
- A review rejection always follows Coder → Tester → Reviewer; it never skips QA.
- Business retry counters are separate from worker infrastructure retry limits.

See the [workflow protocol](./skills/kanban-code-orchestrator/references/workflow-protocol.md) for task contracts, result schemas, subscriptions, recovery, failure handling, and terminal states.

## Requirements

Before running a development workflow, you need:

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) with Skills, Profiles, Kanban, and Gateway/Dispatcher support;
- an interactive TUI session or a persistent Gateway-hosted chat;
- a model/provider configuration and authentication for each worker profile;
- the `coding` toolset enabled for the three workers;
- the `kanban` toolset available to the current orchestrating chat;
- `auto_decompose = false` and `auto_subscribe_on_create = true`;
- exactly one Dispatcher owner for the relevant Kanban board.

The first invocation checks these prerequisites and loads the setup guide only when configuration is missing.

## Installation

### Install from GitHub

```bash
hermes skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

Or install inside a Hermes chat:

```text
/skills install lichenrobo/kanban-code-orchestrator/skills/kanban-code-orchestrator
```

### Install as a Skill Tap

```bash
hermes skills tap add lichenrobo/kanban-code-orchestrator
hermes skills install lichenrobo/kanban-code-orchestrator/kanban-code-orchestrator
```

### Install locally

Copy the complete directory to:

```text
$HERMES_HOME/skills/kanban-code-orchestrator/
```

Run `hermes config path` first to confirm the active profile's real configuration root. Do not copy only `SKILL.md`; the skill also requires its first-run setup guide, workflow protocol, and worker SOUL templates.

Verify the installation:

```bash
hermes skills list
```

The list should include `kanban-code-orchestrator`. If the current session does not detect a newly installed skill, use the live-reload method supported by your Hermes version or run `/reset`, then invoke the skill again from a TUI or Gateway chat.

## Quick start

From a persistent Hermes TUI or Gateway chat, invoke:

```text
/kanban-code-orchestrator
```

You can include a project request directly:

```text
/kanban-code-orchestrator Implement a login API in C:\projects\example. Acceptance criteria: ...
```

For best results, provide:

1. the absolute project workspace;
2. a complete implementation request;
3. measurable acceptance criteria;
4. optional Tester, Reviewer, and infrastructure retry limits.

`/skills` manages installed skills. `/kanban-code-orchestrator` runs this workflow.

## First-run configuration

On first use, the skill performs read-only readiness checks before proposing changes. If configuration is incomplete, it guides you through:

- reusing, updating, or explicitly rebuilding same-named worker profiles;
- inheriting or separately configuring models and providers;
- selecting local setup, environment variables, profile `.env`, or OAuth authentication;
- applying default or custom retry limits;
- selecting the single Dispatcher owner;
- optionally running a minimal smoke test that may incur model API charges.

API keys, OAuth tokens, and platform bot tokens should never be pasted into chat. Secrets stay in local setup, environment variables, or profile `.env` files; the skill reports only whether required values are configured.

When cloning a profile, Hermes may also copy Gateway or platform settings. The setup flow explains this risk and requests authorization before clearing worker channel configuration that could otherwise reuse the same bot token.

Read the complete [first-run setup guide](./skills/kanban-code-orchestrator/references/first-run-setup.md).

## Notifications and workflow continuation

Supported delivery modes:

```text
delivery_mode = notify
delivery_mode = notify+wake
```

`notify` is valid and provides passive terminal-event delivery, but it may not automatically trigger another agent reasoning turn. When needed, continue from the same owner session with:

```text
/kanban-code-orchestrator continue <workflow_id>
```

For this reason, the project describes the workflow as event-driven and persistent, but does not claim that `notify` mode is fully unattended.

## Project structure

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

- [`SKILL.md`](./skills/kanban-code-orchestrator/SKILL.md) defines session validation, readiness detection, orchestration, and stop conditions.
- [`workflow-protocol.md`](./skills/kanban-code-orchestrator/references/workflow-protocol.md) defines the state machine, task contracts, structured results, retries, subscriptions, and recovery.
- [`first-run-setup.md`](./skills/kanban-code-orchestrator/references/first-run-setup.md) is loaded only when setup or repair is required.
- [`templates/souls/`](./skills/kanban-code-orchestrator/templates/souls/) contains the Coder, Tester, and Reviewer role and permission templates.

## Use cases

Kanban Code Orchestrator is designed for teams and developers who want:

- a repeatable AI-assisted software development lifecycle in Hermes Agent;
- separation between code generation, software testing, and code review agents;
- explicit QA and review gates for autonomous or semi-autonomous coding;
- structured multi-agent handoffs instead of free-form status messages;
- retry-limited bug-fix and review-fix loops;
- resumable Kanban task history for long-running coding workflows.

## Security and operational safety

- Never commit real `.env` files, API keys, tokens, profile sessions, memories, or Kanban databases.
- Existing profiles are not deleted automatically; destructive reconfiguration requires explicit confirmation and should be backed up.
- Smoke tests can consume paid model API credits and require user approval.
- The skill does not modify the current Orchestrator profile's `SOUL.md`.
- Session disconnects, Gateway restarts, notification failures, and worker infrastructure failures do not automatically transfer workflow ownership.

## Documentation

- [Skill entry point](./skills/kanban-code-orchestrator/SKILL.md)
- [Hermes Kanban workflow protocol](./skills/kanban-code-orchestrator/references/workflow-protocol.md)
- [First-run worker profile setup](./skills/kanban-code-orchestrator/references/first-run-setup.md)
- [Coder SOUL template](./skills/kanban-code-orchestrator/templates/souls/kanban-code-coder.md)
- [Tester SOUL template](./skills/kanban-code-orchestrator/templates/souls/kanban-code-tester.md)
- [Reviewer SOUL template](./skills/kanban-code-orchestrator/templates/souls/kanban-code-reviewer.md)

Official Hermes references:

- [Hermes Skills System](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/skills.md)
- [Hermes Profiles](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/profiles.md)
- [Hermes Kanban](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/kanban.md)

## License

Released under the [MIT License](./LICENSE).
