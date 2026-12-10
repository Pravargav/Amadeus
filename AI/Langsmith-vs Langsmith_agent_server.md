
# LangSmith vs LangSmith Agent Server
## The Main Difference
- **LangSmith** = Platform for monitoring, debugging, evaluating, and managing AI agents.
- **LangSmith Agent Server** = Runtime infrastructure responsible for executing and serving AI agents in production.
Both belong to the LangSmith ecosystem, but they serve different purposes.
**Sources:**
- [LangSmith Deployment Overview](https://docs.langchain.com/langsmith/deploy-overview)
- [LangSmith Agent Server](https://docs.langchain.com/langsmith/agent-server)
---
## 1. Key Differences
| Feature | LangSmith | LangSmith Agent Server |
|---|---|---|
| **Primary purpose** | Observability and evaluation | Agent execution and orchestration |
| **Agent execution** | Not its primary role | Yes |
| **Tracing** | Yes | Can send traces to LangSmith |
| **Debugging** | Yes | Provides runtime information |
| **Evaluation** | Yes | Not its primary responsibility |
| **Thread management** | View and analyze traces | Create and manage threads |
| **Run management** | Inspect executions | Execute and manage runs |
| **Persistence** | Stores traces and evaluation data | Stores agent state and checkpoints |
| **API endpoints** | Observability and evaluation APIs | Agent execution APIs |
| **Deployment** | Broader platform capabilities | Runs deployed agents |
**Sources:**
- [LangSmith Agent Server](https://docs.langchain.com/langsmith/agent-server)
- [LangSmith Hybrid Deployment](https://docs.langchain.com/langsmith/hybrid)
---
## 2. Real-World Analogy
Imagine you are operating an **Amazon-like e-commerce application**.
### LangSmith Agent Server = Application Server
Responsible for:
- Receiving customer requests
- Executing application logic
- Managing sessions
- Processing background tasks
- Returning responses
### LangSmith = Datadog + Testing Platform
Responsible for:
- Monitoring application execution
- Identifying errors
- Tracking latency
- Evaluating output quality
- Analyzing performance
### Simple Analogy
> **Agent Server runs your AI application.**
>
> **LangSmith helps you understand how well that application is running.**
---
## 3. Practical Example
Suppose you build a **customer support agent using LangGraph**.
### Step 1: User Sends a Request
The customer asks:
> "Where is my order?"
### Step 2: LangSmith Agent Server
The Agent Server performs the following operations:
1. Receives the API request.
2. Identifies the conversation thread.
3. Executes the LangGraph agent.
4. Calls the order tracking tool.
5. Persists the conversation state.
6. Returns the response.
### Step 3: LangSmith
LangSmith records and analyzes:
- Which LLM was called?
- Which tools were executed?
- How many tokens were consumed?
- How long did execution take?
- Did any errors occur?
- Was the response correct according to an evaluation?
### Key Understanding
> **Agent Server handles execution, while LangSmith provides observability and evaluation.**
**Sources:**
- [LangSmith Agent Server](https://docs.langchain.com/langsmith/agent-server)
- [Deep Agents: Going to Production](https://docs.langchain.com/oss/python/deepagents/going-to-production)
---
## 4. Can They Work Independently?
**Yes.**
### Scenario A: LangSmith Without Agent Server
You can:
1. Build an agent using LangChain.
2. Deploy it on AWS or another hosting platform.
3. Connect it to LangSmith for tracing and evaluation.
**Conclusion:**
You don't necessarily need LangSmith Agent Server to use LangSmith.
### Scenario B: Agent Server Without LangSmith Observability
You can:
1. Deploy an agent using standalone Agent Server.
2. Execute agents and manage threads.
3. Use persistence and background tasks.
**Conclusion:**
LangSmith tracing is optional for standalone deployments, although deployment licensing requirements may still apply.
**Source:**
- [LangSmith Deployment Overview](https://docs.langchain.com/langsmith/deploy-overview)
---
## 5. How LangGraph Fits Into This
| Component | Responsibility |
|---|---|
| **LangChain** | Provides models, tools, and agent-building abstractions |
| **LangGraph** | Defines and orchestrates stateful agent workflows |
| **LangSmith Agent Server** | Hosts and executes those workflows |
| **LangSmith** | Traces, debugs, monitors, and evaluates execution |
### Important Distinction
#### LangGraph vs Agent Server
- **LangGraph** defines how an agent executes.
- **Agent Server** provides the runtime environment where that agent executes.
#### LangSmith vs Agent Server
- **Agent Server** executes the agent.
- **LangSmith** observes and evaluates that execution.
---
## 6. Final Takeaway
Think of the relationship as:
| Technology | Main Responsibility |
|---|---|
| **LangChain** | Build |
| **LangGraph** | Orchestrate |
| **LangSmith Agent Server** | Deploy and Run |
| **LangSmith** | Monitor and Evaluate |
### Easy Way to Remember
**LangChain → Build**
**LangGraph → Orchestrate**
**LangSmith Agent Server → Deploy and Run**
**LangSmith → Monitor and Evaluate**
> **Note:** This is a useful mental model, although LangSmith also offers deployment capabilities as part of its broader platform.
---


