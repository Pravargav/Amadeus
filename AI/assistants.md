
# LangGraph Assistants
## Why LangGraph Introduced Assistants
Many developers initially find the term **Assistant** confusing because it sounds like an AI assistant (ChatGPT, Claude, Copilot, etc.).
In LangGraph, an **Assistant is not the AI itself**.
Instead, an Assistant is a **versioned deployment/configuration of a graph**.
### Motivation
Assistants provide developers and users an easy way (via SDK or no-code tools) to manage different versions of an agent.
Suppose you have a LangGraph called:
```text
task_mAIstro
```
Over time, you may want to modify:
- Prompts
- Tools
- Models
- Graph logic
- Routing rules
Instead of deploying a completely new application every time, LangGraph allows you to create multiple **Assistants** that point to different configurations of the same graph.
---
## Core Idea
```text
Graph = Source Code
Assistant = Deployed Version of that Graph
```
Think of it like:
```text
Git Repository  -> Branches
Docker Image    -> Containers
Kubernetes Deployment -> Running Instances
```
The graph defines the workflow.
The assistant defines how that workflow should run.
---
# Work Assistant vs Personal Assistant
Consider the following setup:
```text
           task_mAIstro Graph
                    |
          ---------------------
          |                   |
          |                   |
    Work Assistant     Personal Assistant
```
Both assistants use the **same graph**.
The only difference is their configuration.
---
## Work Assistant
```json
{
  "user_id": "Lance",
  "todo_category": "work",
  "task_maistro_role": "..."
}
```
Purpose:
- Focus on work-related tasks
- Manage office todos
- Follow work-specific instructions
---
## Personal Assistant
```json
{
  "user_id": "Lance",
  "todo_category": "personal",
  "task_maistro_role": "..."
}
```
Purpose:
- Focus on personal tasks
- Manage personal todos
- Use personal preferences
---
## Key Point
The graph code remains exactly the same.
Only the assistant configuration changes.
```text
Same Graph
    +
Different Configuration
    =
Different Assistant
```
---
# Real-World Analogy
Imagine you have a Java Spring Boot application:
```text
InsurancePortal
```
You deploy the same application to multiple environments.
### SIT
```properties
env=sit
db=sit-db
```
### UAT
```properties
env=uat
db=uat-db
```
### Production
```properties
env=prod
db=prod-db
```
The codebase is identical.
Only the configuration changes.
Similarly:
```text
One LangGraph
      |
      ├── Work Assistant
      ├── Personal Assistant
      ├── Production Assistant
      └── Experimental Assistant
```
---
# Another Analogy: Git Branches
Suppose your graph currently uses:
```text
GPT-4
```
You want to experiment with:
```text
Claude Sonnet
```
Instead of changing your production assistant:
```text
Production Assistant
```
you create a new assistant:
```text
Experimental Assistant
```
```text
Graph
  |
  ├── Production Assistant
  |       Model = GPT-4
  |
  └── Experimental Assistant
          Model = Claude Sonnet
```
Both assistants use the same graph but different configurations.
---
# What Does an Assistant Store?
An Assistant stores metadata and configuration information.
Example:
```json
{
  "graph_id": "task_maistro",
  "config": {
    "model": "gpt-4",
    "role": "work-assistant"
  }
}
```
Typical things stored by an Assistant:
- Graph reference
- Prompt configuration
- Model selection
- Runtime settings
- Assistant metadata
---
# What an Assistant Does NOT Store
An Assistant does **not** store:
- Conversation history
- Thread state
- Checkpoints
- Runtime execution state
These belong elsewhere in LangGraph.
---
# Relationship Between Assistant, Thread, and Checkpoints
```text
Assistant
    |
    ├── Thread 1
    ├── Thread 2
    └── Thread 3
```
### Example
```text
Work Assistant
    |
    ├── Jetty Conversation
    ├── Surekha Conversation
    └── Arya Conversation
```
Each thread maintains its own state independently.
---
# Assistant vs Thread vs Checkpoint vs Store
| Concept | Meaning |
|----------|----------|
| **Graph** | Workflow definition |
| **Assistant** | Versioned/deployed graph configuration |
| **Thread** | Individual conversation/session |
| **Checkpoint** | Saved state of a thread |
| **Store** | Long-term memory/shared data |
---
# Complete Flow Example
```text
Task Manager Graph
        |
        ▼
 Work Assistant
        |
        ▼
    Thread #123
        |
        ▼
  Checkpoint A
  Checkpoint B
  Checkpoint C
```
Explanation:
1. Graph defines the workflow.
2. Assistant provides a deployment/configuration of that workflow.
3. Thread represents a user session.
4. Checkpoints save the thread's state over time.
---
# Simple Mental Model
```text
Graph
  = Blueprint
Assistant
  = Configured Application
Thread
  = User Session
Checkpoint
  = Save Game
Store
  = Database / Long-Term Memory
```



