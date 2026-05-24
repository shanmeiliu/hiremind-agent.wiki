
Go is actually a very strong choice for this project, especially for the backend.

And honestly, for your portfolio direction (backend + AI infrastructure + systems), Go may look even better than another FastAPI project.

A very realistic production architecture would be:

```text id="u2j7pz"
Chrome Extension (React)
        ↓
Go API Backend
        ↓
Agent Service Layer
        ↓
LLM Providers
        ↓
Postgres + pgvector
```

The main question is:

```text id="8a2g5n"
Where should LangGraph/LangChain live?
```

Because those ecosystems are Python-first.

So there are 3 realistic architectures.

---

# Option 1 — Pure Go (Recommended Long-Term)

Backend entirely in Go.

Use:

* Gin
* Fiber
* Echo
* Chi

Instead of LangGraph:

* build your own lightweight workflow engine

Example:

```text id="7ef2ow"
JobParserAgent
    ↓
ResumeMatcherAgent
    ↓
ScoringAgent
    ↓
RecommendationAgent
```

This is actually very production-like.

Many companies eventually move away from LangChain orchestration and implement simpler internal orchestration.

Advantages:

* fast
* lightweight
* concurrency
* cleaner deployment
* easier scaling
* strong resume signal for backend/system roles

Disadvantage:

* less direct "LangGraph experience"

---

# Option 2 — Hybrid Go + Python (Probably Best)

This is what many real AI companies do.

```text id="e7x1xs"
Go Backend
    ↓
Python AI Agent Service
    ↓
LLMs / LangGraph
```

Go handles:

* APIs
* auth
* websocket/SSE
* DB
* queues
* concurrency
* ingestion

Python handles:

* LangGraph
* LangChain
* embeddings
* AI workflows

This architecture looks VERY strong on resumes.

Example:

```text id="s9jq8y"
frontend-extension/
backend-go/
agent-service-python/
postgres/
```

This is probably the most realistic architecture if your goal is:

* production engineering credibility
* AI engineering credibility

---

# Option 3 — Pure Python

Fastest MVP.

But since you already have:

* Go RAG projects
* backend/system interests
* infra interests

I think pure Python is less differentiated for you.

---

For your style, I would personally do:

```text id="31v6ht"
Go backend
Python LangGraph agent service
React extension
Postgres + pgvector
```

Because then you can talk about:

* distributed AI systems
* microservice boundaries
* async job processing
* language interoperability
* AI orchestration
* scalable backend design

Very resume-friendly.

---

A strong architecture:

```text id="b7u9bq"
Chrome Extension
        ↓
Go Gateway API
        ↓
Job Queue
        ↓
Python Agent Service
        ↓
LLM Providers
        ↓
Postgres + pgvector
```

Then later:

```text id="3hnv2h"
Redis Streams / Kafka
worker pools
reranking
embedding pipelines
evaluation pipelines
```

That starts looking like a real AI platform rather than just a toy extension.

And for interviews, this is gold because you can discuss:

* why Go for concurrency
* why Python for AI ecosystem
* service boundaries
* queue design
* latency optimization
* caching
* retry/failure handling
* AI workflow orchestration
* human-in-the-loop systems

This project can become very impressive if scoped properly.
