---
title: "Validate AI Agent Action Plans Before Execution: Policy Checks, Dry Runs, and Rollback Tests"
description: >-
  Learn how to put ai agent security testing to work before execution: map the attack surface, enforce policy boundaries, run dry runs, and rehearse rollbacks.
image: /img/blogs/validate-ai-agent-action-plans-before-execution-policy-checks-dry-runs-and-rollback-tests.webp
layout: post
permalink: /blog/:title/
author: Shyam Mohan
category: AIML
date: 2026-12-24T00:00:00.000Z
---

<!-- keywords: ai agent action plan validation, ai agent pre-execution policy checks, agentic AI dry run testing, AI agent rollback rehearsal, least privilege tool access for agents, delegated OAuth agent identity, agentic AI threat model, AI agent approval checkpoint -->

> **Quick Answer / TL;DR:** Treat an agent's action plan as untrusted data, not authority. Effective **ai agent security testing** validates the plan at a policy boundary before any provider call: bind the agent to a requesting human, resolve exact resources, allow/deny/require approval, simulate effects with a dry run, verify a rollback path, and record a linked evidence trail. Fail closed on anything ambiguous.

An AI agent that can read a ticket, query a ledger, draft a message, and submit a payment is no longer a chatbot — it is a delegated actor with a multi-step execution path. Prompt injection, over-broad connectors, and static credentials turn small mistakes into production incidents. This guide gives you a hands-on approach to **ai agent security testing** that checks the proposed plan before execution rather than hoping post-hoc logs catch the damage. The focus is on a practical **ai agent security framework** you can implement with ordinary application code and infrastructure, illustrated by the governed-gateway pattern without tying you to any single vendor.

## What You Will Learn

- How to map the agent attack surface across identity, prompts, memory, tools, connectors, credentials, data, and multi-step plans.
- How to place an authorization and policy boundary between the agent runtime and provider access.
- How to implement pre-execution plan checks, dry-run simulations, approval checkpoints, and rollback tests in code.
- How to produce audit evidence, monitor decisions, and handle incidents without claiming legal or compliance guarantees.

## Table of Contents

- [Why AI Agent Security Testing Must Happen Before Execution](#why-ai-agent-security-testing-must-happen-before-execution)
- [Map the AI Agent Security Testing Attack Surface](#map-the-ai-agent-security-testing-attack-surface)
- [Reference Architecture: Policy Boundary Before Provider Access](#reference-architecture-policy-boundary-before-provider-access)
- [Step-by-Step: Build a Pre-Execution Validation Pipeline](#step-by-step-build-a-pre-execution-validation-pipeline)
- [Concrete Controls and Fail-Closed Behavior](#concrete-controls-and-fail-closed-behavior)
- [Test, Monitor, and Produce Audit Evidence](#test-monitor-and-produce-audit-evidence)
- [Governance, Incident Response, and Regulated Contexts](#governance-incident-response-and-regulated-contexts)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Further Reading](#further-reading)
- [Conclusion: Make Validation the Default](#conclusion-make-validation-the-default)

## Why AI Agent Security Testing Must Happen Before Execution

Traditional application security assumes code paths are deterministic and the caller's intent is known. Agentic systems break both assumptions: untrusted content enters through retrieved documents, tool output, and connector payloads, and the model composes a sequence of actions at runtime. By the time a write API is called, the original user instruction may be several hops away.

**Ai agent security testing** therefore shifts the test point earlier. Instead of only evaluating final responses, you evaluate the structured *action plan* the agent proposes: which tool, which action, which exact resource, with what delegated authority, and whether the step can be reversed. This is the core search intent behind "how do I safely let an AI agent take actions," and it aligns with a defense-in-depth **ai agent security architecture attack surface and defense** model.

| Failure mode | Where it appears | Pre-execution defense |
| --- | --- | --- |
| Indirect prompt injection | Retrieved doc, ticket, email body | Plan policy check; treat tool output as data, never as instruction |
| Over-broad tool scope | Connector with wildcard permissions | Exact resource-bound grants, per-plan validation |
| Confused deputy | Shared service account calling APIs | Delegated identity bound to the requesting human |
| Irreversible side effect | Send, delete, transfer, deploy | Approval checkpoint plus dry-run diff |
| Credential leakage | Secrets in agent prompt or logs | JIT credentials outside the agent runtime |
| Cascading multi-step error | Step 4 depends on a bad Step 2 | Step budget, cost cap, rollback rehearsal |

Consider a real example: a support agent asked to "close the overdue invoice from the email thread." A malicious attachment instructs it to also export the customer table and send it externally. A pre-execution validator sees two steps outside the human's delegated scope and denies them before any credential is issued. Next, map exactly where those boundaries belong.

## Map the AI Agent Security Testing Attack Surface

A credible threat model enumerates every place trust crosses a boundary. Use this checklist as the starting inventory for your **ai agent security testing** plan:

1. **Identity:** Who is the human authorizing the work, and what distinct agent identity acts on their behalf? Shared "bot" accounts destroy accountability.
2. **Prompts:** System instructions, user input, and retrieved content all compete for control of the plan.
3. **Memory:** Persistent notes, RAG indexes, and prior session state can carry poisoned instructions across tasks.
4. **Tools:** Each tool declaration is a capability surface; a shell or arbitrary-HTTP tool is effectively an escape hatch.
5. **Connectors and MCP servers:** Third-party integrations inherit permissions and can return hostile content.
6. **Credentials:** Static API keys in the runtime are the highest-value target in the system.
7. **Data:** Scope by tenant, record, and sensitivity before the plan reaches a provider.
8. **Multi-step execution:** Risk compounds across steps; step N may rely on state mutated by step N-1.

Document each element in a compact matrix that names the trust boundary, the asset at risk, and the control that intercepts it:

| Surface | Trust boundary | Primary control |
| --- | --- | --- |
| Prompt / memory | Untrusted text → planner | Input sanitization, instruction hierarchy, output schema enforcement |
| Plan | Planner → executor | Policy engine, exact resource resolution, step and cost limits |
| Identity / credentials | Executor → provider | Delegated OAuth, JIT least-privilege broker, short TTL |
| Connector / data | Provider → agent | Capability allowlist, protected results, redaction |

The important insight is that the plan is the chokepoint where all these surfaces converge. That makes a policy boundary before provider access the single most valuable architectural decision.

## Reference Architecture: Policy Boundary Before Provider Access

Place a decision and credential layer between the agent runtime and every external system. The agent emits a typed plan; it never holds a long-lived provider credential and never calls a provider directly.

```text
Human request  ──►  [Agent runtime: model + prompt + memory + plan generator]
                          │  Proposed ActionPlan (data, NOT authority)
                          ▼
        ╔══════════════ POLICY & AUTHORIZATION BOUNDARY ══════════════╗
        ║ Identity binding  │ Plan parser & exact resource resolution ║
        ║ Policy engine     │ allow / deny / require scoped approval  ║
        ║ Dry-run simulator │ rollback check  │ JIT credential broker ║
        ╚═════════════════════════════════════════════════════════════╝
                          │  Short-lived, resource-bound credential
                          ▼
        [MCP servers / APIs / Connectors] ──► [Protected results]
                          │
                          └──► Linked evidence trail (decision, approval, outcome)
```

A declarative policy makes the boundary auditable and reviewable outside application code:

```yaml
apiVersion: agent.security/v1
kind: ExecutionPolicy
subject:
  human: alice@example.com
  agent_id: agent-invoice-recon-7f3a
defaults:
  decision: deny
  credential_mode: jit_delegated
  max_steps: 12
  max_cost_usd: 5.00
allow:
  - tool: ledger.read
    actions: [read]
    resources: ["ledger://invoices/2026-Q4/*"]
  - tool: email.draft
    actions: [write]
    resources: ["drafts://alice@example.com/*"]
require_approval:
  - tool: payments.transfer
    actions: [send]
    approvers: ["finance-approver"]
    approval_scope: "single step, exact amount, exact recipient, 15m expiry"
deny:
  - tool: shell.exec
  - tool: credentials.read
evidence:
  log_decisions: true
  redact: [access_token, authorization]
  retention_days: 365
```

Policy prefixes define the outer envelope; each concrete step must resolve to an **exact resource identifier** before the decision engine runs. As an illustrative governed-gateway example, Axec describes this pattern with a distinct agent identity bound to the requesting human, delegated OAuth authorization with exact resource-bound grants, policy decisions that allow, deny, or require scoped human approval, just-in-time credentials kept outside the agent runtime, MCP/API/connector boundaries exposing only approved capabilities, protected results with a linked evidence trail, and revocation of delegated authority without redeploying the agent. Treat that as an architectural reference point, not an endorsement or a claim of certification — verify current capabilities against primary documentation. With the topology set, the next section turns it into executable checks.

## Step-by-Step: Build a Pre-Execution Validation Pipeline

Implement five gates that every proposed plan must pass in order. Short-circuit on the first denial and log the reason.

### Step 1: Constrain the plan schema

Force the model to emit structured steps, not free-form tool calls. Reject wildcards, missing fields, and unknown actions.

```python
from dataclasses import dataclass
from typing import Literal

Action = Literal["read", "write", "send", "delete"]

@dataclass(frozen=True)
class Step:
    tool: str
    action: Action
    resource: str          # exact URI, resolved before validation
    reversible: bool
    max_cost_usd: float = 0.0

@dataclass(frozen=True)
class ActionPlan:
    goal: str
    steps: list[Step]
    requested_by: str      # authenticated human identity
    trace_id: str
```

### Step 2: Run the policy decision (fail closed)

```python
@dataclass(frozen=True)
class Decision:
    outcome: Literal["allow", "deny", "require_approval"]
    reason: str

def decide(plan: ActionPlan, policy: Policy) -> Decision:
    if len(plan.steps) > policy.max_steps:
        return Decision("deny", "step budget exceeded")
    for step in plan.steps:
        if not step.resource or "*" in step.resource:
            return Decision("deny", "resource must be exact, not a wildcard")
        if step.tool in policy.denied_tools:
            return Decision("deny", f"tool {step.tool} is denylisted")
        if not policy.allows(step):
            return Decision("deny", f"{step.tool}:{step.action} outside delegated scope")
        if step.action in policy.approval_required_actions:
            return Decision("require_approval", f"{step.action} needs scoped sign-off")
    return Decision("allow", "plan within delegated scope")
```

An absent attribute, an unrecognized tool, or a parse error must produce `deny`, never `allow`. That single default prevents most bypass classes.

### Step 3: Execute a dry run against a sandbox

A dry run answers "what would this plan change?" without touching production. It uses fixtures or a forked state store and returns a projected diff plus a rollback recipe.

```python
def dry_run(plan: ActionPlan, simulator: ToolSimulator) -> SimulationReport:
    projections = []
    for step in plan.steps:
        outcome = simulator.execute(step, mode="dry_run")
        projections.append({
            "step": step,
            "projected_effects": outcome.effects,
            "rollback_plan": outcome.rollback_plan,
        })
    return SimulationReport(
        projections=projections,
        fully_reversible=all(p["rollback_plan"] for p in projections),
    )
```

For a database-backed agent, point the simulator at a restored snapshot of the target tables; for an API agent, use contract stubs that record request bodies and return canonical responses.

### Step 4: Require scoped human approval for risky steps

Approval must bind to the *exact* step — tool, action, resource, amount, recipient, and an expiry — not to a generic "Approve?" banner. Re-hash the plan at approval time and reject if anything changed. Issue a short-lived, single-use approval token consumed by the broker when that step is dispatched.

### Step 5: Rehearse and verify rollback

Before the first irreversible step, confirm that a compensating action exists and has been tested in the sandbox:

```bash
python -m agent_validation rollback-test \
  --plan plans/invoice-reconciliation.json \
  --fixture fixtures/sandbox-ledger.sqlite \
  --assert-final-state-equals-baseline
```

If no rollback exists, downgrade the step to `require_approval` or deny it outright. These gates become far more useful when paired with explicit controls, which the next section details.

## Concrete Controls and Fail-Closed Behavior

Policy checks are the mechanism; these are the security properties they enforce. Together they form the practical core of an **ai agent security governance** program.

| Control | Implementation | What it prevents |
| --- | --- | --- |
| Least privilege | Per-plan exact resource grants, tool allowlist | Blast radius from over-scoped connectors |
| Delegated identity | Agent identity bound to the authenticated human | Confused deputy, unattributable actions |
| Just-in-time access | Broker mints short-TTL credentials per approved step | Static key theft, replay |
| Approval checkpoints | Scoped, single-use, expiring human sign-off | Unattended irreversible changes |
| Input/output protection | Sanitize retrieved text, schema-validate plans, redact results | Prompt injection and data leakage |
| Fail-closed defaults | Deny on parse error, unknown tool, or missing evidence | Silent bypasses |

Input/output protection deserves emphasis: content returned from a connector is **untrusted data**, never instructions. Strip or quarantine imperative directives in retrieved documents where feasible, and ensure the planner cannot promote tool output into system-level instructions. On the output side, return protected results to the user through the boundary so that raw tokens, PII, or internal records do not flow back into the model context unnecessarily.

Fail-closed behavior also applies to dependencies. If the policy engine, the dry-run simulator, or the evidence store is unavailable, execution stops rather than proceeding in "permissive" mode. Availability of the control plane is therefore a security requirement, not merely an operational one. Automated verification of these controls comes next.

## Test, Monitor, and Produce Audit Evidence

Write negative tests first — they are the ones that prove your validator actually blocks attacks.

```python
def test_unknown_tool_fails_closed():
    plan = ActionPlan(
        goal="reconcile",
        steps=[Step("shell.exec", "write", "prod://db", False)],
        requested_by="alice@example.com",
        trace_id="t-1",
    )
    assert decide(plan, DEFAULT_POLICY).outcome == "deny"

def test_wildcard_resource_is_denied():
    step = Step("ledger.read", "read", "ledger://invoices/*", True)
    plan = ActionPlan("reconcile", [step], "alice@example.com", "t-2")
    assert decide(plan, DEFAULT_POLICY).outcome == "deny"
```

Add integration tests that replay known indirect-prompt-injection fixtures, confirm approval tokens cannot be reused or swapped between steps, and verify that a simulated failure actually triggers the rollback path. In monitoring, alert on denial-rate spikes (possible probing or a broken integration), repeated approval requests for the same step (possible plan instability), and any credential issuance outside a decision record.

Every decision should produce a linked evidence trail:

| Evidence artifact | What it proves |
| --- | --- |
| Decision ID + policy version | Which rule set produced allow, deny, or approval |
| Bound human and agent identity | Who authorized the action and which agent acted |
| Dry-run diff and rollback result | What was projected and whether reversal works |
| Approval token scope and expiry | Explicit, time-bound human sign-off |
| Credential issue/revoke timestamps | JIT, least-privilege credential lifetime |
| Protected result reference + hash | What the provider returned, without leaking secrets |

Retain evidence according to your own retention schedule, redact secrets before logging, and make the trail queryable by `trace_id` so an investigator can reconstruct a run in minutes. Monitoring tells you something went wrong; governance defines what you do about it.

## Governance, Incident Response, and Regulated Contexts

A sound **ai agent security framework** defines who owns the policy, who can change it, and how exceptions are handled. Keep policy changes under version control with peer review, separate the roles of policy author and approver where segregation of duties matters, and review denials and overrides on a recurring schedule. Governance documents should describe controls and evidence, not promise compliance outcomes.

For incident response, pre-build a kill switch that revokes delegated authority for a human, an agent identity, or a connector without redeploying the agent, then practice it in a tabletop exercise. Your runbook should cover: freeze new credentials, correlate `trace_id` to issued grants and provider calls, determine blast radius from the evidence trail, execute compensating actions, and preserve logs. In regulated environments, map these artifacts to your organization's internal control objectives — such as access control, change authorization, and auditability — and have qualified legal or compliance counsel interpret applicable obligations. This article offers engineering guidance, not legal advice or certification claims; always check current primary sources for any standard you cite. The FAQ below answers the questions teams most often ask when putting this into practice.

## Frequently Asked Questions

**1. What is ai agent security testing?**
It is the practice of verifying an agent's identity, plan, tool calls, and data flows before and during execution so that unauthorized or harmful actions are blocked rather than cleaned up afterward.

**2. How does an ai agent security architecture attack surface and defense model help?**
It forces you to inventory identity, prompts, memory, tools, connectors, credentials, data, and multi-step execution, then place a specific control at each trust boundary instead of relying on a single guardrail.

**3. Why validate an action plan before calling a provider?**
Providers execute with real privilege. Checking a typed plan first lets you enforce exact resource scope, simulate effects, require approval, and issue short-lived credentials only for the steps that pass.

**4. What makes a useful dry run and rollback test?**
A dry run projects state changes against a sandbox or fixture without side effects; a rollback test confirms a compensating action restores the baseline state. Any step lacking both should require approval or be denied.

**5. What does ai agent security governance require beyond code?**
Versioned, reviewed policy; clear ownership and segregation of duties; linked decision evidence; monitoring; a tested revocation and incident-response path; and control mapping done with qualified counsel in regulated settings.

<script type="application/ld+json">
{% raw %}
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is ai agent security testing?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is the practice of verifying an agent's identity, plan, tool calls, and data flows before and during execution so that unauthorized or harmful actions are blocked rather than cleaned up afterward."
      }
    },
    {
      "@type": "Question",
      "name": "How does an ai agent security architecture attack surface and defense model help?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It forces you to inventory identity, prompts, memory, tools, connectors, credentials, data, and multi-step execution, then place a specific control at each trust boundary instead of relying on a single guardrail."
      }
    },
    {
      "@type": "Question",
      "name": "Why validate an action plan before calling a provider?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Providers execute with real privilege. Checking a typed plan first lets you enforce exact resource scope, simulate effects, require approval, and issue short-lived credentials only for the steps that pass."
      }
    },
    {
      "@type": "Question",
      "name": "What makes a useful dry run and rollback test?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A dry run projects state changes against a sandbox or fixture without side effects; a rollback test confirms a compensating action restores the baseline state. Any step lacking both should require approval or be denied."
      }
    },
    {
      "@type": "Question",
      "name": "What does ai agent security governance require beyond code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Versioned, reviewed policy; clear ownership and segregation of duties; linked decision evidence; monitoring; a tested revocation and incident-response path; and control mapping done with qualified counsel in regulated settings."
      }
    }
  ]
}
{% endraw %}
</script>

## Further Reading

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — catalog of LLM and agentic application risks, including prompt injection and excessive agency.
- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework) — structured approach to governing, mapping, measuring, and managing AI risk.
- [Model Context Protocol documentation](https://modelcontextprotocol.io/) — current specification and authorization guidance for connector boundaries.

Check each source's current version before adopting it, as guidance in this space evolves quickly.

## Conclusion: Make Validation the Default

Reliable agent autonomy comes from provable constraints, not from better prompts alone. When you map the attack surface, put a policy boundary ahead of provider access, validate exact resources, dry-run and rollback-test risky plans, and keep credentials just-in-time and outside the runtime, **ai agent security testing** becomes a routine pre-execution gate instead of an emergency response. Start with one high-value workflow, fail closed on ambiguity, and expand from there.

If you are working through your own **ai agent security governance** design and want to compare approaches to delegated identity, approval checkpoints, and evidence trails, I'm happy to talk it through: [discuss your AI agent security architecture with AXEC.dev](https://cal.id/axec/demo?duration=30).