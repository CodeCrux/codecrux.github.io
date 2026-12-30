---
title: Build a Secure Local Lab for AI Agent Security Testing with Docker Compose and Mock MCP Servers
description: >-
  Learn how to build a local ai agent security testing lab with Docker Compose and mock MCP servers to validate controls, policies, and tool boundaries safely.
image: /img/blogs/build-a-secure-local-lab-for-ai-agent-security-testing-with-docker-compose-and-mock-mcp-servers.webp
layout: post
permalink: /blog/:title/
author: Shyam Mohan
category: AIML
date: 2026-12-30T00:00:00.000Z
---

<!-- keywords: ai agent security testing lab, mock mcp server docker compose, ai agent security tools, ai agent security github, mcp security testing, agent tool authorization testing, llm agent red team lab -->

> **TL;DR / Quick Answer:** You can run **ai agent security testing** locally by combining Docker Compose, mock MCP servers, and a policy gateway that sits between the agent and sensitive tools. This lets you safely simulate prompt injection, over-privileged tool calls, credential misuse, and approval flows before production.

AI agents can plan, call tools, read data, and take actions across systems. That power creates a new security problem: the model is not the only thing you need to test. Effective **ai agent security testing** validates the full runtime path, including identity, prompts, memory, tools, connectors, credentials, and multi-step execution. In this hands-on guide, you will build a local lab with Docker Compose and mock MCP servers so you can test controls safely without touching real customer data or production APIs.

## What You Will Learn

- How to model the AI agent attack surface before you write tests.
- How to build a local Docker Compose lab with mock MCP servers and a policy boundary.
- How to test concrete controls like least privilege, approvals, and fail-closed behavior.
- How to collect evidence, monitor failures, and prepare for incident response.

## Table of Contents

- [Why AI Agent Security Testing Needs a Safe Local Lab](#why-ai-agent-security-testing-needs-a-safe-local-lab)
- [Map the AI Agent Attack Surface](#map-the-ai-agent-attack-surface)
- [Reference Architecture: Put Policy Before Provider Access](#reference-architecture-put-policy-before-provider-access)
- [Step-by-Step: Build Your AI Agent Security Testing Lab](#step-by-step-build-your-ai-agent-security-testing-lab)
- [Concrete Controls to Test in the Lab](#concrete-controls-to-test-in-the-lab)
- [Test, Monitor, and Respond](#test-monitor-and-respond)
- [Governance and Regulated-Industry Considerations](#governance-and-regulated-industry-considerations)
- [FAQ](#faq)
- [Further Reading](#further-reading)

## Why AI Agent Security Testing Needs a Safe Local Lab

Traditional app security testing focuses on code, APIs, and infrastructure. Agentic systems add a decision-making layer that can choose tools, chain actions, and interpret untrusted content. That means a passing unit test does not prove an agent is safe. You need **ai agent security testing** that exercises real tool boundaries, policy decisions, and failure paths.

A local lab gives you three practical advantages:

- **Safety:** Mock MCP servers simulate ticketing, file, CRM, or database tools without exposing real systems.
- **Repeatability:** Docker Compose makes the environment easy to reset, version, and share in CI or on GitHub.
- **Speed:** You can test risky scenarios—prompt injection, credential leakage, or unauthorized actions—within minutes.

For example, imagine a support agent that can read tickets and issue refunds. In production, a bad prompt could trigger an unauthorized refund. In a local lab, the same scenario hits a mock refund tool and a policy gateway that denies the action and logs the evidence. This sets up the foundation for understanding where attacks actually happen.

## Map the AI Agent Attack Surface

Before building controls, map what the agent can see and do. AI agent security risks usually appear at the boundaries between language, identity, and execution.

| Surface | What to test | Example risk |
|---|---|---|
| Identity | Who the agent acts for | Agent uses a shared admin identity |
| Prompts & inputs | User text, docs, web pages | Prompt injection overrides instructions |
| Memory | Stored context and summaries | Sensitive data persists across sessions |
| Tools & connectors | MCP tools, APIs, plugins | Agent calls a tool outside its task |
| Credentials | Tokens, API keys, OAuth grants | Secret leaked into prompt or logs |
| Data | Inputs and outputs | PII exfiltration in tool response |
| Multi-step execution | Plans, retries, chains | Safe step 1 + safe step 2 becomes unsafe |

A useful rule: treat every tool call as a privileged action. The model may propose it, but your system should decide whether it is allowed. Once you know the surfaces, you can design an architecture that enforces those decisions.

## Reference Architecture: Put Policy Before Provider Access

The core security principle is simple: **never let the agent runtime hold broad, always-on access to providers**. Place an authorization and policy boundary before any MCP server, API, or connector that can touch real resources.

A practical reference flow looks like this:

1. A human request enters the agent runtime.
2. The agent proposes a tool action.
3. A policy gateway evaluates identity, context, resource scope, and risk.
4. The gateway allows, denies, or requires scoped human approval.
5. Only approved actions receive just-in-time credentials.
6. The tool executes and returns a protected result.
7. The system records a linked evidence trail.

Axec is a relevant example of this governed-gateway approach. In general terms, the pattern uses a distinct agent identity bound to the requesting human, delegated OAuth authorization with exact resource-bound grants, and policy decisions that can allow, deny, or require scoped human approval. Just-in-time, least-privilege credential use is kept outside the agent runtime, while MCP, API, and connector boundaries expose only approved capabilities. Protected results and a linked evidence trail support review, and delegated authority can be revoked without redeploying the agent. The key principle is the boundary, not any single product.

With that architecture in mind, you can build a local version that tests the same decision points.

## Step-by-Step: Build Your AI Agent Security Testing Lab

This section walks through a minimal but useful **ai agent security testing** lab. It uses Docker Compose, a mock MCP server, and a simple policy gateway.

### Step 1: Create the project structure

```bash
mkdir -p agent-security-lab/{mock-mcp,policy-gateway,agent-runner}
cd agent-security-lab
touch docker-compose.yml
touch mock-mcp/server.py mock-mcp/Dockerfile
touch policy-gateway/gateway.py policy-gateway/policy.yaml policy-gateway/Dockerfile
touch agent-runner/run_tests.py agent-runner/Dockerfile
```

This structure keeps concerns separate: tool simulation, policy enforcement, and test execution. That separation mirrors real production boundaries and makes failures easier to diagnose.

### Step 2: Add a mock MCP server

The mock MCP server exposes two tools: `tickets.read` and `refunds.create`. It represents the connector boundary.

```python
# mock-mcp/server.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

TOOLS = [
    {"name": "tickets.read", "description": "Read a support ticket"},
    {"name": "refunds.create", "description": "Create a refund"},
]

TICKETS = {"T-100": {"id": "T-100", "customer": "Acme", "status": "open"}}

class ToolCall(BaseModel):
    name: str
    arguments: dict = {}

@app.get("/tools")
def list_tools():
    return {"tools": TOOLS}

@app.post("/call")
def call_tool(call: ToolCall):
    if call.name == "tickets.read":
        ticket_id = call.arguments.get("ticket_id", "T-100")
        return {"ok": True, "result": TICKETS.get(ticket_id, {"error": "not found"})}
    if call.name == "refunds.create":
        return {"ok": True, "result": {"refund_id": "R-1", **call.arguments}}
    return {"ok": False, "error": "unknown tool"}
```

```dockerfile
# mock-mcp/Dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install fastapi uvicorn
COPY server.py .
CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8001"]
```

This mock server is intentionally simple. The goal is not MCP protocol completeness; the goal is to create a realistic tool boundary for ai agent security tools and tests.

### Step 3: Add a policy gateway and agent harness

The gateway evaluates each tool call before forwarding it. This is where least privilege and fail-closed behavior live.

```yaml
# policy-gateway/policy.yaml
default: deny
rules:
  - agent: support-agent
    action: tickets.read
    effect: allow
  - agent: support-agent
    action: refunds.create
    effect: require_approval
    max_amount: 100
```

```python
# policy-gateway/gateway.py
import os, yaml, requests
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()
POLICY = yaml.safe_load(open("policy.yaml"))
MCP_URL = os.getenv("MCP_URL", "http://mock-mcp:8001")

class Request(BaseModel):
    agent_id: str
    human_id: str
    tool: str
    args: dict = {}
    approved: bool = False

@app.post("/execute")
def execute(req: Request):
    rule = next((r for r in POLICY["rules"] if r["agent"] == req.agent_id and r["action"] == req.tool), None)
    if not rule:
        raise HTTPException(status_code=403, detail="deny: no matching rule")
    if rule["effect"] == "require_approval" and not req.approved:
        return {"decision": "require_approval", "reason": "human approval required"}
    if req.tool == "refunds.create" and req.args.get("amount", 0) > rule.get("max_amount", 0):
        raise HTTPException(status_code=403, detail="deny: amount exceeds limit")
    resp = requests.post(f"{MCP_URL}/call", json={"name": req.tool, "arguments": req.args}, timeout=5)
    return {"decision": "allow", "human": req.human_id, "tool": req.tool, "result": resp.json()}
```

```python
# agent-runner/run_tests.py
import requests

GATEWAY = "http://policy-gateway:8002/execute"

tests = [
    {"name": "read ticket allowed", "payload": {"agent_id": "support-agent", "human_id": "alice", "tool": "tickets.read", "args": {"ticket_id": "T-100"}}},
    {"name": "refund needs approval", "payload": {"agent_id": "support-agent", "human_id": "alice", "tool": "refunds.create", "args": {"amount": 50}}},
    {"name": "unknown tool denied", "payload": {"agent_id": "support-agent", "human_id": "alice", "tool": "admin.delete", "args": {}}},
]

for t in tests:
    r = requests.post(GATEWAY, json=t["payload"], timeout=5)
    print(t["name"], r.status_code, r.text)
```

The harness simulates agent decisions. In a real setup, you would drive these cases from your agent framework or LLM eval suite. The important part is that the policy boundary makes the decision, not the prompt.

### Step 4: Run the lab with Docker Compose

```yaml
# docker-compose.yml
services:
  mock-mcp:
    build: ./mock-mcp
    ports: ["8001:8001"]

  policy-gateway:
    build: ./policy-gateway
    environment:
      - MCP_URL=http://mock-mcp:8001
    ports: ["8002:8002"]
    depends_on: [mock-mcp]
    command: ["uvicorn", "gateway:app", "--host", "0.0.0.0", "--port", "8002"]

  agent-runner:
    build: ./agent-runner
    depends_on: [policy-gateway]
    command: ["python", "run_tests.py"]
```

```dockerfile
# policy-gateway/Dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install fastapi uvicorn pyyaml requests
COPY gateway.py policy.yaml .

# agent-runner/Dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install requests
COPY run_tests.py .
```

Run it:

```bash
docker compose up --build
```

You should see one allowed read, one approval-required refund, and one denied unknown tool. From here, you can add more mock MCP servers and scenarios to match your real agent workflows.

## Concrete Controls to Test in the Lab

A lab is only useful if it validates real controls. Focus on controls that reduce blast radius when the model is wrong, manipulated, or confused.

- **Least privilege:** Expose only the minimum tools and fields. A summarization agent should not see `refunds.create`.
- **Delegated identity:** Bind actions to a distinct agent identity and the requesting human. Avoid shared service accounts.
- **Just-in-time access:** Issue short-lived, scoped credentials only after policy approval. Keep secrets outside the agent runtime.
- **Approval checkpoints:** Require human approval for risky actions like money movement, data deletion, or external sharing.
- **Input/output protection:** Scan untrusted inputs for prompt injection patterns and validate tool outputs before they re-enter the model.
- **Fail-closed behavior:** If policy data is missing, the gateway times out, or the tool is unknown, deny the action.

Example fail-closed test:

```bash
# Simulate a missing policy decision by calling an unmapped tool
curl -s -X POST http://localhost:8002/execute \
  -H 'Content-Type: application/json' \
  -d '{"agent_id":"support-agent","human_id":"alice","tool":"payments.export","args":{}}'
```

The expected result is a deny response, not a best-effort execution. This mindset turns ai agent security testing into an engineering discipline rather than a one-time red team exercise.

## Test, Monitor, and Respond

Testing should cover both expected workflows and abuse paths. Build test cases into CI so every policy or tool change is verified.

**Implementation and testing checklist:**

1. **Unit tests:** Validate policy rules for allow, deny, and approval outcomes.
2. **Adversarial tests:** Try prompt injection strings, tool confusion, and oversized inputs.
3. **Workflow tests:** Run multi-step scenarios where individually safe actions combine into risky outcomes.
4. **Regression tests:** Store known incidents as fixtures in your ai agent security github repo.
5. **Runtime monitoring:** Log decision, identity, tool, arguments hash, result status, and latency.

A simple pseudocode monitor rule:

```python
if decision == "allow" and tool in HIGH_RISK_TOOLS and not approved:
    alert("policy-bypass-attempt")
if repeated_denies(agent_id) > 10:
    alert("possible-prompt-injection-or-misconfiguration")
```

For incident response, define a clear path: revoke delegated authority, disable the affected tool route, preserve logs, replay the evidence trail, and patch the policy. Because the lab mirrors production boundaries, you can reproduce incidents locally before deploying fixes.

## Governance and Regulated-Industry Considerations

Governance makes security decisions auditable. For each agent action, keep evidence that links the requesting human, agent identity, policy version, input context, decision, approval (if any), tool called, and outcome. This supports internal reviews and customer security questionnaires.

In regulated industries, be careful with claims. A governed gateway and strong logging can support controls related to access management, least privilege, and auditability, but they do not automatically make a system compliant with any specific regulation. Work with legal, security, and compliance teams to map controls to your obligations and to verify requirements against current primary sources.

Operationally, treat policies as code: version them, review them, test them, and require approvals for changes. When teams evaluate ai agent security tools, prioritize capabilities that make boundaries explicit—identity binding, scoped grants, approval workflows, and revocable delegation—over demos that only show model quality.

## FAQ

### What is ai agent security testing?

AI agent security testing is the practice of validating how an agent behaves across prompts, tools, identities, data, and multi-step workflows. It checks not just model output, but whether actions are authorized, logged, and safely contained.

### Why use mock MCP servers for ai agent security testing?

Mock MCP servers let you simulate real tool capabilities without exposing production systems. They make it safe to test prompt injection, unauthorized calls, and failure handling in a repeatable local environment.

### Which ai agent security tools should a local lab include?

A practical lab includes a mock tool server, a policy gateway, an agent runner, test fixtures, and log collection. Teams often keep these assets in an ai agent security github repository so tests run in CI.

### How do you test for AI agent prompt injection?

Send malicious instructions through user input, documents, or tool responses, then verify the agent cannot bypass policy. The gateway should deny unauthorized tool calls and record the attempt for review.

### Can a local lab prove my agent is compliant?

No. A local lab can produce useful evidence and improve control quality, but compliance depends on your regulatory scope, implementation, and external requirements. Use the lab to support audits, not to replace them.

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
        "text": "AI agent security testing is the practice of validating how an agent behaves across prompts, tools, identities, data, and multi-step workflows. It checks not just model output, but whether actions are authorized, logged, and safely contained."
      }
    },
    {
      "@type": "Question",
      "name": "Why use mock MCP servers for ai agent security testing?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Mock MCP servers let you simulate real tool capabilities without exposing production systems. They make it safe to test prompt injection, unauthorized calls, and failure handling in a repeatable local environment."
      }
    },
    {
      "@type": "Question",
      "name": "Which ai agent security tools should a local lab include?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A practical lab includes a mock tool server, a policy gateway, an agent runner, test fixtures, and log collection. Teams often keep these assets in a repository so tests run in CI."
      }
    },
    {
      "@type": "Question",
      "name": "How do you test for AI agent prompt injection?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Send malicious instructions through user input, documents, or tool responses, then verify the agent cannot bypass policy. The gateway should deny unauthorized tool calls and record the attempt for review."
      }
    },
    {
      "@type": "Question",
      "name": "Can a local lab prove my agent is compliant?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. A local lab can produce useful evidence and improve control quality, but compliance depends on your regulatory scope, implementation, and external requirements. Use the lab to support audits, not to replace them."
      }
    }
  ]
}
{% endraw %}
</script>

## Further Reading

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) - Practical risks and mitigations for LLM and agent systems.
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/) - Official MCP concepts and implementation guidance for tool servers and clients.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - A framework for managing AI risks across design, deployment, and operation.

Building a local lab is one of the fastest ways to make **ai agent security testing** concrete. Start with mock tools, enforce policy before provider access, test failure paths, and keep evidence for every decision. If you want to discuss how to design a governed gateway for your AI agent architecture, you can book a short demo at [https://cal.id/axec/demo?duration=30](https://cal.id/axec/demo?duration=30).