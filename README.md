# CMC OS Architecture

**Public-safe architecture notes for CMC OS — a local-first agentic workflow control plane.**

CMC OS is my personal agentic workflow control plane for turning vague goals into structured work: design notes, Pipeline/Kanban work items, agent/tool execution, test and audit gates, and final reports with human escalation at risk or decision points.

This repository documents the architecture and design decisions behind the system. It intentionally does **not** expose private code, local paths, credentials, customer data, or personal automation secrets.

## Why this exists

Many AI agent demos stop at “the model answered.” CMC OS is focused on the operating layer around agents:

- converting ambiguous goals into structured work
- deciding which agent/tool/model should handle each step
- keeping human approval at high-risk decision points
- making outputs auditable and repeatable
- connecting local-first workflows to controlled tool interfaces
- keeping the system useful beyond a one-off chat session

## Current status

- **Implementation status:** active private/local build
- **Public status:** architecture documentation and sanitized examples
- **Primary use case:** agentic workflow control, orchestration, audit, and structured delivery
- **Target direction:** production-minded applied AI / field-engineering-style systems work

## Architecture at a glance

```mermaid
flowchart TD
    A[User goal / vague request] --> B[Intake & clarification]
    B --> C[Design note]
    C --> D[Pipeline / Kanban work items]
    D --> E[Agent & tool routing]
    E --> F1[Hermes Agent roles]
    E --> F2[Codex CLI]
    E --> F3[Local models]
    E --> F4[MCP tools]
    F1 --> G[Test gates]
    F2 --> G
    F3 --> G
    F4 --> G
    G --> H[Audit / review gate]
    H --> I{Risk or ambiguity?}
    I -->|Yes| J[Human escalation]
    I -->|No| K[Report / output]
    J --> K
    K --> L[Memory / trace / future context]
```

## Main components

### 1. Intake and clarification
The system starts from a rough or vague user goal and turns it into a clearer working objective. The goal is to reduce ambiguity before execution begins.

### 2. Design note
A short design artifact captures what should be built or changed, why it matters, assumptions, open questions, and success criteria.

### 3. Pipeline / Kanban work items
The design is broken into concrete tasks that can be routed to agents, tools, or human review.

### 4. Agent and tool execution
Execution can involve role-specialized agents, local models, Codex CLI, shell/system tools, or MCP-exposed workflows. The point is not to make agents act without limits, but to route the right work to the right capability.

### 5. Test and audit gates
Before output is accepted, the system checks whether the result is complete, safe enough, and aligned with the original intent. Higher-risk or unclear decisions escalate to a human.

### 6. Memory and traceability
The system keeps useful traces, reports, and context for future workflows while avoiding uncontrolled memory pollution.

## Design principles

- **Local-first by default** where it makes sense
- **Human approval at risk points** rather than full blind automation
- **Structured work over one-shot prompting**
- **Agent/tool routing instead of one model doing everything**
- **Auditability and repeatability** as core system requirements
- **Maintainable customization** rather than fragile one-off hacks

## Public artifacts in this repo

- [`docs/architecture.md`](docs/architecture.md) — detailed architecture overview
- [`docs/public-vs-private.md`](docs/public-vs-private.md) — what this repo exposes and what remains private
- [`docs/mcp-bridge.md`](docs/mcp-bridge.md) — public-safe MCP bridge design notes
- [`examples/sample-workflow-card.md`](examples/sample-workflow-card.md) — example of a sanitized workflow card
- [`examples/sample-audit-gate.md`](examples/sample-audit-gate.md) — example of an audit/review gate
- [`diagrams/cmc-os-architecture.mmd`](diagrams/cmc-os-architecture.mmd) — Mermaid architecture diagram

## What this demonstrates

This project demonstrates my work around:

- agentic AI workflow orchestration
- MCP/tool-calling design
- local/cloud AI workflow routing
- test and audit gates for AI-assisted work
- human-in-the-loop decision points
- architecture documentation for applied AI systems

## Related work

- [local-llm-lab](https://github.com/catalini82/local-llm-lab) — local/cloud LLM experimentation and evaluation notes
- [enterprise-ai-architecture-checklists](https://github.com/catalini82/enterprise-ai-architecture-checklists) — AI infrastructure and production-readiness checklists
- [hermes-agent-architecture](https://github.com/catalini82/hermes-agent-architecture) — role-based multi-agent and memory architecture notes

## Public/private boundary

This repository is intentionally a public architecture artifact. It does not include private implementation code, secrets, local environment paths, personal automation flows, customer information, or credentials.
