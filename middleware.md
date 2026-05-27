---
layout: default
title: Middleware
nav_order: 6
---

# Middleware Pipeline

Every `send()`, `stream()`, and `publish()` call passes through the configured middleware stack in **Russian Doll** order — each middleware calls `next()` to continue or short-circuits by throwing/returning early.

```mermaid
flowchart LR
    subgraph "11 — Transaction"
      subgraph "10 — Circuit Breaker"
        subgraph "9 — Timeout"
          subgraph "8 — Retry"
            subgraph "7 — Caching"
              H([Handler])
            end
          end
        end
      end
    end
    Req([Request]) --> t11["1 Logging"]
    t11 --> t10["2 Validation"]
    t10 --> t9["..."] 
    t9 --> Transaction
    style Req fill:#4a90d9,color:#fff
    style H fill:#27ae60,color:#fff
```

---

## Ordering (outermost → innermost)

```mermaid
flowchart LR
    Req([Request]) --> L["1 Logging"]
    L --> V["2 Validation"]
    V --> A["3 Authorization"]
    A --> Me["4 Metrics"]
    Me --> RL["5 Rate Limit"]
    RL --> Bu["6 Bulkhead"]
    Bu --> Ca["7 Caching"]
    Ca --> Re["8 Retry"]
    Re --> Ti["9 Timeout"]
    Ti --> CB["10 Circuit Breaker"]
    CB --> Tx["11 Transaction"]
    Tx --> H([Handler])
    style Req fill:#4a90d9,color:#fff
    style H fill:#27ae60,color:#fff
    style Ca fill:#fff9c4
    style Re fill:#fce4ec
    style CB fill:#fce4ec
```

| # | Middleware | Purpose |
|---|---|---|
| 1 | **Logging** | Structured request/response logs |
| 2 | **Validation** | Validates request properties |
| 3 | **Authorization** | Checks caller permissions |
| 4 | **Metrics** | Increments counters and records durations |
| 5 | **Rate Limit** | Token-bucket per-key throttling |
| 6 | **Bulkhead** | Limits concurrent in-flight requests |
| 7 | **Caching** | Short-circuits repeated reads |
| 8 | **Retry** | Retries transient failures with back-off |
| 9 | **Timeout** | Cancels handlers that exceed a deadline |
| 10 | **Circuit Breaker** | Opens after consecutive failures |
| 11 | **Transaction** | Wraps handler in a unit-of-work |

## Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failures ≥ threshold
    Open --> HalfOpen : reset timeout elapsed
    HalfOpen --> Closed : probe request succeeds
    HalfOpen --> Open : probe request fails

    Closed : ✅ Closed\nAll requests pass through
    Open : ❌ Open\nAll requests rejected immediately
    HalfOpen : ⚠️ Half-Open\nOne probe request allowed
```

---

## Retry Back-off

```mermaid
sequenceDiagram
    participant C as Client
    participant R as RetryMiddleware
    participant H as Handler

    C->>R: send(request)
    R->>H: attempt 1
    H-->>R: TransientError
    Note over R: wait 100ms
    R->>H: attempt 2
    H-->>R: TransientError
    Note over R: wait 200ms
    R->>H: attempt 3
    H-->>R: success
    R-->>C: response
```

---

## TypeScript

```ts
import {
  LoggingMiddleware, ValidationMiddleware, AuthorizationMiddleware,
  MetricsMiddleware, RateLimitMiddleware, BulkheadMiddleware,
  CachingMiddleware, RetryMiddleware, TimeoutMiddleware,
  CircuitBreakerMiddleware, TransactionMiddleware, InMemoryTransactionManager,
} from '@slck/mediator';

m.registerPipeline(new LoggingMiddleware(logger));
m.registerPipeline(new ValidationMiddleware());
m.registerPipeline(new AuthorizationMiddleware());
m.registerPipeline(new MetricsMiddleware(metrics));
m.registerPipeline(new RateLimitMiddleware({ maxTokens: 100, refillRate: 10 }));
m.registerPipeline(new BulkheadMiddleware({ maxConcurrent: 20 }));
m.registerPipeline(new CachingMiddleware());
m.registerPipeline(new RetryMiddleware({ maxAttempts: 3, delayMs: 100 }));
m.registerPipeline(new TimeoutMiddleware(5_000));
m.registerPipeline(new CircuitBreakerMiddleware({ failureThreshold: 5 }));
m.registerPipeline(new TransactionMiddleware(new InMemoryTransactionManager()));
```

---

## Python

```python
from mediator import (
    LoggingMiddleware, ValidationMiddleware, AuthorizationMiddleware,
    MetricsMiddleware, RateLimitMiddleware, BulkheadMiddleware,
    CachingMiddleware, RetryMiddleware, TimeoutMiddleware,
    CircuitBreakerMiddleware, TransactionMiddleware, InMemoryTransactionManager,
)

m.register_pipeline(LoggingMiddleware(logger))
m.register_pipeline(ValidationMiddleware())
m.register_pipeline(AuthorizationMiddleware())
m.register_pipeline(MetricsMiddleware(metrics))
m.register_pipeline(RateLimitMiddleware(max_tokens=100, refill_rate=10))
m.register_pipeline(BulkheadMiddleware(max_concurrent=20))
m.register_pipeline(CachingMiddleware())
m.register_pipeline(RetryMiddleware(max_attempts=3, delay_ms=100))
m.register_pipeline(TimeoutMiddleware(timeout_ms=5_000))
m.register_pipeline(CircuitBreakerMiddleware(failure_threshold=5))
m.register_pipeline(TransactionMiddleware(InMemoryTransactionManager()))
```

---

## Retryable errors

Mark an error as retryable so the `RetryMiddleware` will catch and retry it:

**TypeScript**
```ts
import { TransientError } from '@slck/mediator';
throw new TransientError('database temporarily unavailable');
```

**Python**
```python
from mediator import TransientError
raise TransientError("database temporarily unavailable")
```
