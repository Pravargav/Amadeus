# Deep Agents: Memory & Context Management
Deep Agents manage long-running conversations using **five complementary layers**:
1. **Summarization Middleware** (compress old conversation history)
2. **Offloading** (store large content externally)
3. **Skills** (reusable procedures)
4. **Long-Term Memory** (persistent facts across threads)
5. **Retrieval** (load only relevant information when needed)
Together, these layers allow agents to scale to very long sessions without overwhelming the LLM context window.
---
# 1. Summarization Middleware
## The Problem
LLMs have a limited context window.
Example:
```text
Claude Context Window = 200,000 tokens
```
Every conversation turn consumes tokens:
```text
User -> +500
AI   -> +1000
User -> +300
AI   -> +1200
...
```
Eventually the context window fills up.
Without summarization:
```text
Old messages removed ❌
Important context lost ❌
```
---
## How Deep Agents Solve It
When context reaches approximately **85% utilization**:
```text
Context Window
┌──────────────────────┐
│ Old Messages         │
│ Old Messages         │
│ Old Messages         │
│ Recent Messages      │
└──────────────────────┘
           85%
```
Deep Agents:
1. Keep recent messages
2. Summarize older messages
3. Replace older messages with the summary
Result:
```text
Summary of old history
+
Recent messages
```
instead of:
```text
Thousands of old messages
+
Recent messages
```
---
## What Gets Stored?
Before replacing history, Deep Agents save the original conversation:
```text
/conversation_history/{session_id}.md
```
Example:
```text
/conversation_history/abc123.md
```
This file contains:
```text
Turn 1
Turn 2
Turn 3
Turn 4
...
```
Nothing is permanently lost.
---
## What the Summary Contains
The summarizer extracts key information:
### 1. Session Intent
What is the user trying to accomplish?
Example:
```text
Build a customer support chatbot
```
### 2. Key Facts
Example:
```text
User works at Acme
Using LangGraph
Using Claude Sonnet
```
### 3. Generated Artifacts
Files and outputs created during the session:
```text
chatbot.py
requirements.txt
design.md
```
### 4. Next Steps
Example:
```text
Need to implement memory system
```
---
## Important Detail
Many people assume:
```text
Old messages are removed from state
```
This is **incorrect**.
The actual conversation state still contains:
```python
state["messages"]
```
with the original message history.
The middleware only changes:
```text
What gets sent to the LLM
```
---
## Example
### Before Summarization
```text
U1
A1
U2
A2
U3
A3
```
Model receives:
```text
U1 A1 U2 A2 U3 A3
```
### After Summarization
```text
Summary:
- User name is Alex
- Works at Acme
- Building distributed cache
U3
A3
```
Model receives:
```text
Summary
+
Recent messages
```
---
# 2. Offloading
## Purpose
Summarization handles:
```text
Many small messages over time
```
Offloading handles:
```text
One very large message or tool output
```
Example:
```text
50-page PDF
100k tokens
```
or
```text
2 million row SQL result
```
Sending that directly to an LLM is extremely inefficient.
---
## Tool Result Offloading
Threshold:
```text
~20,000 tokens
```
If tool output exceeds this limit:
```text
/large_tool_results/{tool_call_id}
```
Example:
```text
/large_tool_results/call_123
```
The model receives:
```text
Result saved at:
/large_tool_results/call_123
Preview:
First 5 lines
...
Last 5 lines
```
instead of:
```text
Entire 20k+ token output
```
---
## Why This Helps
### Without Offloading
```text
Tool output = 30k tokens
Context = 50k tokens
60% of context consumed instantly
```
### With Offloading
```text
Tool output stored externally
Preview = ~100 tokens
```
Result:
```text
Huge context savings
```
---
## Human Message Offloading
Same concept applies to user messages.
Threshold:
```text
~50,000 tokens
```
Examples:
```text
Entire book
Huge transcript
Massive log file
```
Deep Agents store the content in:
```text
/conversation_history/
```
The LLM receives:
```text
Preview
+
Pointer to file
```
Later, the agent can selectively inspect content using:
```python
read_file()
```
---
## Analogy
### Without Offloading
```text
Attach a 500 MB file to every email
```
### With Offloading
```text
Share a Google Drive link
```
The recipient gets:
```text
Link + Preview
```
instead of the entire file.
---
## Summarization vs Offloading
| Feature | Summarization | Offloading |
|----------|-------------|------------|
| Trigger | Context filling up | One huge item |
| Purpose | Compress history | Store large content externally |
| Storage | `/conversation_history/` | `/large_tool_results/` |
| LLM Sees | Summary | Preview + file path |
| Recoverable? | Yes | Yes |
---
# 3. Skills
## What Is a Skill?
A skill is essentially a reusable playbook.
Directory structure:
```text
skills/
├── qualify-lead/
│   └── SKILL.md
└── draft-pitch/
    └── SKILL.md
```
---
## Example SKILL.md
```yaml
---
name: qualify-lead
description: Use when user wants to qualify sales leads.
---
```
A skill contains instructions, workflows, and best practices.
---
## Progressive Disclosure
A critical optimization in Deep Agents.
Suppose the system has:
```text
1000 skills
```
Loading every skill would waste context.
Instead, Deep Agents use a staged loading approach.
---
### Stage 1: Discovery
The model sees only lightweight descriptions:
```text
qualify-lead:
  Use when user wants lead qualification
draft-pitch:
  Use when user wants sales email
```
---
### Stage 2: Activation
User request:
```text
Qualify Acme Corp.
```
Agent determines:
```text
Need qualify-lead skill
```
Then loads:
```python
read_file(
  "skills/qualify-lead/SKILL.md"
)
```
---
### Stage 3: Execution
Model reads full instructions:
```text
Check budget
Check authority
Check pain points
...
```
and follows them.
---
## Tool vs Skill
### Tool
A tool performs an action.
Examples:
```python
search_web()
write_file()
send_email()
```
---
### Skill
A skill explains:
```text
HOW tools should be used
```
The skill itself performs no action.
---
## LangGraph Analogy
### Tool = Function
```python
search_web()
write_file()
send_email()
```
### Skill = SOP (Standard Operating Procedure)
Example:
```text
Hammer = Tool
House-building manual = Skill
```
A skill tells the agent:
```text
Which hammer to use
When to use it
In which order
```
---
# 4. Memory
Long-term memory is Deep Agents' mechanism for storing knowledge across conversations.
---
## Short-Term Memory
Stored through a checkpointer.
Example:
```text
Thread A
```
Contains:
```text
Message history
```
Accessible only inside:
```text
Thread A
```
---
## Long-Term Memory
Persists across threads.
Example:
```text
User prefers concise responses
```
If learned in:
```text
Thread 1
```
it can still be available in:
```text
Thread 2
```
---
## Memory Is Just Files
Typically stored as:
```text
/memories/AGENTS.md
```
Example:
```text
/memories/AGENTS.md
```
---
## Memory Loading
When the agent starts:
```python
memory=["/memories/AGENTS.md"]
```
The middleware loads:
```text
AGENTS.md
```
and injects it into the system prompt:
```xml
<agent_memory>
...
</agent_memory>
```
---
## Skills vs Memory
| Memory | Skill |
|----------|---------|
| Always loaded | Loaded on demand |
| Persistent facts | Procedures |
| Preferences | Workflows |
| User-specific | Reusable |
### Example Memory
```text
User likes concise replies
```
### Example Skill
```text
How to write a SQL optimization report
```
---
## Memory Scoping (Important for Production)
---
### Option 1: Global Memory
```python
("memory", assistant_id)
```
All users share memory:
```text
User A
User B
User C
```
Potentially unsafe due to information leakage.
---
### Option 2: User-Level Memory
```python
("memory", user_id)
```
Each user gets isolated memory:
```text
User A Memory
User B Memory
User C Memory
```
---
### Option 3: Workspace-Level Memory
```python
("memory", workspace_id)
```
Entire organization shares memory.
Useful for:
```text
Company conventions
Coding standards
Project rules
```
---
### Option 4: Workspace + User
```python
("memory", workspace_id, user_id)
```
Most common production pattern.
Provides:
```text
Workspace rules
+
User preferences
```
without leaking information between users.
---
# Interview Mental Model
If asked:
> How do Deep Agents manage long contexts?
Use this answer:
## Layer 1: Retrieval
Retrieve only the information needed for the current task.
## Layer 2: Offloading
Store large documents and tool outputs externally and provide references.
## Layer 3: Summarization
Compress older conversation history when context usage reaches approximately 85%.
## Layer 4: Long-Term Memory
Persistent memory files (e.g., `AGENTS.md`) survive across threads.
## Layer 5: Skills
Reusable workflows loaded on demand using progressive disclosure.
---
# One-Line Mental Model
```text
Deep Agents scale long-running conversations through:
Retrieval
→ Offloading
→ Summarization
→ Long-Term Memory
→ Skills
so the LLM only sees what is necessary at the right time instead of the entire history.
```
