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

**Requirements:** Node.js ≥ 22

```bash
npm install @slck/mediator
```

```ts
import { RuntimeMediator, RequestBase, ConsoleLogger, InMemoryMetrics, InMemoryTracer } from '@slck/mediator';
```

---

## Python

**Requirements:** Python ≥ 3.11

```bash
pip install slck-mediator
```

With optional extras:

```bash
pip install "slck-mediator[otel]"     # OpenTelemetry adapters
pip install "slck-mediator[sql]"      # SQLAlchemy / aiosqlite adapters
pip install "slck-mediator[mongo]"    # Motor (MongoDB) adapters
pip install "slck-mediator[all]"      # All of the above
```

```python
from mediator import Mediator, Request, ConsoleLogger, InMemoryMetrics, InMemoryTracer
```

---

## Go

**Requirements:** Go ≥ 1.21

```bash
go get github.com/chandru415/slck-mediator-go/mediator@latest
```

```go
import framework "github.com/chandru415/slck-mediator-go/mediator"
```

{: .note }
The Go module lives in a [separate public repository](https://github.com/chandru415/slck-mediator-go) so it can be fetched with `go get` without authentication.

---

## Verifying the install

Run the built-in smoke test to confirm everything is wired correctly.

**TypeScript**
```bash
npm run build
npm test
```

**Python**
```bash
pip install "slck-mediator[dev]"
pytest
```

**Go**
```bash
go test ./mediator/...
```
