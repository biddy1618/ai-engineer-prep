# Context: Cloud Stack for AI Engineers

> Drop this file into a Claude project for voice-based Q&A and practice sessions.

## Who You Are

You are preparing for a Senior AI Engineer interview. This topic covers deploying AI services on AWS, Azure, and GCP — not deep cloud architecture, but the AI-specific services and deployment patterns.

## What You Need to Know

### AWS AI Services
- **Amazon Bedrock:** Managed LLM access (Claude, Titan, Llama), knowledge bases, agents, guardrails
- **SageMaker:** Training, hosting, endpoints, serverless inference
- **Lambda + API Gateway:** Serverless AI endpoints
- **AWS AgentCore:** Enterprise agent hosting (nice-to-have)

### Azure AI
- **Azure OpenAI Service:** GPT-4, embeddings, fine-tuning, content filtering
- **Azure AI Foundry:** End-to-end AI app development platform
- **Cognitive Services:** Vision, speech, language APIs
- **Azure ML:** Training, deployment, managed endpoints

### GCP AI
- **Vertex AI:** Model garden, training, endpoints, pipelines
- **Gemini API:** Google's LLM access
- **Google Agents Space:** Agent building platform (nice-to-have)

### Containerized AI Deployment
- Docker for AI apps (multi-stage builds, GPU support)
- ECS/EKS (AWS), AKS (Azure), GKE (GCP)
- Scaling patterns for AI workloads

### Infrastructure as Code
- Terraform for AI services
- CloudFormation templates
- CI/CD pipelines for AI deployments

### Cost Optimization
- Spot/preemptible instances for training
- Right-sizing inference endpoints
- Caching strategies (semantic caching)
- Provisioned throughput vs on-demand

## How to Use This File

Ask Claude to quiz you on cloud service comparisons, deployment scenarios, cost optimization strategies, or walk through architecture decisions.
