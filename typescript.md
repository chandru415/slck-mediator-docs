---
layout: default
title: TypeScript
nav_order: 3
has_children: true
---

# TypeScript Guide

`@slck/mediator` is a TypeScript-first mediator kernel for Node.js.  
The full API reference is in the [Developer Guide](https://github.com/chandru415/slck-mediator/blob/main/typescript/DEVELOPER_GUIDE.md).

```mermaid
sequenceDiagram
    participant C as Client
    participant M as RuntimeMediator
    participant P as Middleware Pipeline
    participant H as Handler

    C->>M: send(CreateOrderCommand)
    M->>P: Logging → Validation → Retry → Timeout
    P->>H: handle(cmd, ctx)
    H-->>P: &#123; orderId &#125;
    P-->>M: &#123; orderId &#125;
    M-->>C: &#123; orderId &#125;
```

---

## Quick Start

```bash
npm install @slck/mediator
```

### 1. Define messages

```ts
import { RequestBase, NotificationBase } from '@slck/mediator';

// Command (returns a value)
class CreateOrderCommand extends RequestBase<{ orderId: string }> {
  constructor(public readonly userId: string, public readonly amount: number) {
    super();
  }
}

// Event (fan-out to N handlers)
class OrderCreatedEvent extends NotificationBase {
  constructor(public readonly orderId: string) { super(); }
}
```

### 2. Define handlers

```ts
import type { RequestHandler, RequestContext } from '@slck/mediator';

class CreateOrderHandler implements RequestHandler<CreateOrderCommand, { orderId: string }> {
  async handle(cmd: CreateOrderCommand, ctx: RequestContext) {
    const orderId = crypto.randomUUID();
    ctx.logger.info('order.created', { orderId, userId: cmd.userId });
    return { orderId };
  }
}
```

### 3. Wire the mediator

```ts
import { RuntimeMediator, ConsoleLogger, InMemoryMetrics, InMemoryTracer } from '@slck/mediator';

const logger  = new ConsoleLogger();
const metrics = new InMemoryMetrics();
const tracer  = new InMemoryTracer('my-service', logger, metrics);

const m = new RuntimeMediator({ logger, metrics, tracer });
m.registerRequestHandler(CreateOrderCommand, new CreateOrderHandler());

// Dispatch
const { orderId } = await m.send(new CreateOrderCommand('user-1', 99.99));
```

### 4. Add middleware

```ts
import {
  LoggingMiddleware, ValidationMiddleware, RetryMiddleware, TimeoutMiddleware,
} from '@slck/mediator';

m.registerPipeline(new LoggingMiddleware(logger));
m.registerPipeline(new ValidationMiddleware());
m.registerPipeline(new RetryMiddleware({ maxAttempts: 3 }));
m.registerPipeline(new TimeoutMiddleware(5_000));
```

---

## Code Generation (build-time dispatch)

```mermaid
flowchart LR
    F1["src/features/orders.ts"] --> G
    F2["src/features/users.ts"] --> G
    G[generate-mediator.cjs] --> GM["generated-mediator.ts"]
    GM --> D{{"`if cmd instanceof CreateOrderCommand
    → CreateOrderHandler
    elif cmd instanceof GetUserQuery
    → GetUserHandler`"}}
    style GM fill:#e8f5e9
    style D fill:#fff9c4
```

Place your handlers in `src/features/*.ts` then run:

```bash
npm run generate   # emits src/example/generated-mediator.ts
```

The generated mediator uses direct `if/else` dispatch — no runtime Map lookups.

---

## Full Reference

See [DEVELOPER_GUIDE.md](https://github.com/chandru415/slck-mediator/blob/main/typescript/DEVELOPER_GUIDE.md) for:

- Streaming (`stream()`)
- Notifications / pub-sub (`publish()`)
- All 11 middleware behaviours
- Outbox, Inbox, Saga
- Integration Event Bus (Kafka, NATS, RabbitMQ, SQS)
- DI Container
- OpenTelemetry adapters
