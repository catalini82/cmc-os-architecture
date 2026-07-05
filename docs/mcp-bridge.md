# MCP Bridge Design Notes

CMC OS includes a controlled MCP bridge concept for exposing selected local workflows to external clients.

## Goal

The goal is not to expose the full local system. The goal is to expose a small set of controlled workflows through a tool interface with clear boundaries.

## Public-safe conceptual flow

```mermaid
sequenceDiagram
    participant Client as External client
    participant MCP as MCP bridge
    participant Policy as Policy / allowlist
    participant CMC as CMC OS workflow
    participant Audit as Audit log

    Client->>MCP: tool call request
    MCP->>Policy: check allowed workflow and parameters
    Policy-->>MCP: allow / reject
    MCP->>CMC: execute selected workflow
    CMC->>Audit: write trace and result metadata
    CMC-->>MCP: structured result
    MCP-->>Client: response
```

## Boundary assumptions

- Only selected workflows are exposed.
- Tool names and parameters should be explicit and narrow.
- Risky actions should require human confirmation.
- Logs should capture request metadata and result status.
- Private local paths, secrets, and unrestricted shell access should never be exposed.

## Why this matters

MCP is useful because it gives AI clients a structured way to call tools. The architecture challenge is deciding what should be callable, what needs approval, and how to keep the tool boundary safe and understandable.
