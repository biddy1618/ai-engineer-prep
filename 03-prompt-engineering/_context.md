# Context: Prompt Engineering

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers how to effectively design, optimize, and evaluate prompts for LLMs — a core daily skill for AI engineers.

## What You Need to Know

### Prompting Techniques
- **Zero-shot:** No examples, just instruction
- **Few-shot:** Provide examples to guide the model
- **Chain of Thought (CoT):** "Think step by step" — forces reasoning
- **ReAct:** Reasoning + Acting — interleave thought and tool use
- **Self-consistency:** Sample multiple CoT paths, take majority vote
- **Tree of Thoughts:** Explore multiple reasoning branches

### System Prompts & Role Design
- Setting persona, constraints, output format
- Instruction hierarchy and priority
- Multi-turn conversation design

### Structured Output
- JSON mode, function/tool calling schemas
- Grammar-constrained generation
- Pydantic + instructor pattern for typed outputs

### Prompt Optimization & Evaluation
- Iterative prompt refinement
- A/B testing prompts
- Automated evaluation (LLM-as-judge, rubric scoring)
- DSPy for programmatic prompt optimization

### Guardrails & Safety
- Input/output content filtering
- Jailbreak prevention techniques
- Constitutional AI concepts
- Prompt injection detection and mitigation

## How to Use This File

Ask Claude to quiz you, have you design prompts for specific tasks, critique your prompt designs, or walk through optimization scenarios.
