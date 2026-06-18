# Context: Agentic Frameworks

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This is a critical topic — agentic AI is the core of the role. You need to know frameworks, concepts, and be able to design agent architectures.

## What You Need to Know

### LangChain
- Core abstractions: chains, retrievers, output parsers, document loaders
- LCEL (LangChain Expression Language): pipe syntax, runnables, streaming
- When to use LangChain vs going framework-free

### LangGraph
- State machines for agent workflows
- Nodes (functions), edges (transitions), conditional routing
- State schema, reducers, checkpointing (persistence)
- Human-in-the-loop patterns
- Subgraphs, parallel execution

### Semantic Kernel
- Microsoft's framework: plugins, kernel functions, planners
- Integration with Azure OpenAI
- Comparison with LangChain/LangGraph

### Tool Calling
- Function calling API (OpenAI, Anthropic, etc.)
- Tool schema definition (JSON Schema)
- Error handling, retries, tool result parsing
- Parallel tool calls, forced tool use

### Memory Management
- Short-term: conversation buffer, sliding window
- Long-term: vector store-backed memory, summary memory
- Memory types: episodic, semantic, procedural
- Zep, Mem0, custom implementations

### Context Engineering
- Token budget management
- Context window optimization
- Dynamic context assembly (what goes in, what stays out)
- Retrieval-augmented context

### Multi-Agent Patterns
- Supervisor: one agent routes to specialized agents
- Swarm: peer agents hand off to each other
- Hierarchical: tree of agents with delegation
- Debate/critique patterns

## How to Use This File

Ask Claude to quiz you on framework specifics, have you design agent architectures for given scenarios, compare frameworks, or explain multi-agent patterns with diagrams.
