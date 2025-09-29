# cognicore

**The Self-Improving AI Platform**

---

## What is cognicore?

cognicore is an AI platform where **agents improve themselves**. Unlike traditional AI systems with fixed capabilities, cognicore gives AI agents the tools to modify their own behavior, create new capabilities, and evolve over time—all at runtime.

## The Core Idea

Most AI platforms are static: humans configure everything, and AI follows instructions. cognicore flips this model:

**The platform itself becomes a tool that AI agents use to improve themselves.**

```
Traditional AI:  Human configures → AI executes
cognicore:       AI observes → AI adapts → AI evolves
```

## What Can AI Agents Do?

### 🔧 **Modify Themselves**
- Create custom functions on-the-fly
- Define new business rules
- Register new tools
- Optimize their own prompts

### 🧠 **Learn & Remember**
- Build working memory from interactions
- Store long-term knowledge
- Learn from past mistakes
- Share knowledge with other agents

### 🔌 **Integrate & Communicate**
- Connect to external APIs autonomously
- Optimize message routing
- Process voice and audio
- Send notifications and webhooks

### 💭 **Think & Reason**
- Execute multi-step reasoning
- Use multiple AI models intelligently
- Apply business logic dynamically
- Plan and execute complex tasks

## Architecture

cognicore is built on microservices that AI agents can access and modify:

| Service | Purpose |
|---------|---------|
| **Inference** | GPU-accelerated AI models |
| **Reasoning** | Multi-step reasoning engine |
| **Memory** | Working memory & context |
| **Knowledge** | Long-term knowledge base |
| **Functions** | Dynamic code execution |
| **Rules** | Business logic engine |
| **Tools** | Capability registration |
| **Prompts** | Prompt optimization |
| **Routing** | Message routing |
| **Messaging** | External integrations |
| **MessageLog** | Self-debugging |

**Communication backbone:** NATS messaging
**APIs:** REST HTTP + NATS (dual protocol)
**Architecture:** Clean layered (Handler → Service → Repository)

## Example: Self-Improvement in Action

```
Day 1: AI encounters API rate limit error
       ↓
       Stores error in MessageLog

Day 2: AI analyzes error pattern
       ↓
       Creates Rule: "Wait between API calls"
       ↓
       Stores learning in Memory

Day 3: AI notices still hitting limits occasionally
       ↓
       Creates Function: exponential backoff
       ↓
       Updates Rule to use new function

Day 4: AI monitors 99.9% success rate
       ↓
       Promotes learning to Knowledge Service
       ↓
       Now available to all agents
```

## Key Features

**Self-Modification**
- Runtime function creation (JavaScript)
- Dynamic business rules (JSON Decision Models)
- Tool registration and discovery
- Prompt A/B testing and optimization

**Memory & Learning**
- Working memory (session-scoped, temporary)
- Long-term knowledge (persistent, shared)
- Automatic compaction and promotion
- Vector, graph, and full-text search

**Intelligence**
- Multiple AI models (Gemma, Qwen, GPT-OSS)
- GPU acceleration (Metal/CUDA)
- Multi-step reasoning (ReAct, Plan-Execute, CoT)
- Specialized models (embeddings, extraction, tool-calling)

**Integration**
- External systems (webhooks, Telegram, email)
- Message routing and transformation
- Audio streaming and transcription
- Complete audit trail

## Use Cases

**🤖 Autonomous Agents**
- Agents that get smarter over time
- Self-debugging and self-healing
- Collaborative multi-agent systems

**📚 Knowledge Management**
- Dynamic documentation systems
- Organizational knowledge graphs
- Continuous learning from interactions

**🔄 Process Automation**
- Adaptive workflow engines
- Self-optimizing pipelines
- Intelligent routing and orchestration

**💬 Conversational AI**
- Context-aware chatbots
- Voice-enabled assistants
- Multi-modal interactions

## Documentation

- **📖 [Complete Documentation](https://github.com/cognicore-io/docs)** - Architecture, guides, examples
- **🏗️ [Architecture Overview](https://github.com/cognicore-io/docs/blob/main/architecture/00-overview.md)** - System design
- **🧬 [Self-Improvement System](https://github.com/cognicore-io/docs/blob/main/architecture/01-self-improvement.md)** - How AI evolves itself
- **📋 [Service Catalog](https://github.com/cognicore-io/docs/blob/main/services/01-catalog.md)** - All services explained

## Philosophy

**Self-Improvement as a First-Class Feature**
The platform is designed from the ground up for AI agents to modify themselves.

**Clean Architecture**
Every service follows Handler → Service → Repository pattern for maintainability.

**Dual APIs**
REST for humans, NATS for machines. Every service exposes both.

**Message-Driven**
NATS backbone enables loose coupling and independent scaling.

**Observable**
Comprehensive monitoring, logging, and debugging built-in.

## Technology Stack

**Backend:** Go (microservices architecture)
**Messaging:** NATS with JetStream
**Databases:** PostgreSQL (+ pgvector), SQLite
**AI:** llama.cpp with Metal/CUDA
**Models:** Gemma3, Qwen3, GPT-OSS, Nomic, Silero

## Status

🚧 **Active Development**

Core services implemented:
- ✅ Inference Service
- ✅ Reasoning Service
- ✅ Memory Service
- ✅ Functions Service
- ✅ Rule Service
- ✅ Routing Service
- ✅ Messaging Service
- ✅ MessageLog Service
- ✅ Audio Streaming Service

Planned services:
- 🚧 Knowledge Service
- 🚧 Tool Service
- 🚧 Prompt Library Service

## Getting Started

Coming soon: Quickstart guides, Docker Compose setup, example agents.

For now, explore the [documentation](https://github.com/cognicore-io/docs).

## Community

- **GitHub Organization:** [@cognicore-io](https://github.com/cognicore-io)
- **Website:** https://cognicore.io (coming soon)

## License

Copyright © 2025 Sistemica GmbH

Open source with commercial use restrictions. See [LICENSE](LICENSE) for details.

---

**cognicore: Where AI agents continuously evolve themselves** 🧬

*Built by [Sistemica GmbH](https://sistemica.io)*