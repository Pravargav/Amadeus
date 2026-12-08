# Deep Agents Workspace: Filesystem, Shell, and Interpreter
This lesson explains how a **Deep Agent** gets a workspace to operate in and clarifies three concepts that are often confused:
1. **Filesystem** → Where files are stored
2. **Shell** → Where commands run
3. **Interpreter** → Where code executes inside the agent loop
---
# Big Picture
Think of a Deep Agent as a software developer.
A developer needs:
- A folder to store files
- A terminal to run commands
- A runtime to execute code
A Deep Agent needs exactly the same things.
```text
Deep Agent
│
├── Filesystem (files)
├── Shell (commands)
└── Interpreter (code execution)
```
---
# 1. Filesystem
The **filesystem** is simply the agent's working folder.
Example:
```text
notes.txt
plan.md
report.pdf
results.json
```
The agent can perform operations such as:
```python
read_file()
write_file()
edit_file()
ls()
glob()
grep()
```
This is very similar to a human developer using VS Code.
## Example
**User:**
> Analyze 100 documents and create a summary
**Agent:**
```text
1. Read document1
2. Read document2
...
3. Write summary.md
```
The filesystem stores all intermediate and final files.
---
## Important Concept
The agent always sees the same file tools:
```python
read_file()
write_file()
edit_file()
ls()
glob()
grep()
```
However, **where those files are physically stored depends on the backend implementation.**
---
# Backend = Storage Implementation
Consider this Python function:
```python
save_file()
```
The file could be stored in:
- Local disk
- Amazon S3
- Azure Blob Storage
- Database
The caller doesn't care where it ends up.
Similarly:
```python
write_file("notes.txt")
```
The Deep Agent uses the same API, while the backend decides where the file is actually stored.
---
# Filesystem Backends
## 1. StateBackend
Default backend.
Files are stored inside the thread state.
Think:
```text
ChatGPT conversation memory
```
Files exist only within that conversation/thread.
Example:
```python
backend = StateBackend()
```
### Good For
- Scratch notes
- Temporary plans
- Intermediate work
- Conversation-scoped artifacts
---
## 2. FilesystemBackend
Stores files on actual disk.
Example:
```python
backend = FilesystemBackend(
    root_dir="/project"
)
```
Now:
```python
write_file("/report.txt")
```
creates:
```text
/project/report.txt
```
on the machine.
---
## 3. CompositeBackend
Acts like a router between multiple storage backends.
Example:
```text
/scratch/*     → StateBackend
/reference/*  → Local Disk
```
Agent writes:
```text
/reference/api_docs.md
```
Result:
```text
Stored on local disk
```
Agent writes:
```text
/temp_notes.md
```
Result:
```text
Stored in thread state
```
### Analogy
Very similar to Kubernetes traffic routing:
```text
Route A → Service A
Route B → Service B
```
Here:
```text
Path A → Backend A
Path B → Backend B
```
---
## 4. Custom Backend
You can implement your own storage backend.
Examples:
- GitHub
- Amazon S3
- SharePoint
- MongoDB
- Redis
As long as it exposes:
```python
read_file()
write_file()
ls()
...
```
the agent can use it seamlessly.
---
# Filesystem Permissions
Permissions determine what operations are allowed.
Example:
```python
FilesystemPermission(
    operations=["write"],
    paths=["/reference/"],
    mode="deny"
)
```
Meaning:
```text
✅ Can read /reference/
❌ Cannot write /reference/
```
### Similar To
- Linux `chmod`
- AWS IAM policies
- Kubernetes RBAC
---
# 2. Shell
The filesystem stores files.
The **shell executes commands**.
Examples:
```bash
ls
npm install
pytest
javac Main.java
```
Within Deep Agents, the shell is exposed through:
```python
execute()
```
Example:
```python
execute("pytest")
```
The backend runs:
```bash
pytest
```
and returns the results.
---
# Filesystem vs Shell
Think of:
```text
Filesystem = Hard Drive
Shell      = Terminal
```
```text
Hard Drive
    stores files
Terminal
    runs commands
```
These are separate concepts.
A backend may support:
```text
✅ Filesystem only
or
✅ Filesystem + Shell
```
---
# LocalShellBackend
Runs commands directly on your machine.
Example:
```python
execute("rm -rf test")
```
actually performs:
```bash
rm -rf test
```
on your computer.
### No Isolation
Think of the agent as:
> A junior developer sitting at your keyboard.
Whatever it types:
```bash
git reset --hard
rm -rf
docker system prune
```
will really happen.
This is why documentation repeatedly warns:
> Do not use in production.
---
# Sandbox Backend
A sandbox is an isolated computer.
Examples:
- Docker container
- Virtual Machine (VM)
- Remote cloud sandbox
- LangSmith Sandbox
---
## Analogy
Instead of giving a junior developer your real laptop:
```text
❌ Real machine
```
you provide:
```text
✅ Disposable virtual machine
```
Now if they execute:
```bash
rm -rf /
```
Only the sandbox is affected.
The host machine survives.
---
# Sandbox as Tool vs Agent in Sandbox
Two common architectures exist.
---
## Agent In Sandbox
```text
LLM
 |
Sandbox
 |
Commands
```
Everything runs inside the sandbox.
Including:
- API keys
- Files
- Processes
---
## Sandbox As Tool
```text
LLM Agent
     |
     | execute()
     ↓
 Sandbox
```
The agent stays outside.
Only command execution happens inside the sandbox.
This is the model used by **Deep Agents**.
---
# Why LangSmith Sandbox Exists
Suppose code needs access to:
- GitHub token
- Slack token
- Jira token
The challenge:
Agent-generated code is untrusted.
You don't want:
```python
print(os.environ)
```
to expose secrets.
---
## Solution: Authentication Proxy
```text
Agent Code
     |
     | API Request
     ↓
 Auth Proxy
     |
     | attaches credentials
     ↓
 GitHub
```
The generated code never sees the actual credentials.
### Major Benefit
✅ Secure access to external services without exposing secrets.
---
# 3. Interpreter
This is the most misunderstood component.
Many people assume:
```text
Interpreter = Shell
```
This is incorrect.
---
## Shell
Runs external processes.
Examples:
```bash
python script.py
node app.js
pytest
npm install
```
---
## Interpreter
Runs code directly inside the agent loop.
Characteristics:
- No process creation
- No terminal
- No container required
- No VM required
It simply executes JavaScript logic internally.
---
# Mental Model
### Shell
```text
Agent
 ↓
Spawn Process
 ↓
Run Command
```
---
### Interpreter
```text
Agent
 ↓
Execute JS Directly
```
Much lighter and faster.
---
# Why the Interpreter Exists
Suppose the agent needs to:
```text
1. Call tool
2. Inspect results
3. Call another tool
4. Repeat 100 times
```
Without an interpreter:
```text
LLM
 ↓
Tool Call
 ↓
LLM
 ↓
Tool Call
 ↓
LLM
 ↓
Tool Call
```
100 iterations may require 100 model invocations.
Problems:
- Expensive
- Slow
- Large context growth
---
## With an Interpreter
```text
LLM
 ↓
Interpreter
 ↓
for loop
 ↓
100 tool calls
 ↓
Final result
 ↓
LLM
```
Only one or two model turns might be needed.
Major savings in:
- Cost
- Latency
- Context size
---
# Programmatic Tool Calling (PTC)
This is one of the most powerful features of the interpreter.
### Traditional Flow
```text
Tool Result
 ↓
LLM Context
 ↓
Tool Result
 ↓
LLM Context
```
Each tool result bloats the model context.
---
### With PTC
```javascript
const customers =
  await tools.searchCustomers()
const invoices =
  await tools.getInvoices(
    customers[0].id
  )
return summarize(invoices)
```
Intermediate data remains inside variables.
The LLM only receives the final summary.
Example:
```text
Customer A has 52 invoices
```
instead of hundreds of pages of raw data.
---
# LangGraph Analogy
Since LangGraph is familiar territory, this is a useful comparison.
---
## Without Interpreter
Every step returns to the LLM.
```text
LLM
 ↓
Tool A
 ↓
LLM
 ↓
Tool B
 ↓
LLM
 ↓
Tool C
```
Lots of cycles.
---
## With Interpreter
The interpreter acts like a mini workflow engine inside a single node.
```text
LLM
 ↓
Interpreter Node
 ├─ Tool A
 ├─ Tool B
 ├─ Tool C
 └─ Tool D
 ↓
LLM
```
One graph step.
Many internal operations.
---
# Interpreter vs Shell
| Feature | Interpreter | Shell |
|----------|------------|--------|
| Language | JavaScript | Any runtime |
| Filesystem Access | ❌ Direct access | ✅ |
| Network Access | ❌ Direct access | ✅ |
| External Packages | ❌ | ✅ |
| Loops | ✅ | ✅ |
| Tool Orchestration | ✅ Excellent | Not primary purpose |
| Run Tests | ❌ | ✅ |
| Install Packages | ❌ | ✅ |
| Compile Code | ❌ | ✅ |
---
# Interview-Level Understanding
A common misconception is:
```text
Environment = Backend
```
This is incorrect.
The actual architecture is:
```text
Environment
│
├── Filesystem
├── Execute (Shell)
└── Interpreter
      │
      └── Programmatic Tool Calling (PTC)
Backend
├── Filesystem Storage
└── Optional Shell Execution
```
### Responsibilities
#### Backend Provides
- Filesystem implementation
- Optional shell execution
- Storage routing
- Permissions
#### Interpreter Provides
- Code execution
- Loops
- Programmatic Tool Calling (PTC)
- Tool orchestration
- Efficient multi-step workflows
The interpreter is **separate from the backend**.
---
# Quick Analogy Summary
Imagine a software developer:
| Developer Tool | Deep Agent Equivalent |
|----------------|----------------------|
| Project Folder | Filesystem |
| Disk/S3/SharePoint Storage | Backend |
| Terminal | Shell (`execute`) |
| Disposable VM | Sandbox |
| Python/JavaScript Logic | Interpreter |
---
# One-Line Summary
A **Deep Agent** works like a software developer:
- **Filesystem** = the project folder where files live.
- **Backend** = determines where those files are actually stored (thread state, disk, S3, SharePoint, etc.).
- **Shell (`execute`)** = the terminal used to run commands.
- **Sandbox** = a safe isolated machine for command execution.
- **Interpreter (`eval`)** = a lightweight JavaScript runtime inside the agent that performs loops, calculations, and Programmatic Tool Calling (PTC) without repeatedly invoking the LLM.
