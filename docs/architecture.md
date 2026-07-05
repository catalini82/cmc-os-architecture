# CMC OS Architecture

CMC OS is a local-first agentic workflow control plane. Its purpose is to convert ambiguous user goals into structured work that can be designed, executed, tested, audited, and reported.

## Problem statement

A single chat interface is useful, but it does not automatically create reliable work. Real agentic systems need structure around the model:

- goal clarification
- work decomposition
- routing to the right agents/tools
- test and review gates
- traceability
- human escalation for risk
- memory discipline

CMC OS is designed around that operating layer.

## Workflow lifecycle

1. **Goal intake** — capture the user request and clarify ambiguity.
2. **Design note** — define objective, assumptions, risks, constraints, and success criteria.
3. **Work breakdown** — create Pipeline/Kanban items from the design.
4. **Routing** — assign tasks to agents, local/cloud models, Codex CLI, or MCP tools.
5. **Execution** — perform the work in bounded steps.
6. **Test gate** — check whether the result works and matches the requirement.
7. **Audit gate** — review for risk, hidden side effects, quality, and completeness.
8. **Human escalation** — pause when a decision requires human judgment.
9. **Report** — produce a structured output and retain safe traces for future work.

## Core design idea

The important design choice is not “let agents do everything.” It is to make agent-assisted work structured enough to be repeatable and reviewable.

## Agent and tool routing

CMC OS can route work to different capabilities depending on task type:

- role-specialized agents for planning, coding, auditing, operations, or research
- local models for contained or privacy-sensitive work
- cloud models for high-ambiguity or high-context reasoning
- Codex CLI for repository-aware code assistance
- MCP tools for controlled workflow access

## Human escalation

Human escalation is triggered when:

- requirements are unclear
- security or data-risk boundaries are involved
- destructive actions are possible
- tool output conflicts with expected state
- the system cannot verify its own result
- the cost/latency trade-off needs explicit approval

## Operating principles

- Prefer structured workflows to one-shot prompts.
- Keep high-risk actions behind explicit review.
- Separate local/private implementation details from public architecture.
- Keep customization maintainable and understandable.
- Treat evaluation, auditing, and reporting as first-class parts of the system.
