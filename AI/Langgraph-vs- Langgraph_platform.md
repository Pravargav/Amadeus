
# LangGraph vs LangGraph Platform
Many developers confuse **LangGraph** and **LangGraph Platform** because the names are very similar.
The easiest way to remember the difference is:
| LangGraph | LangGraph Platform |
|------------|-------------------|
| Open-source framework/library | Managed deployment platform |
| Build agent workflows | Deploy, monitor, and scale agent workflows |
| Similar to Kubernetes | Similar to AKS/EKS/GKE |
| Runs anywhere | Managed infrastructure |
| Free OSS | Managed/Paid service |
| You build the agent | You run the agent in production |
---
# LangGraph
LangGraph is the open-source Python/JavaScript framework for building **stateful AI agents**.
It provides:
- Graph-based workflows
- State management
- Checkpointing
- Human-in-the-loop support
- Memory
- Multi-agent orchestration
- Interrupt/resume capability
- Streaming support
## Example
```python
graph = StateGraph(MessagesState)
graph.add_node("agent", call_llm)
graph.add_node("tools", call_tools)
graph.add_edge(START, "agent")
graph.add_conditional_edges(
    "agent",
    route
)
```
You write and maintain the workflow logic yourself.
---
# What You Manage with LangGraph OSS
When using only LangGraph, you own the entire infrastructure stack:
```text
Your Graph
     |
     ├── Application Server
     ├── Redis
     ├── PostgreSQL
     ├── Vector Database
     ├── Monitoring
     ├── Scaling
     └── Deployment
```
You are responsible for:
- Code
- Infrastructure
- Redis
- PostgreSQL
- Vector databases
- Observability
- Scaling
- Security
- Backups
---
# LangGraph Platform
LangGraph Platform is LangChain's managed runtime and deployment platform.
You still build the graph exactly the same way:
```python
graph = workflow.compile()
```
However, instead of managing infrastructure yourself, the platform provides it.
Without the platform, you typically manage:
```text
Docker
Kubernetes
Redis
PostgreSQL
Persistence
Observability
Scaling
APIs
```
With LangGraph Platform:
```text
Push Graph
     ↓
Deploy
```
The platform handles the infrastructure layer.
---
# Docker vs Kubernetes vs LangGraph Analogy
A useful analogy:
## LangChain
Provides individual AI building blocks.
Examples:
- Prompt templates
- Models
- Tools
- Retrievers
Equivalent to:
```text
Docker Container
```
Single unit of functionality.
---
## LangGraph
Provides orchestration of those AI components.
Manages:
- State
- Routing
- Retries
- Control flow
- Multi-step workflows
Equivalent to:
```text
Kubernetes
```
Coordinates multiple components into a complete system.
---
## LangSmith
Provides observability and debugging.
Equivalent to:
```text
Datadog
Grafana
Jaeger
```
Used for:
- Tracing
- Monitoring
- Debugging
- Performance analysis
---
## LangGraph Platform
Provides managed hosting and execution.
Equivalent to:
```text
AKS (Azure Kubernetes Service)
EKS (Amazon Elastic Kubernetes Service)
GKE (Google Kubernetes Engine)
```
Managed infrastructure running your orchestration framework.
---
# What Extra Features Does LangGraph Platform Provide?
---
# 1. Deployment
## Without Platform
```text
Write Graph
    ↓
Dockerize
    ↓
Create APIs
    ↓
Deploy Server
    ↓
Configure Infra
    ↓
Scale
```
---
## With Platform
```text
Write Graph
    ↓
Push Graph
    ↓
Deploy
```
Much simpler deployment workflow.
---
# 2. Managed Persistence
The platform automatically provides:
- Threads
- Checkpoints
- Memory Store
Without requiring custom databases.
Example:
```text
Thread 123
   |
   ├── Checkpoint 1
   ├── Checkpoint 2
   └── Checkpoint 3
```
You don't need to manually manage:
```text
PostgreSQL
Redis
Checkpoint Tables
State Storage
```
---
# 3. Human-in-the-Loop Support
LangGraph supports:
```python
interrupt(...)
```
and later:
```python
graph.resume(...)
```
The platform provides APIs and tooling to manage these workflows easily.
Example:
```text
Agent Requests Approval
         ↓
Human Reviews
         ↓
Resume Workflow
```
without building custom infrastructure.
---
# 4. Streaming APIs
The platform includes production-ready support for:
- Server-Sent Events (SSE)
- Token Streaming
- Background Runs
- Async Execution
Out of the box.
Without Platform:
```text
Build Streaming Layer Yourself
```
With Platform:
```text
Streaming Ready
```
---
# 5. Long-Term Memory Infrastructure
The platform manages memory components such as:
- Semantic memory
- Store API
- Retrieval systems
Without manually wiring together:
```text
Redis
PostgreSQL
Pinecone
Qdrant
Weaviate
```
The platform abstracts much of this complexity.
---
# 6. Production Scaling
Suppose your insurance chatbot has:
```text
Day 1:
10 users
```
Then suddenly:
```text
Day 30:
10,000 users
```
The platform handles:
- Horizontal scaling
- Workers
- Queues
- Retries
- Concurrency management
- Load balancing
Without requiring you to build those systems yourself.
---
# Architecture Comparison
## Self-Hosted LangGraph
```text
                You Manage Everything
LangGraph
    |
    ├── APIs
    ├── Redis
    ├── PostgreSQL
    ├── Vector DB
    ├── Monitoring
    ├── Scaling
    ├── Security
    └── Deployment
```
---
## LangGraph Platform
```text
             LangGraph Platform
Graph
   |
   ├── Hosting
   ├── APIs
   ├── Persistence
   ├── Streaming
   ├── Scaling
   ├── Workers
   ├── State Storage
   └── Runtime
```
You focus primarily on agent logic.
---
# What Do Large Companies Actually Use?
Most companies follow a pattern like:
## Development
```text
LangGraph OSS
```
Running locally on developer machines.
---
## Production
Choose one of:
### Option 1: LangGraph Platform
```text
LangGraph Platform
```
Managed deployment.
---
### Option 2: Self-Hosted LangGraph
```text
LangGraph OSS
        +
AWS / Azure / GCP
        +
Kubernetes
```
Common for enterprises requiring:
- Data residency
- Regulatory compliance
- Security controls
- Internal networking
- Custom infrastructure policies
Large financial, healthcare, and insurance organizations often prefer self-hosting for these reasons.
---
# Complete Ecosystem Mental Model
```text
LangChain
    =
AI Components
(Prompts, Models, Tools)
          ↓
LangGraph
    =
Agent Orchestration
(State, Routing, Workflow)
          ↓
LangSmith
    =
Observability
(Tracing, Monitoring, Debugging)
          ↓
LangGraph Platform
    =
Managed Runtime
(Deployment, Persistence, Scaling)
```
---
# Kubernetes Analogy
One of the simplest ways to remember:
```text
LangGraph
      : Kubernetes
LangGraph Platform
      : AKS / EKS / GKE
```
Where:
```text
Framework        -> LangGraph
Managed Hosting  -> LangGraph Platform
```


