# AI Engineer Interview Preparation

**Role:** Senior AI Engineer
**Goal:** Deep understanding of 7 core areas — concepts by heart, able to code fundamentals from scratch, ready for technical discussion.

## Project Structure

```
ai-engineer-prep/
├── README.md                         ← You are here. Master outline & progress.
├── cheatsheets/                      ← Dense one-pagers for printing. No fluff.
│
├── 01-core-software-engineering/
│   ├── _context.md                   ← Self-contained Claude audio context file
│   ├── concepts.md                   ← Theory, explanations, mental models
│   ├── questions.md                  ← Q&A for self-quizzing
│   └── sandbox/                      ← Practice code (write from scratch)
│
├── 02-ml-foundations/                  (same pattern)
├── 03-prompt-engineering/
├── 04-agentic-frameworks/
├── 05-cloud-stack/
├── 06-genai-basics/
├── 07-orchestration/
│
└── playground/                       ← Larger multi-topic experiments
```

### How to Use

- **Learning:** Work through `concepts.md` per topic. Fill in as you learn.
- **Practice:** Write code from scratch in `sandbox/` folders.
- **Self-quiz:** Use `questions.md` with collapsible answers.
- **Audio practice:** Copy `_context.md` to a Claude project for voice-based Q&A.
- **Print & review:** Use `cheatsheets/` for wall-hanging reference sheets.
- **Track progress:** Check off subtopics below as you complete them.

---

## Progress Tracker

### 1. Core Software Engineering
- [ ] 1.1 Python fundamentals (generators, decorators, context managers, typing, OOP, data structures, error handling)
- [ ] 1.2 Async Python (asyncio, async/await patterns)
- [ ] 1.3 REST API design (status codes, versioning, auth, pagination)
- [ ] 1.4 FastAPI (dependency injection, Pydantic, middleware, background tasks)
- [ ] 1.5 Flask (lightweight — key differences from FastAPI)
- [ ] 1.6 Unit testing (pytest, mocking, fixtures, parametrize)
- [ ] 1.7 AI app architecture patterns (microservices, event-driven, pipelines)
- [ ] 1.8 Design patterns for AI (chain of responsibility, strategy, observer, factory)
- [ ] 1.9 Dependency management (lightweight — pip, poetry, uv, venvs, pyproject.toml)

### 2. ML Foundations
- [ ] 2.1 ML lifecycle (data prep, training, evaluation, deployment, monitoring)
- [ ] 2.2 Model tuning (hyperparameters, fine-tuning LLMs, LoRA/QLoRA)
- [ ] 2.3 Evaluation metrics (precision, recall, F1, perplexity, BLEU/ROUGE)
- [ ] 2.4 MLOps basics (experiment tracking, model registry, CI/CD for ML)

### 3. Prompt Engineering
- [ ] 3.1 Prompting techniques (zero-shot, few-shot, CoT, ReAct)
- [ ] 3.2 System prompts & role design
- [ ] 3.3 Structured output (JSON mode, function calling, grammars)
- [ ] 3.4 Prompt optimization & evaluation
- [ ] 3.5 Guardrails & safety (content filtering, jailbreak prevention)

### 4. Agentic Frameworks
- [ ] 4.1 LangChain (chains, retrievers, output parsers, LCEL)
- [ ] 4.2 LangGraph (state machines, nodes, edges, conditional routing, checkpointing)
- [ ] 4.3 Semantic Kernel (plugins, planners, kernel functions)
- [ ] 4.4 Tool calling (function calling APIs, tool schemas, error handling)
- [ ] 4.5 Memory management (short-term, long-term, conversation buffer, summary)
- [ ] 4.6 Context engineering (window management, token budgeting, retrieval augmentation)
- [ ] 4.7 Multi-agent patterns (supervisor, swarm, hierarchical)

### 5. Cloud Stack
- [ ] 5.1 AWS AI services (Bedrock, SageMaker, Lambda for AI)
- [ ] 5.2 Azure AI (Azure OpenAI, AI Foundry, Cognitive Services)
- [ ] 5.3 GCP AI (Vertex AI, Gemini API)
- [ ] 5.4 Containerized AI deployment (Docker, ECS/EKS, AKS)
- [ ] 5.5 Infrastructure as Code for AI services (Terraform/CloudFormation)
- [ ] 5.6 Cost optimization & scaling strategies

### 6. GenAI Basics
- [ ] 6.1 Vector databases (Pinecone, Weaviate, pgvector, Chroma, FAISS)
- [ ] 6.2 Embeddings (models, chunking strategies, similarity search)
- [ ] 6.3 RAG pipeline (ingestion, retrieval, generation, reranking)
- [ ] 6.4 Agentic RAG (dynamic retrieval, query planning, self-reflection)
- [ ] 6.5 RAG evaluation (faithfulness, relevance, context recall)
- [ ] 6.6 LLM fundamentals (transformers, attention, tokenization, temperature)

### 7. Orchestration
- [ ] 7.1 Workflow orchestration (task queues, DAGs, event-driven)
- [ ] 7.2 AI pipeline orchestration (chaining LLM calls, fallbacks, retries)
- [ ] 7.3 Observability (tracing, logging, LLM monitoring — LangSmith, Phoenix)
- [ ] 7.4 Protocols (MCP, A2A, ACP)
