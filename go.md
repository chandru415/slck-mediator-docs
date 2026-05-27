---
layout: default
title: Go
nav_order: 5
---

# Go Guide

{: .note }
The Go module is in a **separate public repository** — `github.com/chandru415/slck-mediator-go` — so `go get` works without authentication.

```mermaid
flowchart TD
    subgraph Your Application
        CMD["CreateOrderCommand"] --> M[Mediator]
        QRY["GetOrderQuery"] --> M
        EVT["OrderCreatedEvent"] --> M
    end
    subgraph Framework
        M --> PL["Middleware Pipeline"]
        PL --> H1["RegisterRequestHandler"]
        PL --> H2["RegisterStreamHandler"]
        PL --> H3["RegisterNotificationHandler"]
    end
    H1 --> DB[(Database)]
    H1 --> EB[[Event Bus]]
    style M fill:#00ADD8,color:#fff
```

---

## Quick Start

```bash
go get github.com/chandru415/slck-mediator-go/mediator@latest
```

### 1. Define messages

```go
package orders

import framework "github.com/chandru415/slck-mediator-go/mediator"

// Command (returns a value)
type CreateOrderCommand struct {
    UserID string
    Amount float64
}

// Query
type GetOrderQuery struct {
    OrderID string
}
type GetOrderResult struct {
    OrderID string
    Status  string
}
```

### 2. Define handlers

```go
func HandleCreateOrder(ctx *framework.RequestContext, cmd CreateOrderCommand) (string, error) {
    orderID := "order-" + cmd.UserID
    ctx.Logger.Info("order.created", map[string]any{"order_id": orderID})
    return orderID, nil
}
```

### 3. Wire the mediator

```go
package main

import (
    "context"
    framework "github.com/chandru415/slck-mediator-go/mediator"
)

func main() {
    logger  := framework.ConsoleLogger{}
    metrics := framework.NewInMemoryMetrics()
    tracer  := framework.NewInMemoryTracer("my-service", logger, metrics)

    m := framework.NewMediator(framework.Config{
        Logger:  logger,
        Metrics: metrics,
        Tracer:  tracer,
    })

    framework.RegisterRequestHandler[CreateOrderCommand, string](m, HandleCreateOrder)

    orderID, err := framework.Send[string](m, context.Background(), CreateOrderCommand{
        UserID: "user-1",
        Amount: 99.99,
    })
    if err != nil {
        panic(err)
    }
    println(orderID)
}
```

---

## Code Generation (build-time dispatch)

Add a `//go:generate` directive to your entry point:

```go
//go:generate go run path/to/generate-mediator.go
```

Then run:

```bash
go generate ./...
```

Emits a `generated_mediator.go` with a direct type-switch dispatch table — zero reflection at runtime.

---

## Streaming

```go
framework.RegisterStreamHandler[CounterStreamQuery, int](m, func(ctx *framework.RequestContext, q CounterStreamQuery) (<-chan int, error) {
    ch := make(chan int)
    go func() {
        defer close(ch)
        for i := 0; i < q.Count; i++ {
            ch <- i
        }
    }()
    return ch, nil
})

ch, err := framework.Stream[int](m, context.Background(), CounterStreamQuery{Count: 10})
for item := range ch {
    fmt.Println(item)
}
```
