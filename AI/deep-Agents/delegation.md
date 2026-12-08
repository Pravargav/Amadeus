# Deep Agents: Planning, Delegation, and Dynamic Subagents
## Big Picture
Think of a company organizational structure:
- **Main Agent** = Manager / Team Lead
- **Todo List** = Project Plan / Jira Board
- **Subagents** = Specialists
- **Dynamic Subagents** = Manager creating automation to coordinate hundreds or thousands of workers
Evolution of capability:
```text
Single Agent
    ↓
Agent + Todo List
    ↓
Agent + Subagents
    ↓
Agent + Dynamic Subagents
```
---
# 1. Planning (`write_todos`)
## Problem
Suppose a user asks:
> Create a market research report on EV adoption in India.
The agent must:
1. Research market size
2. Find government policies
3. Analyze competitors
4. Create charts
5. Write report
Without planning, the agent keeps everything in its context:
```text
Research Results
+
Tool Outputs
+
Intermediate Notes
+
Conversation History
```
As context grows, the agent may forget:
- What is completed
- What is pending
- What should happen next
---
## Solution: TodoListMiddleware
Deep Agents provides:
```python
TodoListMiddleware()
```
which exposes a tool:
```python
write_todos()
```
The agent maintains a structured task list:
```text
[✓] Research market size
[✓] Gather policy information
[ ] Analyze competitors
[ ] Generate report
```
Possible task states:
```text
pending
in_progress
completed
```
---
## Real-World Analogy
A project manager maintains a whiteboard:
```text
TODO
---------------
Research
Analysis
Report
Presentation
```
As tasks are completed:
```text
✓ Research
✓ Analysis
→ Report
Presentation
```
The `write_todos()` tool is essentially this whiteboard.
---
## Planning ≠ Delegation
Many people confuse these concepts.
### Planning
Planning means organizing your own work.
```text
Manager creates checklist
Manager performs work
```
### Delegation
Delegation means assigning work to others.
```text
Manager
   ↓
Employees
```
---
# 2. Delegation (Subagents)
Suppose a user asks:
> Create a weekly music newsletter.
A single agent could:
```text
Research Rock
Research Metal
Research Latin
Research Punk
Write Newsletter
```
But this creates excessive context.
Instead:
```text
Editor Agent
    |
    +---- Rock Researcher
    |
    +---- Metal Researcher
    |
    +---- Latin Researcher
    |
    +---- Punk Researcher
```
---
## What is a Subagent?
A subagent is:
> A fully independent agent that performs one focused task and returns a result.
A subagent can have:
- Different prompt
- Different tools
- Different model
- Different permissions
Example:
```python
genre_researcher = {
    "name": "genre-researcher",
    "system_prompt": "...",
    "tools": [internet_search],
    "model": cheap_model
}
```
---
## Manager-Employee Analogy
Imagine a newspaper editor.
The editor assigns:
```text
Reporter #1 → Sports
Reporter #2 → Politics
Reporter #3 → Business
```
Each reporter returns:
```text
Finished article
```
Not:
```text
Interview recordings
Phone calls
Raw notes
Research process
```
Similarly:
```text
Subagent → Final Result
```
---
## Why Subagents Matter
### Context Isolation
#### Without Subagents
```text
Main Agent Context
Search Result 1
Search Result 2
Search Result 3
...
Search Result 50
```
Huge context window usage.
---
#### With Subagents
```text
Subagent
50 Searches
40 Tool Calls
100 Pages Read
```
Produces:
```text
3 Paragraph Summary
```
The main agent only receives:
```text
Summary
```
This dramatically reduces context consumption.
---
## Prada Analogy
Using the *Devil Wears Prada* analogy:
```text
Miranda Priestly
(Main Agent)
```
doesn't care:
- Which stores Andy visited
- Who she called
- How difficult the search was
She only wants:
```text
"Here's the file."
```
Likewise:
```text
Main Agent
```
doesn't need:
- Search results
- Tool traces
- Intermediate reasoning
Only:
```text
Final Answer
```
---
## Subagent Lifecycle
Every delegation follows this pattern:
```text
Main Agent
    |
    | task()
    ↓
Subagent
    |
    | Search
    | Read Files
    | Use Tools
    | Reason
    ↓
Return Result
```
---
### Important Property
Each invocation is fresh.
```text
Task 0
```
does not automatically share memory with:
```text
Task 1
```
unless state or files are explicitly shared.
---
# Fork Mode
Normally a subagent receives:
```python
task(
    description="Review this plan"
)
```
and only sees that task.
---
With:
```python
{
  "mode": "fork"
}
```
the subagent additionally receives:
- Parent conversation history
- Parent system prompt
Analogy:
```text
Default Mode
=
Hire an external consultant
```
```text
Fork Mode
=
Bring your employee into the meeting
```
---
# Synchronous vs Asynchronous Delegation
## Synchronous
The main agent waits for workers.
```text
Manager
   |
   +-- Worker A
   +-- Worker B
   +-- Worker C
(wait...)
Results Returned
```
Equivalent idea:
```javascript
await Promise.all(...)
```
---
## Asynchronous
The main agent continues working.
```text
Manager
   |
   +-- Start Worker
   |
Continue Other Work
   |
Check Results Later
```
Real-world analogy:
```text
Submit support ticket
Continue your work
Check response later
```
---
# Newsletter Example
Architecture:
```text
User
  |
  ↓
Editor Agent
```
Editor creates tasks:
```text
Research Rock
Research Metal
Research Latin
Research Punk
```
Then:
```text
4 Researchers Run in Parallel
```
Each stores findings:
```text
/Research/Rock/
/Research/Metal/
/Research/Latin/
/Research/Punk/
```
Returns concise summaries:
```text
Genre Summary
```
Editor:
```text
Merge Sections
↓
Create HTML
↓
Save Newsletter
```
Output:
```text
/output/newsletter.html
```
---
# One Subagent Type, Multiple Assignments
Beginners often imagine:
```text
RockAgent
MetalAgent
LatinAgent
PunkAgent
```
Not necessarily.
Usually:
```text
GenreResearcher
```
is reused multiple times.
Example:
```python
task("Research Rock")
task("Research Metal")
task("Research Latin")
task("Research Punk")
```
Same worker.
Different assignments.
---
# Built-In General Purpose Subagent
Even if you configure:
```python
subagents=[]
```
Deep Agents typically provides a default:
```text
general-purpose
```
subagent.
Think:
```text
Catch-All Employee
```
When no specialist matches:
```text
Delegate → General Purpose Subagent
```
---
# Why Dynamic Subagents Exist
Four tasks are manageable.
But what about:
```text
1000 transcripts
```
to summarize?
The model must track:
```text
Transcript 1 ✓
Transcript 2 ✓
...
Transcript 937 ✓
...
```
This becomes unreliable.
---
# Dynamic Subagents
Instead of using model memory:
the model writes code that manages work.
Example:
```python
for transcript in transcripts:
    task(
        description=f"Summarize {transcript}"
    )
```
Now:
```text
Loop
```
tracks progress.
Not the model.
---
## Analogy
### Normal Delegation
Manager manually assigns:
```text
Take Box #1
Take Box #2
Take Box #3
...
```
### Dynamic Delegation
Manager creates automation:
```text
FOR EACH box:
    Assign Worker
```
Now it works for:
```text
10 Boxes
100 Boxes
1000 Boxes
```
without increasing cognitive burden.
---
## Key Insight
### Normal Delegation
The model decides:
```text
What to delegate
When to delegate
When to stop
```
### Dynamic Delegation
Code decides:
```text
What gets processed
When processing finishes
```
This is generally more reliable and scalable.
---
# Common Dynamic Orchestration Patterns
## 1. Classify and Act
```text
Ticket
   ↓
Classify
   ↓
Bug Agent
Feature Agent
Support Agent
```
Like a support desk routing requests.
---
## 2. Fan-Out and Synthesize
```text
100 Files
    ↓
100 Reviewers
    ↓
Combined Report
```
Most common large-scale pattern.
---
## 3. Adversarial Verification
```text
Reviewer Finds Bug
       ↓
Verifier Checks Bug
       ↓
Only Confirmed Bugs Survive
```
Useful for audits and code review.
---
## 4. Generate and Filter
```text
Generate 10 Ideas
       ↓
Score Them
       ↓
Keep Best Ideas
```
Common for brainstorming workflows.
---
## 5. Tournament
```text
A vs B → Winner
C vs D → Winner
Winner vs Winner
        ↓
Final Winner
```
Like a sports bracket.
---
## 6. Loop Until Done
```text
Search
  ↓
Found Something?
  ↓
Yes → Continue
No  → Stop
```
Useful for audits, investigations, and research.
---
# Dynamic Subagents ≈ Recursive Agents (RLM)
This is one of the most important concepts.
Instead of:
```text
One Massive Context
```
use:
```text
Split
 ↓
Process
 ↓
Combine
```
---
## Example
A:
```text
1000-Page Document
```
becomes:
```text
Pages 1-100
Pages 101-200
Pages 201-300
...
```
Each chunk:
```text
Summarized Independently
```
Then:
```text
Combine Summaries
        ↓
Summarize Again
```
Result:
```text
Accurate processing of very large inputs
```
This is the essence of:
```text
Recursive Language Models (RLM)
```
and
```text
Recursive Agents (RA)
```
---
# Final Mental Model
```text
TodoListMiddleware
=
Project Board / Jira
Subagent
=
Specialist Employee
Main Agent
=
Team Manager
Delegation
=
Manager Assigns Work
Context Isolation
=
Employee Returns Report,
Not Raw Notes
Synchronous
=
Wait For Employees
Asynchronous
=
Employees Work In Background
Dynamic Subagents
=
Manager Writes Automation
To Coordinate Hundreds/
Thousands Of Workers
Recursive Agents (RA)
=
Break Huge Work Into Pieces,
Process Pieces Separately,
Combine Results
Recursive Language Models (RLM)
=
Hierarchical Divide-and-Conquer
For LLM Workloads
```
---
# Mapping to LangGraph
The closest mapping is:
```text
LangChain
=
Tools, Models, Prompts,
Agent Primitives
LangGraph
=
Workflow Engine +
State Machine +
Execution Runtime
Deep Agents
=
Opinionated Multi-Agent Framework
Built on Top of LangGraph
Subagents
=
Specialized Worker Nodes
Dynamic Subagents
=
Nodes Created / Orchestrated
Programmatically at Runtime
TodoListMiddleware
=
Execution Plan Stored
Inside Graph State
```
---
# One-Line Summary
Deep Agents extends LangGraph by adding structured planning (`TodoListMiddleware`), delegation (`Subagents`), and large-scale programmatic orchestration (`Dynamic Subagents`) so complex tasks can be broken into manageable pieces and executed reliably without overwhelming a single agent's context window.

