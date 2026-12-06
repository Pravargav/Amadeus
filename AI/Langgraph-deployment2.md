
# LangGraph Deployment & Client Interaction Explained
The screenshots demonstrate the **three primary ways to interact with a deployed LangGraph application** after it is running.
## Core Idea
### Before Deployment
```python
graph.invoke(...)
```
Your application directly calls the graph object in Python.
```text
Your Python Code
       │
       ▼
 graph.invoke()
       │
       ▼
    Result
```
---
### After Deployment
Once deployed, the graph becomes a network-accessible service.
```text
Client
   │
   ▼
HTTP/API
   │
   ▼
LangGraph Server
   │
   ▼
Your Graph
```
Instead of calling `graph.invoke()` locally, clients communicate with the LangGraph server through HTTP APIs.
---
# Step 1: Create a Deployment
The first screenshot shows:
```bash
docker compose up
```
This starts several containers:
- `langgraph-api`
- `langgraph-postgres`
- `langgraph-redis`
and hosts your graph as a service.
### Spring Boot Analogy
```text
Spring Boot App
      │
      ▼
 Run on Server
      │
      ▼
 Accessible via URL
```
Exactly the same concept applies to LangGraph.
---
# What Is Running After Deployment?
After startup, the graph is available through:
```text
http://localhost:8123
```
Internally:
```text
Client
   │
   ▼
LangGraph Server
   │
   ▼
task_maistro Graph
   │
   ▼
LLM + Tools
```
The LangGraph server receives requests and executes your graph.
---
# Available URLs
The screenshots show three important URLs.
## 1. API URL
```text
http://localhost:8123
```
Main endpoint for your deployed graph.
### Equivalent in Spring Boot
```text
http://localhost:8080
```
Applications communicate with your graph through this URL.
---
## 2. Docs URL
```text
http://localhost:8123/docs
```
Automatically generated API documentation.
### Equivalent
```text
Spring Boot
    +
Swagger/OpenAPI
```
Useful for:
- Exploring endpoints
- Testing APIs
- Understanding request/response schemas
---
## 3. Studio URL
```text
https://smith.langchain.com/studio...
```
This opens **LangGraph Studio**.
### Think Of It As
```text
LangSmith UI
+
Postman
+
Workflow Visualizer
```
Studio helps you:
- Inspect graph executions
- View checkpoints
- Analyze threads
- Debug workflows
---
# Architecture Diagram Explained
The diagram shows:
```text
Graph Definition
       │
       ▼
 LangGraph CLI
       │
       ▼
  Deployment
       │
       ▼
    Clients
```
Let's decode each component.
---
# Graph Definition
This is your graph source code.
Example:
```python
builder = StateGraph(...)
graph = builder.compile()
```
Typically located in:
```text
graph.py
```
or
```text
task_maistro.py
```
Contains:
- Nodes
- Edges
- State definitions
- Tools
- LLM integrations
---
# LangGraph CLI
Command:
```bash
langgraph build
```
Purpose:
- Packages graph code
- Creates deployable artifact
### Java Analogy
```text
langgraph build
      ≈
mvn package
```
---
# Deployment
The red box in the architecture diagram.
Contains:
- LangGraph Server
- Your Graph
- PostgreSQL connection
- Redis connection
### Java Analogy
```text
Tomcat Server
      +
Spring Boot Application
```
This is the actual running application.
---
# Clients
Any application can consume the deployed graph.
Examples:
### Python
```python
client = get_client(
    url="http://localhost:8123"
)
```
### JavaScript
```javascript
client.invoke(...)
```
### CURL
```bash
curl http://localhost:8123
```
### Postman
Send HTTP requests.
### Other Services
Java applications can call it using:
- RestTemplate
- WebClient
- FeignClient
---
# Development Tools
The right side of the diagram references:
```text
LangGraph Studio
```
Studio communicates directly with your deployment.
```text
Studio
   ↔
LangGraph Server
```
Capabilities include:
- Execution tracing
- Thread inspection
- Run inspection
- State visualization
- Checkpoint debugging
---
# Using the API
The second screenshot introduces three critical concepts:
1. Runs
2. Threads
3. Store
These are among the most important LangGraph concepts.
---
# Runs
A **Run** represents a single graph execution.
### Example
User asks:
```text
What's the weather in Bangalore?
```
Graph executes.
Result:
```text
Run #1
```
User then asks:
```text
What about tomorrow?
```
Graph executes again.
Result:
```text
Run #2
```
### Java Analogy
```java
myService.process()
```
Each method invocation = one Run.
```text
Method Invocation
        =
       Run
```
---
# Threads
A **Thread** represents a conversation or session.
Example:
```text
Thread 100
│
├─ Hi
├─ Plan my trip
└─ Book hotels
```
All messages belong to the same thread.
### Real-Life Analogy
```text
WhatsApp Chat
      =
    Thread
```
Each message processing inside the chat is a Run.
```text
WhatsApp Chat
      │
      ▼
    Thread
Each Message
      │
      ▼
     Run
```
---
# Store
A **Store** is shared memory accessible across threads.
Example:
```text
User Name       = Pravargav
Preferred City  = Bengaluru
```
Stored values can be reused by future conversations.
### Analogy
```text
Threads = Individual Chats
Store = User Profile Database
```
---
# SDK
The third screenshot introduces:
```bash
pip install -U langgraph_sdk
```
The SDK is simply a wrapper around the raw HTTP APIs.
---
# Why Use the SDK?
## Without SDK
```python
requests.post(
    "http://localhost:8123/runs"
)
```
---
## With SDK
```python
client.runs.create(...)
```
Much simpler and cleaner.
### Java Analogy
```text
Raw HTTP Requests
       vs
Spring Data / JPA
```
The SDK abstracts API calls.
---
# What Does get_client() Do?
```python
client = get_client(
    url="http://localhost:8123"
)
```
Creates a connection to the deployed LangGraph server.
Once connected, you can:
- Create threads
- Start runs
- Retrieve checkpoints
- Access state
- Resume execution
- Manage memory
---
# RemoteGraph
This concept is commonly confused with the SDK.
Let's separate them.
---
## SDK Approach
```python
client = get_client(...)
```
Flow:
```text
Your Code
    │
    ▼
LangGraph SDK
    │
    ▼
Server APIs
```
You explicitly call API methods.
Example:
```python
client.runs.create(...)
```
---
## RemoteGraph Approach
```python
remote_graph = RemoteGraph(...)
```
A deployed graph behaves like a local graph.
### Local
```python
graph.invoke(...)
graph.stream(...)
```
### Remote
```python
remote_graph.invoke(...)
remote_graph.stream(...)
```
The API layer becomes nearly invisible.
---
### Conceptual Flow
```text
RemoteGraph
     │
     ▼
LangGraph Server
     │
     ▼
Actual Graph
```
For developers, it feels almost identical to working with the local graph.
---
# Java Developer Mapping
| LangGraph | Java / Spring Equivalent |
|------------|-------------------------|
| Graph | Service Layer |
| Node | Method |
| Run | Method Invocation |
| Thread | User Session |
| Store | Shared Database |
| LangGraph CLI | Maven |
| Docker Image | JAR |
| LangGraph Server | Embedded Tomcat |
| SDK | Spring Client Library |
| RemoteGraph | Remote EJB / Feign Client |
| Studio | Actuator + Swagger + Tracing UI |
| LangSmith | Datadog + Jaeger + Grafana |
---
# End-to-End Flow
```text
graph.py
   │
   ▼
langgraph build
   │
   ▼
Docker Image
   │
   ▼
docker compose up
   │
   ▼
LangGraph Server Running
────────────────────────────
Python SDK
JavaScript SDK
curl
Postman
Java Service
   │
   ▼
http://localhost:8123
   │
   ▼
Thread Created
   │
   ▼
Run Executed
   │
   ▼
Checkpoint Saved
   │
   ▼
PostgreSQL
   │
   ▼
Response Returned
```
---
# Biggest Takeaway
Before deployment, a LangGraph is simply a Python object that you invoke directly:
```python
graph.invoke(...)
```
After deployment, the graph becomes a **network-accessible service** exposed through APIs.
Clients interact with it using:
- Runs
- Threads
- Store
- SDKs
- RemoteGraph
while LangGraph Server manages:
- Execution
- Checkpointing
- Persistence
- State Management
- Memory Storage
In other words:
```text
Before:
Python Object
After:
Distributed Service
```
This shift from a local object (`graph.invoke()`) to a remotely accessible service is the most important concept illustrated by these screenshots.

