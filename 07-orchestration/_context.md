# Context: Orchestration

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers how to orchestrate AI workflows, observe AI systems in production, and understand emerging protocols for AI interoperability.

## What You Need to Know

### Workflow Orchestration
- Task queues: Celery, Redis Queue, SQS
- DAG-based: Airflow, Prefect, Dagster
- Event-driven: message brokers (Kafka, RabbitMQ, SNS/SQS)
- Step Functions (AWS), Durable Functions (Azure)

### AI Pipeline Orchestration
- Chaining LLM calls (sequential, parallel, conditional)
- Fallback strategies: model fallback (GPT-4 → Claude → Llama), retry with backoff
- Routing: model router based on task complexity/cost
- Streaming orchestration: real-time token streaming through pipeline
- Rate limiting and throttling

### Observability
- **Tracing:** End-to-end trace of LLM calls, tool invocations, retrieval steps
- **Logging:** Structured logging for AI pipelines, input/output capture
- **Monitoring:** Latency, token usage, cost tracking, error rates
- **Tools:** LangSmith, Phoenix (Arize), Langfuse, OpenTelemetry for LLMs
- Evaluation in production: online vs offline eval

### Protocols
- **MCP (Model Context Protocol):** Standardized way for LLMs to access tools/data sources. Client-server architecture. Anthropic-originated.
- **A2A (Agent-to-Agent):** Google's protocol for agent interoperability. Agent cards, task lifecycle.
- **ACP (Agent Communication Protocol):** IBM-backed. Standardized agent messaging.
- Why these matter: interoperability, ecosystem, avoid vendor lock-in

## How to Use This File

Ask Claude to quiz you on orchestration patterns, compare observability tools, explain protocol differences, or design production AI pipeline architectures.
