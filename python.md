---
layout: default
title: Python
nav_order: 4
has_children: true
---

# Python Guide

`slck-mediator` is an asyncio-native mediator kernel for Python 3.11+.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Mediator
    participant P as Middleware Pipeline
    participant H as Handler

    C->>M: await m.send(CreateOrderCommand)
    M->>P: logging → validation → retry → timeout
    P->>H: create_order_handler(ctx, cmd)
    H-->>P: order_id
    P-->>M: order_id
    M-->>C: order_id
```

---

## Quick Start

```bash
pip install slck-mediator
```

### 1. Define messages

```python
from mediator import Request, Notification

class CreateOrderCommand(Request[str]):      # Request[TResponse]
    def __init__(self, user_id: str, amount: float) -> None:
        self.user_id = user_id
        self.amount = amount

class OrderCreatedEvent(Notification):
    def __init__(self, order_id: str) -> None:
        self.order_id = order_id
```

### 2. Define handlers

```python
from mediator.contracts import RequestContext

async def create_order_handler(ctx: RequestContext, cmd: CreateOrderCommand) -> str:
    order_id = f"order-{cmd.user_id}"
    ctx.logger.info("order.created", {"order_id": order_id})
    return order_id
```

### 3. Wire the mediator

```python
import asyncio
from mediator import Mediator, ConsoleLogger, InMemoryMetrics, InMemoryTracer

async def main() -> None:
    logger  = ConsoleLogger()
    metrics = InMemoryMetrics()
    tracer  = InMemoryTracer("my-service", logger, metrics)

    m = Mediator(logger=logger, metrics=metrics, tracer=tracer)
    m.register_request_handler(CreateOrderCommand, create_order_handler)

    order_id = await m.send(CreateOrderCommand("user-1", 99.99))
    print(order_id)

asyncio.run(main())
```

### 4. Add middleware

```python
from mediator import (
    LoggingMiddleware, ValidationMiddleware,
    RetryMiddleware, TimeoutMiddleware,
)

m.register_pipeline(LoggingMiddleware(logger))
m.register_pipeline(ValidationMiddleware())
m.register_pipeline(RetryMiddleware(max_attempts=3))
m.register_pipeline(TimeoutMiddleware(timeout_ms=5_000))
```

---

## Streaming

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Mediator
    participant H as StreamHandler

    C->>M: m.stream(CounterStream(10))
    M->>H: counter_handler(ctx, req)
    loop yield each item 0..9
        H-->>C: item
    end
```

```python
from mediator import StreamRequest

class CounterStream(StreamRequest[int]):
    def __init__(self, count: int) -> None:
        self.count = count

async def counter_handler(ctx, req: CounterStream):
    for i in range(req.count):
        yield i

m.register_stream_handler(CounterStream, counter_handler)

async for item in m.stream(CounterStream(10)):
    print(item)
```

---

## Notifications (pub/sub)

```mermaid
flowchart TD
    PUB["publish(OrderCreatedEvent)"] --> M[Mediator]
    M --> H1[EmailHandler]
    M --> H2[InventoryHandler]
    M --> H3[AuditHandler]
    style PUB fill:#4a90d9,color:#fff
```

```python
async def on_order_created(ctx, event: OrderCreatedEvent) -> None:
    print(f"Order created: {event.order_id}")

m.register_notification_handler(OrderCreatedEvent, on_order_created)
await m.publish(OrderCreatedEvent("order-42"))
```

---

## Code Generation (build-time dispatch)

```bash
python tools/generate_mediator.py
```

Emits a `generated_mediator.py` with direct `if/elif` dispatch — no dictionary lookups at runtime.

---

## Optional Extras

| Extra | Installs |
|---|---|
| `otel` | OpenTelemetry API + SDK adapters |
| `sql` | SQLAlchemy + aiosqlite adapters for outbox/inbox/saga |
| `mongo` | Motor (async MongoDB) adapters |
| `all` | All of the above |

```bash
pip install "slck-mediator[otel,sql]"
```
