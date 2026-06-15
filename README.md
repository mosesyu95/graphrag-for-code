# GraphRAG for Code

<p align="center">
  <b>Evidence-Driven Code Intelligence Platform</b><br/>
  Transform codebases into knowledge graphs with symbol resolution, protocol awareness, and evidence chains.
</p>

<p align="center">
  <i>Answer the questions that matter:</i><br/>
  <b>"What will break if I change this?"</b><br/>
  <b>"Why is this function called?"</b><br/>
  <b>"How should I implement this feature?"</b>
</p>

---

## Why GraphRAG for Code?

Most Code RAG systems work like this:

```text
Code
↓
Chunking
↓
Embedding
↓
Top-K Retrieval
↓
LLM Summary
```

This is great for answering:

> "What does this function do?"

But it struggles with questions such as:

- What APIs are affected if I modify `CreateOrder()`?
- Which downstream services consume this message?
- Which database tables are impacted?
- How does an error propagate back to the entry point?
- What components should I modify to implement a new feature?

GraphRAG for Code solves these problems by combining:

- Symbol-level static analysis
- Cross-service protocol graphs
- Evidence-backed call chains
- Vector retrieval
- LLM reasoning

---

# Key Features

## Evidence-Driven Call Graphs

Every call relationship includes evidence.

```text
OrderHandler.Create
↓
OrderService.CreateOrder
↓
InventoryClient.Deduct
```

Evidence:

```go
inventory.Deduct(ctx, req)
```

```text
line: 234
confidence: 1.0
resolution: module_import
```

No hallucinated function matching.

---

## Symbol Resolution

Two-pass resolution algorithm:

### Pass 1

Build symbol tables:

- functions
- methods
- imports
- packages

### Pass 2

Resolve call sites:

```text
service.CreateOrder(...)
↓
backend/service/order.CreateOrder
```

Supports confidence scoring.

---

## Protocol-Aware Graphs

Traditional code graphs stop at function calls.

GraphRAG for Code understands:

### APIs

```text
POST /orders
↓
OrderHandler.Create
```

### RPC

```text
OrderService
↓
Inventory RPC
↓
Inventory Service
```

### Message Queues

```text
Publisher
↓
Topic
↓
Consumer
```

### Cron Jobs

```text
Cron
↓
Job
↓
Handler
```

---

## Impact Analysis

Ask:

```text
What happens if I change CreateOrder()?
```

Get:

```text
Affected APIs:
POST /orders

Affected RPC:
Inventory.Deduct

Affected MQ:
order_created

Affected Tables:
orders
inventory

Evidence:
POST /orders
→ OrderHandler.Create
→ OrderService.CreateOrder
→ InventoryClient.Deduct
→ mq::order_created
```

---

## AI-Assisted Development Planning

Ask:

```text
Add coupon reservation support.
```

Get:

```text
Modules:
- Order Service
- Inventory Service
- Marketing Service

Suggested Changes:
- Add CouponReserve RPC
- Modify CreateOrder()
- Add coupon_reservations table
- Publish coupon_reserved event

Risk:
High
```

---

# Architecture

```text
Code Repository
        │
        ▼
    Parsers
        │
        ▼
   Resolvers
        │
        ▼
 Graph Builder
        │
        ▼
Knowledge Graph
(NetworkX + JSON)
        │
        ├──── Graph Queries
        │
        └──── Vector Store
               (ChromaDB)
                      │
                      ▼
            GraphRAG Retriever
                      │
                      ▼
                Code Agent
                      │
                      ▼
                 LLM Output
```

---

# Supported Languages

| Language | Parser | Resolution |
|----------|---------|------------|
| Go | Tree-sitter | ✓ |
| Python | Tree-sitter | ✓ |
| TypeScript | Tree-sitter | ✓ |
| Vue | Tree-sitter | Partial |
| Thrift | Regex | Protocol Extraction |
| Markdown | Regex | Documentation |

---

# Graph Schema

## Node Types

| Type | Example |
|--------|---------|
| Function | repo::path::symbol |
| Method | repo::path::Type.method |
| APIRoute | api::POST::/orders |
| RpcMethod | rpc::Inventory::Deduct |
| MessageTopic | mq::order_created |
| CronJob | cron::daily_sync |
| Table | table::orders |
| Package | package::backend/service |
| External | external::redis |

---

## Edge Types

| Edge | Meaning |
|--------|---------|
| CALLS | Function → Function |
| IMPORTS | Function → Package |
| EXPOSES_API | Route → Function |
| CALLS_API | Frontend → API |
| CALLS_RPC | Client → RPC |
| IMPLEMENTS_RPC | Server → RPC |
| PUBLISHES | Function → Topic |
| CONSUMES | Function → Topic |
| TRIGGERS | Cron → Function |
| READS_TABLE | Function → Table |
| WRITES_TABLE | Function → Table |

---

# Query Capabilities

## Call Chains

```bash
call-chain OrderService.CreateOrder
```

---

## API Tracing

```bash
api-of OrderService.CreateOrder
```

---

## Impact Analysis

```bash
trace-impact OrderService.CreateOrder
```

---

## Error Tracing

```text
inventory not enough
```

Trace back to:

```text
Error
↑
Service
↑
Handler
↑
API Entry Point
```

---

## Table Usage

```bash
table-usage orders
```

Find:

- Readers
- Writers

---

## Entry Point Discovery

```text
Who triggers this function?
```

Returns:

- API
- RPC
- MQ
- Cron

---

# Installation

```bash
git clone https://github.com/<your-org>/graphrag-for-code.git

cd graphrag-for-code

pip install -r requirements.txt
```

---

# Build Knowledge Graph

Full build:

```bash
python cli.py build --repo ./example
```

Incremental update:

```bash
python cli.py build --incremental
```

---

# Ask Questions

Single question:

```bash
python cli.py ask \
  "What APIs are affected by CreateOrder?"
```

Interactive chat:

```bash
python cli.py chat
```

---

# CLI Commands

| Command | Description |
|-----------|-------------|
| build | Build/update graph |
| ask | Single question |
| chat | Interactive chat |
| stats | Graph statistics |
| neighbors | Find neighbors |
| api | List APIs |
| search-api | Search APIs |
| call-chain | Trace call chain |
| table-usage | Find table usage |
| find-path | Find paths |
| api-of | Find related APIs |

---

# Design Principles

## Evidence First

Every relationship must be backed by evidence.

No guesswork.

---

## Separation of Responsibilities

```text
Parser
↓
Resolver
↓
Builder
↓
Queries
↓
Retriever
↓
Agent
```

---

## Protocols as First-Class Citizens

Protocols bridge services:

- RPC
- MQ
- Cron

---

## Confidence Matters

```text
1.0 → Exact Resolution
0.9 → Heuristic Inference
0.5 → Candidate Match
0.1 → External Placeholder
```

---

## Incremental by Default

Large repositories evolve continuously.

Only changed files are rebuilt.

---

# Roadmap

## Phase 1

Focus:

- Resolver Accuracy
- Impact Analysis
- Evidence Quality

Goal:

> Trace impact better than Cursor.

---

## Phase 2

Add:

- RPC Tracing
- MQ Tracing
- Cron Tracing
- Error Analysis

Goal:

> System-level dependency understanding.

---

## Phase 3

Add:

- Development Planning
- Module Summaries
- Architecture Assistance

Goal:

> Become an AI-powered engineering copilot.

---

## Phase 4

Productization:

- Web UI
- PR Impact Reports
- CI Integration

Goal:

> Integrate into real development workflows.

---

## Long-Term Vision

Combine:

```text
Static Analysis
+
Git History
+
Runtime Traces
+
LLM Reasoning
```

to build:

> An AI Architect grounded in real code evidence.

---

# What GraphRAG for Code Is NOT

It is NOT:

- Another chatbot for code
- A wrapper around embeddings
- A replacement for Cursor
- A fully autonomous coding agent

Instead, it is:

> A system that externalizes the dependency knowledge and change intuition that usually exist only inside senior engineers' heads.

---

# Contributing

Contributions are welcome.

Areas where help is especially valuable:

- Language parsers
- Symbol resolvers
- Performance optimization
- Protocol integrations
- Test datasets
- UI/Visualization

Please open an issue before large changes.

---

# License

MIT License.

See `LICENSE` for details.

---

# Citation

If you use GraphRAG for Code in research or publications, please cite:

```bibtex
@software{graphrag_for_code,
  title={GraphRAG for Code},
  author={<your name>},
  year={2026},
  url={https://github.com/<your-org>/graphrag-for-code}
}
```

---

# Final Thought

Most code intelligence tools answer:

> "What does this code do?"

GraphRAG for Code aims to answer:

> **"If I change this, what happens next—and why?"**