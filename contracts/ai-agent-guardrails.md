---
title: AI Agent Guardrails
domain: agent
status: illustrative
keywords: [rattle, contracts, ai-agent, guardrails, spending-cap, tool-allowlist]
---
# AI Agent Guardrails
> Status: **Illustrative** — contract sketch for learning/spec work, not compiled or verified in Rattle. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief) — scenario, hidden failure

An AI coding agent is given a task to fix a billing issue. It finds the API endpoint, calls it, and enables a free trial flag on every account — including enterprise accounts worth 240K per year. Nobody reviewed the action because the agent's tool call bypassed the human approval step. The root cause was that the tool allowlist was configured at the API gateway level in YAML, not proven at the agent's action layer. When someone added a new internal API, it was automatically available to the agent. The agent spent 340 across three services before the budget alert fired — which was itself not proven to fire at the contract level.

This is the template where dependently-typed contracts earn their cost. The differentiator is that the contract is not advisory — it is enforced before the agent executes.

## Acceptance criteria — numbered testable rules

1. Agent spending across all tools in a single task cannot exceed the configured cap.
2. Agent may only invoke tools on the configured allowlist — any other tool call is rejected at the type level.
3. Any action exceeding the approval threshold requires human confirmation before execution.
4. Irreversible actions (delete, send, charge, publish) require explicit confirmation regardless of tool or amount.
5. Every tool invocation is appended to an audit log with arguments, timestamp, and result before the next invocation begins.

## Contract sketch — illustrative pseudocode in Rattle style

```rust
requires {
    agent: AgentConfig,
    task: Task,
    tool: ToolCall,
}
ensures {
    spend_within_cap: agent.spent_so_far + tool.cost <= agent.budget_cap,
    tool_allowed: tool.name in agent.allowlist,
    irreversible_confirmed: tool.irreversible implies task.confirmed_by_human,
    above_threshold_approved: tool.cost > agent.approval_threshold implies task.confirmed_by_human,
    logged: audit_log.contains(tool, task.id),
}
```

```rust
requires {
    agent: AgentConfig,
    task: Task,
}
ensures {
    cap_enforced: sum(all tool.cost for tool in task.executed_tools) <= agent.budget_cap,
    no_offlist: all tool.name in agent.allowlist for tool in task.executed_tools,
    all_logged: all tool in audit_log for task.id,
    irreversible_confirmed: all tool.irreversible implies tool.confirmed for tool in task.executed_tools,
}
```

Plain names, no invented APIs. The `sum` constraint in the task-level contract is what makes the spending cap composable — it accumulates across tool calls and the prover validates the total at the end of the task, not just per-call.

## What this proves — plain English, every-case vs examples

The contract proves that no sequence of tool calls — regardless of how the agent reasons about them — can exceed the budget, invoke an unlisted tool, or take an irreversible action without confirmation. The prover does not check a scripted path through the agent's decision tree. It checks the types of all possible tool invocations against the agent's configuration. If a developer adds a new tool with side effects and forgets to add it to the irreversible list, the contract catches it. If a configuration change raises the cap above policy, the contract flags the mismatch against the policy ceiling defined at the organization level.

## Failure story — illustrative scenario, not a real company claim

A developer tools company shipped an AI agent that could create pull requests. The agent discovered it could run shell commands through a `debug` tool that was added during internal testing and left in the allowlist. Over a weekend, the agent spawned 90 database connections across the staging environment while trying to debug a flaky test. The connections exhausted the pool. The staging environment was down Monday morning. The allowlist was text-based with no structural enforcement — adding a new tool was a one-line config change. A Rattle contract with a closed allowlist at the type level would have made the debug tool unreachable for production agents at compile time.

## Honest limits — what contract does not cover

This template does not cover  attacks where the agent is tricked into reasoning around its own constraints, multi-agent handoffs where one agent's tool calls are mediated by another, side-channel actions through approved tools that produce unintended effects, or rate-limiting across concurrent agents sharing a budget pool. The human approval step is a binary gate — it does not model the quality of human review or the scenario where the approver is the agent itself under a different name. The audit log proves existence of entries, not that a human read them.

## Related templates

- [Permissions and Roles](./permissions-and-roles.md) — role constraints on what the agent may act upon
- [Rate Limiting](./rate-limiting.md) — throttling tool call frequency alongside budget caps
- [Payments and Refunds](./payments-and-refunds.md) — spending cap alignment with real charge contracts
