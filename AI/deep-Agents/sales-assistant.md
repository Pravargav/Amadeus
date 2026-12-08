# Deep Agents: Sync vs Async Subagents and the Sales Assistant Architecture
## Core Design Pattern
A very important Deep Agents design pattern is:
> Use **synchronous (sync) subagents** when the supervisor needs the answer immediately.
>
> Use **asynchronous (async) subagents** when the work can continue in the background.
---
# Part 1: Sales Assistant (Lesson 5.3)
The key lesson from the Sales Assistant example is:
Most of the agent's intelligence is **not implemented in Python code**.
Instead, the behavior comes from:
- `AGENTS.md` (operating manual)
- `skills/*` (playbooks)
- Subagents
- Tools
The Python code is mostly wiring these components together.
---
## Company Analogy
Imagine Jane Peacock runs a company.
### CEO (Main Agent)
```python
create_deep_agent(...)
```
The main agent acts like the CEO.
It receives requests such as:
- Process quote request
- Create newsletter
- Generate territory report
The CEO doesn't do all the work personally.
It delegates work to specialists.
---
## Specialist Subagents
### 1. Chinook Analyst
```text
chinook-analyst
```
Responsibilities:
- Query database
- Find customers
- Check sales
- Add customers
Real-world analogy:
> Database Analyst
---
### 2. Quote Reviewer
```text
quote-reviewer
```
Responsibilities:
- Review quotes
- Verify calculations
Real-world analogy:
> Senior Manager reviewing proposals before approval.
---
### 3. Inbox Manager
```text
inbox-manager
```
Responsibilities:
- Read emails
- Draft emails
Real-world analogy:
> Executive Assistant managing Outlook.
---
### 4. Genre Researcher
```text
genre-researcher
```
Responsibilities:
- Search internet
- Research music trends
Real-world analogy:
> Market Research Team
---
## Why Email Tools Belong Only to Inbox Manager
Example:
```python
mail_tools = await client.get_tools()
inbox_manager = {
    "tools": mail_tools
}
```
Only the Inbox Manager receives email tools.
The Main Agent does not.
### Reason
Approval workflow:
```python
interrupt_on = {
    "mail_create_draft": APPROVE_EDIT_REJECT
}
```
If the Main Agent had direct email access:
```python
mail_create_draft(...)
```
it could bypass approval.
That would be risky.
### Real-World Analogy
Imagine:
- CEO requests an email
- Executive Assistant prepares the draft
- Human approves
- Email is sent
The CEO does not have direct Outlook permissions.
This guarantees governance and approval.
---
# Why AGENTS.md and Skills Are Powerful
Traditional software approach:
```python
if task == "newsletter":
    do_a()
    do_b()
    do_c()
```
Deep Agents approach:
```text
AGENTS.md
skills/*
```
The LLM reads instructions and determines how to act.
Behavior is defined through:
- Natural language instructions
- Playbooks
- Procedures
rather than hardcoded logic.
---
## Deep Agents Philosophy
Instead of coding workflows:
```python
if condition:
    execute_step()
```
you describe workflows:
```text
When creating newsletters:
1. Perform research
2. Collect references
3. Generate summary
4. Produce final draft
```
The LLM follows the playbook.
---
# Part 2: Async Subagents (Lesson 5.4)
This lesson introduces asynchronous delegation.
---
## Synchronous (Sync) Subagent
Imagine:
You ask your manager:
> "Can you get the revenue numbers?"
Workflow:
```text
You
 ↓
Manager
 ↓
Analyst
 ↓
Manager waits
 ↓
Gets answer
 ↓
Replies
```
The manager cannot continue until the analyst finishes.
In Deep Agents:
```python
task()
```
The supervisor blocks and waits.
---
## Asynchronous (Async) Subagent
Imagine:
You ask:
> "Perform a 3-day market research study."
Manager replies:
> "Research team has started. Task ID = 123"
Immediately.
You can continue asking questions while research proceeds.
Later:
```text
What's the status of task 123?
```
Manager checks and reports progress.
---
## Biggest Misconception
Many people think:
```text
Async = Parallel
```
Not exactly.
The more important concept is:
```text
Supervisor does NOT wait.
```
That is the true meaning of async.
Parallel execution is simply a common consequence.
---
# Why Async Uses Remote Deployment
Sync subagent:
```python
create_agent(...)
```
Typically runs in the same process.
Async subagent:
```python
AsyncSubAgent(
    graph_id="research_agent",
    url="..."
)
```
Typically runs elsewhere:
- Localhost
- LangGraph Server
- LangSmith Deployment
- Another Machine
- Another Container
---
## Real-World Analogy
### Sync
```text
Ask coworker sitting next to you.
Wait for answer.
```
### Async
```text
Submit ticket to another department.
Receive ticket number.
Continue your work.
```
The department works independently.
---
# The Five Async Management Tools
These tools manage background work.
---
## 1. start_async_task
Starts a task.
```python
start_async_task(...)
```
Returns immediately:
```text
task_id = abc123
```
### Analogy
Submitting a support ticket.
```text
Ticket #123 Created
```
---
## 2. check_async_task
Checks status.
```python
check_async_task(task_id)
```
Possible responses:
```text
RUNNING
SUCCESS
FAILED
```
### Analogy
Checking the status of a support ticket.
---
## 3. list_async_tasks
Shows all tasks.
Example:
```text
Ticket 123 → Running
Ticket 456 → Completed
Ticket 789 → Cancelled
```
Useful for task management and monitoring.
---
## 4. update_async_task
One of the most powerful async capabilities.
Initial request:
```text
Create newsletter covering:
- Rock
- Jazz
- Pop
```
Later:
```text
Actually only cover Jazz.
```
Instead of creating a new task:
```python
update_async_task(...)
```
Existing work continues.
Same:
- Task
- Thread
- Context
Updated instructions.
### Analogy
Calling a project team and changing requirements mid-project.
---
## 5. cancel_async_task
Stops background work.
```python
cancel_async_task(...)
```
### Analogy
Closing a support ticket because it is no longer needed.
---
# Why check_async_task Is Not Automatic
A common misunderstanding:
```text
Task finishes
        ↓
Result automatically appears
```
This is not the default behavior.
Actual flow:
```text
Start task
     ↓
Receive task ID
     ↓
Do other work
     ↓
Later check status
```
This prevents wasteful polling.
Bad architecture:
```text
check
check
check
check
check
```
Continuous polling wastes resources.
Deep Agents intentionally avoid this.
---
# Where Async Task State Lives
Extremely important concept.
Task information is stored in:
```python
state["async_tasks"]
```
Example:
```python
{
    "task_id": "abc123",
    "run_id": "xyz789",
    "status": "running"
}
```
---
## Why Store Tasks in State?
Conversation history may be compacted.
Example:
```text
Old messages removed
```
But task information still survives.
### Real-World Analogy
Conversation History:
```text
Email chain
```
Async Task Registry:
```text
Project Management System
```
Even if emails disappear, the project remains tracked.
---
# Part 3: Advanced Sales Assistant (Lesson 5.5)
This lesson combines:
1. Async Subagents
2. Sandboxes
---
# Sandbox Concept
Earlier approach:
```python
render_pie_chart()
```
Dedicated chart tools.
Very limited.
---
## LangSmith Sandbox
Instead of specialized tools:
```python
pandas
numpy
matplotlib
```
The agent can write and run code directly.
More flexible.
---
## Real-World Analogy
Earlier:
```text
Employee gets a calculator.
```
Now:
```text
Employee gets an entire laptop.
```
The employee can solve many different problems.
---
# One Sandbox per Thread
Conversation A:
```text
Sandbox A
```
Conversation B:
```text
Sandbox B
```
Each thread gets its own isolated environment.
---
## Why Isolation Matters
AI-generated code can be dangerous.
Example:
```bash
rm -rf /
```
A sandbox protects:
- Host machine
- Secrets
- Filesystem
- Environment
- Credentials
The generated code runs safely inside isolation boundaries.
---
# Newsletter Generation Becomes Async
### Before
```text
User asks for newsletter
           ↓
Research
           ↓
Research
           ↓
Research
           ↓
Return result
```
User waits the entire time.
Possibly minutes.
---
### After
```text
User asks for newsletter
           ↓
start_async_task()
           ↓
Task ID returned
           ↓
User continues chatting
```
Meanwhile:
```text
Research runs in background
```
Much better user experience.
---
# Final Mental Model
```text
User
 |
 v
Main Sales Assistant
 |
 +----------------------+
 |                      |
 v                      v
Sync Subagents      Async Subagents
(wait)             (background)
Analyst            Newsletter Agent
Reviewer
Inbox Manager
 |
 v
Database
Mail
Skills
Sandbox
```
---
# Rule of Thumb
| Use Sync Subagent When | Use Async Subagent When |
|------------------------|------------------------|
| Need result immediately | Can continue without result |
| Fast operation | Long-running operation |
| Database query | Deep research |
| Validation | Newsletter generation |
| Price calculation | Market analysis |
| Review step | Multi-minute workflow |
---
# Biggest Takeaway
Deep Agents follows a layered architecture where:
- **AGENTS.md** defines operating procedures.
- **skills/** define reusable playbooks.
- **Sync subagents** handle specialist work that requires an immediate answer.
- **Async subagents** handle long-running background work.
- **Sandboxes** provide safe code execution environments.
- **Python code primarily acts as orchestration glue.**
The system's intelligence comes less from traditional programming and more from well-designed instructions, skills, specialist agents, and tool ecosystems connected through a simple:
```python
create_deep_agent(...)
```
interface.


