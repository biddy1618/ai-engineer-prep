# Context: GenAI Basics

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers the foundational GenAI concepts: how LLMs work, vector databases, embeddings, RAG pipelines, and the evolution to Agentic RAG.

## What You Need to Know

### Vector Databases
- **Purpose:** Store and search high-dimensional embeddings for similarity search
- **Options:** Pinecone (managed), Weaviate (open-source), pgvector (Postgres extension), Chroma (lightweight), FAISS (Facebook's library, in-memory)
- **Key concepts:** HNSW indexing, cosine similarity, dot product, L2 distance
- **Tradeoffs:** Managed vs self-hosted, scalability, filtering, hybrid search

### Embeddings
- Models: OpenAI ada-002/text-embedding-3, Cohere, sentence-transformers, BGE
- Chunking strategies: fixed-size, recursive, semantic, document-aware
- Chunk size tradeoffs: too small = no context, too large = diluted relevance
- Overlap between chunks

### RAG Pipeline
- **Ingestion:** Load → chunk → embed → store in vector DB
- **Retrieval:** Query embedding → similarity search → top-k results
- **Generation:** Stuff retrieved docs into prompt → LLM generates answer
- **Reranking:** Cross-encoder reranking (Cohere, BGE) to improve relevance
- **Advanced:** Hybrid search (keyword + vector), metadata filtering, multi-query

### Agentic RAG
- Agent decides WHEN and HOW to retrieve (vs always retrieving)
- Query planning: decompose complex queries into sub-queries
- Self-reflection: agent evaluates if retrieval was sufficient
- Iterative retrieval: retrieve → evaluate → retrieve more if needed
- Routing: agent chooses which data source to query

### RAG Evaluation
- **Faithfulness:** Is the answer grounded in retrieved context?
- **Relevance:** Are retrieved documents relevant to the query?
- **Context recall:** Did we retrieve all necessary information?
- Tools: RAGAS, DeepEval, custom LLM-as-judge

### LLM Fundamentals
- Transformer architecture, self-attention mechanism
- Tokenization (BPE, SentencePiece)
- Temperature, top-p, top-k sampling
- Context window, KV cache

## How to Use This File

Ask Claude to quiz you on RAG pipeline design, compare vector DBs, explain agentic RAG scenarios, or walk through embedding/chunking decisions.
