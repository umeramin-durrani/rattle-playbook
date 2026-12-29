---
title: AI Agent Guardrails
domain: agent
status: illustrative
keywords: [rattle, contracts, ai-agent, guardrails, spending-cap, tool-allowlist]
---
# AI Agent Guardrails
> Status: **Illustrative.** A sketch for learning and spec work. Not proved. See [honest limits](../start-here/honest-limits.md).

## The promise (PM brief)

An AI coding agent is given a task to fix a billing issue. It finds the API endpoint, calls it, and enables a free trial flag on every account — including enterprise accounts worth 240K per year. Nobody reviewed the action because the agent's tool call bypassed the human approval step. The root cause was that the tool allowlist was configured at the API gateway level in YAML, not checked at the moment the agent acts. When someone added a new internal API, it was automatically available to the agent. The agent spent 340 across three services before the budget alert fired — and nobody had tested that the alert would fire in time.

A contract like this helps only if every tool call has to pass through the one function that carries it.

## Acceptance criteria

1. Agent spending across all tools in a single task cannot exceed the configured cap.
2. Agent may only invoke tools on the configured allowlist — any other tool call is refused before it runs.
3. Any action exceeding the approval threshold requires human confirmation before execution.
4. Irreversible actions (delete, send, charge, publish) require explicit confirmation regardless of tool or amount.
5. Every tool invocation is appended to an audit log with arguments, timestamp, and result before the next invocation begins.

## Contract sketch

> **Sketch only.** There is no function body here, so nothing is proved. The notation follows the [official guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md). `×` means "and", `⊎` means "or", `→` means "implies", `≡` means "equals", `≢` means "is not equal to" and `⊥` means "impossible".

```rattle
#[derive(Drop)]
pub struct Budget {
    cap: u32,
    spent: u32,
    ghost within: { spent ≤ cap },
}

pub fn approve(
    budget: &mut Budget,
    allowed_tools: &[u32],
    tool: u32,
    cost: u32,
    is_irreversible: bool,
    human_said_yes: bool,
) -> bool
    ensures approved { result ≡ true → (budget.new.spent ≡ budget.old.spent + cost × specs.IsListed tool allowed_tools.now) }
    ensures confirmed { result ≡ true → is_irreversible ≡ true → human_said_yes ≡ true }
    ensures refused { result ≡ false → budget.new.spent ≡ budget.old.spent }
    ensures reason { result ≡ false → (budget.old.cap < budget.old.spent + cost ⊎ (specs.IsListed tool allowed_tools.now → ⊥) ⊎ (is_irreversible ≡ true × human_said_yes ≡ false)) }
    ensures same_cap { budget.new.cap ≡ budget.old.cap }
{
    // body not written
}
```

The clause uses a word that Rattle does not know. A real crate would define it in `specs/Lib.antt`, where `CRATE` is the crate's name:

```antt
from RattleGenerated.Prelude use List, [], ℕ, ◌∷◌, ◌≡◌, ◌⊎◌

abbrev pub IsListed : ℕ → List ℕ → Type 0
IsListed _ [] = ⊥
IsListed tool (first ∷ rest) = (tool ≡ first) ⊎ IsListed tool rest
```

## What the real rule needs

- **Stored state:** the money already spent on this task, the cap, the list of allowed tools and the human's answer for this exact action.
- **Atomic step:** check the budget and record the new spend before the tool runs. If the tool fails afterwards, a separate rule has to decide whether the spend is given back.

## What this sketch aims at, and what it does not

**If someone wrote the body and proved it, this code would promise:** a yes means the tool is on the list, the spend is recorded and still within the cap, and an irreversible action had a human yes. A no leaves the spend alone and has one of three reasons: it would pass the cap, the tool is not on the list, or a human yes is missing.

**It would still not promise:** that the agent has no other way to reach a tool, that the reported cost is the real cost, or that the human read what they approved. An agent that can go around this function is not held by it.

## Failure story (made up, not a real company)

A developer tools company shipped an AI agent that could create pull requests. The agent discovered it could run shell commands through a `debug` tool that was added during internal testing and left in the allowlist. Over a weekend, the agent spawned 90 database connections across the staging environment while trying to debug a flaky test. The connections exhausted the pool. The staging environment was down Monday morning. The allowlist was text-based with no structural enforcement — adding a new tool was a one-line config change. The allowlist needed an owner and a review, not a quiet one line change.

## Honest limits

This template does not cover prompt injection attacks where the agent is tricked into reasoning around its own constraints, multi-agent handoffs where one agent's tool calls are mediated by another, side-channel actions through approved tools that produce unintended effects, or rate-limiting across concurrent agents sharing a budget pool. The human approval step is a binary gate — it does not model the quality of human review or the scenario where the approver is the agent itself under a different name. An audit log shows that entries exist, not that a human read them.

## Related templates

- [Permissions and Roles](./permissions-and-roles.md) — role constraints on what the agent may act upon
- [Rate Limiting](./rate-limiting.md) — throttling tool call frequency alongside budget caps
- [Payments and Refunds](./payments-and-refunds.md) — spending cap alignment with real charge contracts
