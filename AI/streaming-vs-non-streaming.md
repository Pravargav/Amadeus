
# LangGraph Streaming vs Non-Streaming
In LangGraph, **streaming** and **non-streaming** determine how the graph returns results to the user.
Think of it like watching a cricket match:
- **Non-streaming** = You see the final match result only after the game ends.
- **Streaming** = You see every ball, over, wicket, and score update as the match progresses.
---
# Non-Streaming
```python
result = graph.invoke(
    {"question": "What is LangGraph?"}
)
print(result)
```
The graph executes completely before returning anything.
```text
Node 1
  ↓
Node 2
  ↓
Node 3
  ↓
Final Answer
```
The user receives nothing until the entire workflow finishes.
## Timeline
```text
0s     1s     2s     3s     4s
|------|------|------|------|
Retrieval
        LLM
              Formatting
                        Final Result
```
### Output
```python
{
    "answer": "LangGraph is..."
}
```
No intermediate visibility is provided.
---
# Streaming
```python
for chunk in graph.stream(
    {"question": "What is LangGraph?"}
):
    print(chunk)
```
LangGraph emits events while execution is happening.
---
## Timeline
```text
0s  Question received
1s  Retrieval completed
2s  Documents found
3s  LLM started
4s  First tokens generated
5s  Final answer completed
```
The user sees progress continuously instead of waiting for completion.
---
# Why Streaming Matters
Consider an insurance chatbot that performs:
1. Retrieve policy documents
2. Check CRM system
3. Check Claims Database
4. Call GPT-4o
5. Generate customer response
Total runtime:
```text
15 seconds
```
---
## Without Streaming
User experience:
```text
Loading...
Loading...
Loading...
Loading...
(15 seconds later)
Answer appears
```
Feels slow and unresponsive.
---
## With Streaming
User experience:
```text
Searching policy documents...
✅ Found 12 documents
Checking customer profile...
✅ Profile loaded
Generating explanation...
"The customer is eligible for..."
```
The actual runtime is still 15 seconds, but the application feels significantly faster because the user sees continuous progress.
---
# LangGraph Streaming Modes
LangGraph provides multiple streaming modes depending on what you want to observe.
---
# 1. updates Mode
Streams state updates whenever a node completes.
```python
for event in graph.stream(
    inputs,
    stream_mode="updates"
):
    print(event)
```
### Output
```python
{
    "retrieve": {
        "docs": [...]
    }
}
```
Then:
```python
{
    "generate": {
        "answer": "..."
    }
}
```
### What You See
```text
Node Completed
      ↓
Emit Update
      ↓
Next Node Completed
      ↓
Emit Update
```
Useful when you want node-by-node progress visibility.
---
# 2. values Mode
Streams the entire graph state after each step.
```python
for state in graph.stream(
    inputs,
    stream_mode="values"
):
    print(state)
```
### After Retrieval
```python
{
    "query": "claim status",
    "docs": [...]
}
```
### After LLM Generation
```python
{
    "query": "claim status",
    "docs": [...],
    "answer": "..."
}
```
### What You See
Each event contains the full state accumulated so far.
```text
State 1
   ↓
State 2
   ↓
State 3
   ↓
Final State
```
Useful for inspecting how state evolves throughout execution.
---
# 3. messages Mode
Streams LLM tokens as they are generated.
This is the most common mode for chat applications.
```python
for msg, metadata in graph.stream(
    inputs,
    stream_mode="messages"
):
    print(msg.content)
```
### Output
```text
Lang
Graph
is
a
framework
...
```
Tokens appear one by one as the model generates them.
Exactly like ChatGPT typing a response.
---
# Example Workflow
Graph:
```text
User Question
        ↓
Retrieve Docs
        ↓
     LLM
        ↓
    Answer
```
---
## Non-Streaming
```text
(wait 8 seconds)
LangGraph is...
```
The user sees nothing during execution.
---
## Streaming
```text
[Retrieve Docs]
Found 5 documents
[LLM]
LangGraph is a framework...
LangGraph is a framework for...
LangGraph is a framework for building...
```
The response progressively grows as generation occurs.
---
# What Happens Internally?
## Non-Streaming
```python
graph.invoke()
```
Execution:
```text
Node 1
Node 2
Node 3
Return Final State
```
Everything happens internally before a response is returned.
---
## Streaming
```python
graph.stream()
```
Execution:
```text
Node 1 Completed
      ↓
Emit Update
Node 2 Completed
      ↓
Emit Update
Node 3 Starts Generating
      ↓
Emit Token
Emit Token
Emit Token
      ↓
Final State
```
Events are emitted throughout execution.
---
# Production Usage
## Customer Chatbots
Use:
```python
stream_mode="messages"
```
Reason:
```text
Users want to see the response being typed.
```
Examples:
- Insurance chatbot
- Banking assistant
- Customer support bot
- Internal enterprise chat assistant
---
## Agent Debugging
Use:
```python
stream_mode="updates"
```
Reason:
```text
Engineers need visibility into which nodes are executing.
```
Useful for:
- Workflow debugging
- Tool execution tracking
- Agent troubleshooting
---
## LangSmith Monitoring
Use:
```python
stream_mode="values"
```
Reason:
```text
Engineers want to inspect state transitions.
```
Useful for:
- State debugging
- Workflow inspection
- Production observability
- Agent performance analysis
---
# Real-Life Analogy
Imagine ordering food through an app.
## Non-Streaming
```text
Order Placed
(wait...)
(wait...)
(wait...)
Food Arrives
```
---
## Streaming
```text
Order Placed
Restaurant Accepted
Food Being Prepared
Driver Picked Up Order
Driver Near Your Location
Food Delivered
```
Same process.
Much better visibility.
---
# Simple Mental Model
```text
invoke()
    =
Send an email and wait for the complete reply.
stream()
    =
Have a live phone call and hear the other person
respond while they are still thinking.
```
---
# Interview Answer
### What is Non-Streaming?
> In non-streaming mode (`invoke()`), the graph executes completely and returns a single final result. The user does not receive any intermediate updates while the graph is running.
### What is Streaming?
> In streaming mode (`stream()`), the graph emits intermediate events while executing. These events can be node updates, full state snapshots, or LLM tokens. Streaming improves both user experience and observability.
### Stream Modes
| Stream Mode | Returns |
|------------|----------|
| `updates` | Node-level updates |
| `values` | Full state after each step |
| `messages` | LLM tokens/messages |
---
# One-Line Summary
> `invoke()` waits until the graph finishes and returns one final result, while `stream()` continuously emits updates, state changes, or LLM tokens during execution, providing real-time visibility into the graph's progress.

This e-mail and any files transmitted with it are for the sole use of the intended recipient(s) and may contain confidential and privileged information. If you are not the intended recipient(s), please reply to the sender and destroy all copies of the original message. Any unauthorized review, use, disclosure, dissemination, forwarding, printing or copying of this email, and/or any action taken in reliance on the contents of this e-mail is strictly prohibited and may be unlawful. Where permitted by applicable law, this e-mail and other e-mail communications sent to and from Cognizant e-mail addresses may be monitored.
