---
layout: home
title: slck-mediator
nav_order: 1
---

# slck-mediator

**Cross-language Mediator pattern framework** — TypeScript, Go, and Python.

{: .fs-6 .fw-300 }
CQRS dispatch · streaming · pub/sub notifications · 11-middleware pipeline · outbox · inbox · saga orchestration · integration event bus · full observability.

[Get Started](./installation){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/chandru415/slck-mediator){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## What is slck-mediator?

`slck-mediator` is an **event-driven platform kernel** built around the Mediator pattern. It provides a consistent, observable, and production-ready dispatch layer for your application — letting you focus on business logic instead of plumbing.

Inspired by [martinothamar/Mediator](https://github.com/martinothamar/Mediator) (.NET source-generator mediator).

---

## Feature Matrix

| Feature | TypeScript | Go | Python |
|---|:---:|:---:|:---:|
| `send` — command/query (1:1) | ✅ | ✅ | ✅ |
| `stream` — async streaming (1:1) | ✅ | ✅ | ✅ |
| `publish` — notifications (1:N) | ✅ | ✅ | ✅ |
| Build-time direct-dispatch generator | ✅ | ✅ | ✅ |
| 11-behaviour middleware pipeline | ✅ | ✅ | ✅ |
| Sequential & parallel publishers | ✅ | ✅ | ✅ |
| Outbox pattern (durable + dead-letter) | ✅ | ✅ | ✅ |
| Inbox / idempotent consumer | ✅ | ✅ | ✅ |
| Saga orchestration (LIFO compensation) | ✅ | ✅ | ✅ |
| Integration event bus (5 transports) | ✅ | ✅ | ✅ |
| Dispatch filters (pre/post hooks) | ✅ | ✅ | ✅ |
| Structured observability (log/metrics/trace) | ✅ | ✅ | ✅ |
| OpenTelemetry adapters | ✅ | ✅ | ✅ |
| SQL adapters (PostgreSQL, MSSQL) | ✅ | ✅ | ✅ |
| MongoDB adapters | ✅ | ✅ | ✅ |
| DI container | ✅ | ✅ | ✅ |
| Lifecycle host / background workers | ✅ | ✅ | ✅ |

---

## Architecture

```mermaid
flowchart TD
    subgraph Dispatch Modes
        direction LR
        S([send]) -->|1 handler| RH[RequestHandler]
        RH --> TResponse(["TResponse"])

        ST([stream]) -->|1 handler| SH[StreamHandler]
        SH --> Items(["AsyncIterable&lt;TItem&gt;"])

        P([publish]) -->|N handlers| NH1[Handler 1]
        P -->|N handlers| NH2[Handler 2]
        P -->|N handlers| NH3[Handler N]
    end
```

---

## Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Mediator
    participant F as DispatchFilter
    participant P as Middleware Pipeline
    participant H as Handler

    C->>M: send(request)
    M->>F: onBeforeDispatch()
    M->>P: Logging → Validation → … → Transaction
    P->>H: handle(request, ctx)
    H-->>P: response
    P-->>M: response
    M->>F: onAfterDispatch(response)
    M-->>C: response
```

---

## Middleware Pipeline

The 11 built-in behaviours wrap every handler in this order (outermost → innermost):

```mermaid
flowchart LR
    Req([Request]) --> L[1 Logging]
    L --> V[2 Validation]
    V --> A[3 Authorization]
    A --> Me[4 Metrics]
    Me --> RL[5 Rate Limit]
    RL --> Bu[6 Bulkhead]
    Bu --> Ca[7 Caching]
    Ca --> Re[8 Retry]
    Re --> Ti[9 Timeout]
    Ti --> CB[10 Circuit Breaker]
    CB --> Tx[11 Transaction]
    Tx --> H([Handler])
    style Req fill:#4a90d9,color:#fff
    style H fill:#27ae60,color:#fff
```

---

## Durable Infrastructure

```mermaid
flowchart LR
    H[Handler] -->|enqueue| OW[OutboxWriter]
    OW --> OS[(OutboxStore)]
    WK[OutboxWorker] -->|poll & publish| OS
    WK --> EB[[Event Bus]]

    EB -->|consume| IC[InboxConsumer]
    IC -->|idempotency check| IS[(InboxStore)]
    IS --> YH[Your Handler]

    subgraph Saga Orchestration
        SE[Start Event] --> SM[SagaManager]
        SM --> Step1[Step 1]
        Step1 --> Step2[Step 2]
        Step2 -->|failure| Comp["Compensate (LIFO)"]
    end
```

- **RuntimeMediator** — registry-based, dynamic handler resolution.
- **GeneratedMediator** — build-time generated direct-dispatch (no reflection, maximum performance).
