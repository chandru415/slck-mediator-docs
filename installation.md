---
layout: default
title: Installation
nav_order: 2
---

# Installation

{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## TypeScript / Node.js

**Requirements:** Node.js &ge; 22, TypeScript &ge; 5.0

```bash
npm install @slck/mediator
```

Import the core types:

```ts
import {
  RuntimeMediator,
  RequestBase,
  NotificationBase,
  ConsoleLogger,
  InMemoryMetrics,
  InMemoryTracer,
} from '@slck/mediator';
```

**Verify the installation:**

```ts
import { RuntimeMediator, ConsoleLogger, InMemoryMetrics, InMemoryTracer } from '@slck/mediator';

const logger  = new ConsoleLogger();
const metrics = new InMemoryMetrics();
const tracer  = new InMemoryTracer('app', logger, metrics);
const m       = new RuntimeMediator({ logger, metrics, tracer });

console.log('Mediator ready');
```

---

## Python

**Requirements:** Python &ge; 3.11

```bash
pip install slck-mediator
```

### Optional extras

| Extra | Contents |
|---|---|
| `otel` | OpenTelemetry OTLP exporter adapters |
| `sql` | SQLAlchemy + aiosqlite adapters for outbox, inbox, and saga |
| `mongo` | Motor (async MongoDB) adapters |
| `all` | All optional extras |
| `dev` | Test dependencies (`pytest`, `pytest-asyncio`) |

```bash
pip install "slck-mediator[otel,sql]"
pip install "slck-mediator[all]"
```

Import the core types:

```python
from mediator import (
    Mediator,
    Request,
    Notification,
    StreamRequest,
    ConsoleLogger,
    InMemoryMetrics,
    InMemoryTracer,
)
```

**Verify the installation:**

```python
from mediator import Mediator, ConsoleLogger

m = Mediator(logger=ConsoleLogger())
print("Mediator ready")
```

---

## Go

**Requirements:** Go &ge; 1.21

```bash
go get github.com/chandru415/slck-mediator/go/mediator@latest
```

{: .note }
The module path is `github.com/chandru415/slck-mediator/go/mediator`. Use this exact path in both `go get` and your import statements.

Import the framework package:

```go
import framework "github.com/chandru415/slck-mediator/go/mediator"
```

**Verify the installation:**

```go
package main

import (
    "fmt"
    framework "github.com/chandru415/slck-mediator/go/mediator"
)

func main() {
    m := framework.NewMediator(framework.Config{
        Logger: framework.ConsoleLogger{},
    })
    _ = m
    fmt.Println("Mediator ready")
}
```
