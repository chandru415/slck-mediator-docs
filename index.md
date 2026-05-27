---
layout: home
title: slck-mediator
nav_order: 1
---

# slck-mediator

A production-ready **Mediator pattern framework** for TypeScript, Go, and Python, providing a unified, observable dispatch layer for command/query separation, async streaming, and event-driven architectures.

{: .fs-6 .fw-300 }
Request dispatch &middot; async streaming &middot; notification fan-out &middot; 11-behaviour middleware pipeline &middot; transactional outbox &middot; idempotent inbox &middot; saga orchestration &middot; integration event bus

[Get Started](./installation){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/chandru415/slck-mediator){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## Overview

`slck-mediator` is an event-driven platform kernel built around the Mediator pattern. It decouples message producers from their handlers through a central dispatch layer, adding a configurable middleware pipeline, structured observability, and durable infrastructure primitives without coupling application code to any specific transport or persistence technology.

Inspired by [martinothamar/Mediator](https://github.com/martinothamar/Mediator), the .NET source-generator mediator.

| Language | Package | Install |
|---|---|---|
| TypeScript | `@slck/mediator` | `npm install @slck/mediator` |
| Python | `slck-mediator` | `pip install slck-mediator` |
| Go | `github.com/chandru415/slck-mediator/go/mediator` | `go get ...@latest` |

---

## Feature Matrix

### Core Dispatch

| Feature | TypeScript | Go | Python |
|---|:---:|:---:|:---:|
| `send` &mdash; command/query (1:1) | &#10003; | &#10003; | &#10003; |
| `stream` &mdash; async streaming (1:1) | &#10003; | &#10003; | &#10003; |
| `publish` &mdash; notifications (1:N) | &#10003; | &#10003; | &#10003; |
| Build-time direct-dispatch generator | &#10003; | &#10003; | &#10003; |
| Dispatch filters (pre/post hooks) | &#10003; | &#10003; | &#10003; |

### Middleware

| Feature | TypeScript | Go | Python |
|---|:---:|:---:|:---:|
| 11-behaviour middleware pipeline | &#10003; | &#10003; | &#10003; |
| Sequential and parallel publishers | &#10003; | &#10003; | &#10003; |

### Durable Infrastructure

| Feature | TypeScript | Go | Python |
|---|:---:|:---:|:---:|
| Transactional outbox + dead-letter queue | &#10003; | &#10003; | &#10003; |
| Idempotent inbox consumer | &#10003; | &#10003; | &#10003; |
| Saga orchestration with LIFO compensation | &#10003; | &#10003; | &#10003; |
| Integration event bus (5 transports) | &#10003; | &#10003; | &#10003; |

### Observability and Persistence

| Feature | TypeScript | Go | Python |
|---|:---:|:---:|:---:|
| Structured logging / metrics / tracing | &#10003; | &#10003; | &#10003; |
| OpenTelemetry adapters | &#10003; | &#10003; | &#10003; |
| SQL adapters (PostgreSQL, MSSQL) | &#10003; | &#10003; | &#10003; |
| MongoDB adapters | &#10003; | &#10003; | &#10003; |
| DI container | &#10003; | &#10003; | &#10003; |
| Lifecycle host and background workers | &#10003; | &#10003; | &#10003; |

---

## Dispatch Modes

Three dispatch modes cover all messaging patterns:

```mermaid
flowchart TD
    subgraph "Dispatch Modes"
        direction LR
        S([send]) -->|"1 : 1"| RH["RequestHandler"]
        RH --> TResponse(["TResponse"])
        ST([stream]) -->|"1 : 1"| SH["StreamHandler"]
        SH --> Items(["AsyncIterable&lt;TItem&gt;"])
        P([publish]) -->|"1 : N"| NH1["Handler A"]
        P --> NH2["Handler B"]
        P --> NH3["Handler C"]
    end
```

---

## Request Lifecycle

Every `send()` call passes through dispatch filters and the middleware pipeline before reaching the handler:

```mermaid
sequenceDiagram
    participant C as Caller
    participant M as Mediator
    participant F as DispatchFilter
    participant P as Middleware Pipeline
    participant H as Handler

    C->>M: send(request)
    M->>F: onBeforeDispatch(request)
    M->>P: enter pipeline
    P->>H: handle(request, ctx)
    H-->>P: response
    P-->>M: exit pipeline
    M->>F: onAfterDispatch(response)
    M-->>C: response
```

---

## Middleware Pipeline

Eleven built-in behaviours wrap every handler in Russian Doll order (outermost to innermost):

```mermaid
flowchart LR
    Req([Request]) --> L["1 Logging"]
    L --> V["2 Validation"]
    V --> A["3 Authorization"]
    A --> Me["4 Metrics"]
    Me --> RL["5 Rate Limit"]
    RL --> Bu["6 Bulkhead"]
    Bu --> Ca["7 Caching"]
    Ca --> Re["8 Retry"]
    Re --> Ti["9 Timeout"]
    Ti --> CB["10 Circuit Breaker"]
    CB --> Tx["11 Transaction"]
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
    WK[OutboxWorker] -->|poll and publish| OS
    WK --> EB[[Event Bus]]

    EB -->|consume| IC[InboxConsumer]
    IC -->|idempotency check| IS[(InboxStore)]
    IS --> YH[Your Handler]

    subgraph "Saga Orchestration"
        SE[Start] --> SM[SagaManager]
        SM --> Step1[Step 1]
        Step1 --> Step2[Step 2]
        Step2 -->|on failure| Comp["Compensate (LIFO)"]
    end
```

Two mediator variants are provided:

- **RuntimeMediator** &mdash; registry-based handler resolution via Map/dict lookups. Suitable for all use cases.
- **GeneratedMediator** &mdash; build-time generated direct-dispatch with no runtime reflection. Eliminates lookup overhead for latency-sensitive paths.
