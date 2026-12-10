# LangChain Academy: Understanding Prebuilt Middleware

 

The image explains **5 important categories of prebuil**middleware in**angChain agents**.

 

These middleware components help make AI agents more reliable, cost-effective, secure, and capable of planning tasks.

 

Let's understand each with practical examples.

 

---

 

# 1. What is Middleware in LangChain?

 

**Middleware** is a component that intercepts an agent's execution to perform additional operations.

 

For example, an AI agent might:

 

1. Receive a user's question.

2. Call an LLM.

3. Execute a tool.

4. Call the LLM again.

5. Return the answer.

 

Middleware can intervene at specific points in this process.

 

## Real-Life Analogy

 

Imagine an AI agent is an employee working in an organization.

 

| Component | Real-Life Analogy |

|---|---|

| Agent | Employee |

| LLM | Employee's brain |

| Tools | Applications the employee uses |

| Middleware | Company policies and supervisors |

 

**Middleware controls how the employee performs certain operations.**

 

---

 

# 2. Reliability Middleware

 

Reliability middleware helps agents recover from failures.

 

## A. ModelRetryMiddleware

 

**Purpose:** Retry an LLM call when it fails.

 

### Example

 

Your agent calls GPT to generate an answer.

 

```text

Agent

  |

  v

GPT API Call

  |

  v

Error: Rate limit exceeded

  |

  v

ModelRetryMiddleware

  |

  | Wait 1 second

  v

Retry 1 -> Failed

  |

  | Wait 2 seconds

  v

Retry 2 -> Failed

  |

  | Wait 4 seconds

  v

Retry 3 -> Success

  |

  v

Agent continues

```

 

This increasing waiting period is called **exponential backoff**.

 

Instead of immediately failing, the agent retries.

 

## B. ToolRetryMiddleware

 

**Purpose:** Retry a tool execution when it fails.

 

### Example

 

An agent uses a weather API.

 

```text

Agent

  |

  v

Weather Tool

  |

  v

API Timeout

  |

  v

ToolRetryMiddleware

  |

  v

Retry Weather API

  |

  v

Success

```

 

### Key Difference

 

| Middleware | Retries |

|---|---|

| ModelRetryMiddleware | LLM calls |

| ToolRetryMiddleware | Tool calls |

 

> **Important:** Retries are most appropriate for temporary failures, such as timeouts or rate limits. Repeating a permanently invalid request usually will not help.

 

---

 

# 3. ModelFallbackMiddleware

 

**Purpose:** Switch to another LLM when the primary LLM fails.

 

Imagine your application uses two models:

 

- **Primary:** GPT

- **Backup:** Claude

 

### Execution

 

```text

User Question

     |

     v

    Agent

     |

     v

Primary Model (GPT)

     |

     v

   Failed

     |

     v

ModelFallbackMiddleware

     |

     v

Backup Model (Claude)

     |

     v

   Success

     |

     v

Final Answer

```

 

## Difference Between Retry and Fallback

 

| Retry | Fallback |

|---|---|

| Tries the failed operation again | Switches to an alternative model |

| Usually uses the same model | Uses a different model |

| Useful for temporary errors | Useful when the primary model is unavailable |

 

### Example

 

If GPT is temporarily overloaded:

 

- `ModelRetryMiddleware` retries GPT.

- `ModelFallbackMiddleware` switches to Claude.

 

**You can also combine these strategies.**

 

---

 

# 4. Cost and Safety Limits

 

AI agents can repeatedly call models and tools.

 

Without restrictions, this could lead to excessive API usage and cost.

 

LangChain provides two middleware components to control this.

 

## A. ModelCallLimitMiddleware

 

**Purpose:** Restrict the number of LLM calls.

 

### Example

 

You configure:

 

```python

ModelCallLimitMiddleware(

    run_limit=5

)

```

 

Suppose an agent executes:

 

```text

Model Call 1 -> Success

Model Call 2 -> Success

Model Call 3 -> Success

Model Call 4 -> Success

Model Call 5 -> Success

Model Call 6 -> Blocked

```

 

The middleware prevents additional model calls after the configured limit.

 

### Why Is It Useful?

 

Prevents agents from entering expensive or uncontrolled execution loops.

 

## B. ToolCallLimitMiddleware

 

**Purpose:** Restrict the number of tool executions.

 

### Example

 

Your agent has a web search tool.

 

You configure a limit of three searches.

 

```text

Search 1 -> Allowed

Search 2 -> Allowed

Search 3 -> Allowed

Search 4 -> Blocked

```

 

This helps control tool usage and external API costs.

 

### Key Difference

 

| Middleware | Controls |

|---|---|

| ModelCallLimitMiddleware | Number of LLM calls |

| ToolCallLimitMiddleware | Number of tool calls |

 

> **Remember:** These limits control call counts, not necessarily total token usage or actual monetary spending.

 

---

 

# 5. Privacy Middleware

 

## PIIMiddleware

 

PII stands for **Personally Identifiable Information**.

 

### Examples

 

- Email addresses

- Phone numbers

- Credit card numbers

- Other sensitive personal information

 

`PIIMiddleware` detects configured types of sensitive information and handles them according to the selected strategy.

 

## Example

 

User sends:

 

```text

My email is john@gmail.com.

Please summarize my account.

```

 

### Without Middleware

 

```text

LLM receives:

 

My email is john@gmail.com.

Please summarize my account.

```

 

### With PII Redaction

 

```text

LLM receives:

 

My email is [REDACTED_EMAIL].

Please summarize my account.

```

 

## Available Strategies

 

| Strategy | Behavior |

|---|---|

| Redact | Replace sensitive information with a placeholder |

| Mask | Hide part of the sensitive information |

| Block | Stop processing when configured PII is detected |

| Hash | Replace sensitive information with a deterministic hash |

 

> **Important:** PII detection is not guaranteed to identify every kind of sensitive information. The configured detectors and where the middleware is applied matter.

 

---

 

# 6. Planning Middleware

 

## TodoListMiddleware

 

This is especially important when studying **Deep Agents in LangChain Academy**.

 

`TodoListMiddleware` provides the agent with a `write_todos` tool.

 

The agent can use this tool to organize complex tasks.

 

## Example

 

User asks:

 

> Research LangChain, LangGraph, and LangSmith. Compare them and prepare a report.

 

Without planning middleware, the agent might start working immediately without explicitly tracking the individual steps.

 

### With TodoListMiddleware

 

### Step 1: Agent Creates a Plan

 

```python

write_todos([

    "Research LangChain",

    "Research LangGraph",

    "Research LangSmith",

    "Compare all three",

    "Prepare final report"

])

```

 

### Step 2: Agent Executes Tasks

 

```text

[Completed] Research LangChain

 

[Completed] Research LangGraph

 

[In Progress] Research LangSmith

 

[Pending] Compare all three

 

[Pending] Prepare final report

```

 

### Step 3: Agent Updates the Plan

 

As tasks are completed, the agent updates their statuses.

 

### Step 4: Agent Finishes

 

```text

[Completed] Research LangChain

[Completed] Research LangGraph

[Completed] Research LangSmith

[Completed] Compare all three

[Completed] Prepare final report

```

 

## Why Is This Useful?

 

Complex agents may execute many steps.

 

`TodoListMiddleware` helps agents:

 

1. Break complex tasks into smaller tasks.

2. Track progress.

3. Identify unfinished tasks.

4. Update plans during execution.

 

> **Important:** It supports planning, but it does not guarantee that the agent will follow its plan correctly.

 

---

 

# 7. How All Middleware Components Work Together

 

Imagine you are building an **AI research agent**.

 

The user asks:

 

> Research the top five AI frameworks and generate a comparison report.

 

You configure the following middleware:

 

| Middleware | Responsibility |

|---|---|

| TodoListMiddleware | Creates a research plan |

| ModelRetryMiddleware | Retries failed LLM requests |

| ToolRetryMiddleware | Retries failed search requests |

| ModelFallbackMiddleware | Switches to a backup LLM |

| ModelCallLimitMiddleware | Limits LLM calls |

| ToolCallLimitMiddleware | Limits search tool calls |

| PIIMiddleware | Protects configured sensitive information |

 

## Example Execution Flow

 

```text

USER

 |

 v

AI RESEARCH AGENT

 |

 v

PIIMiddleware

 |

 | Handle sensitive information

 v

TodoListMiddleware

 |

 | Create research plan

 v

LLM CALL

 |

 |-- ModelRetryMiddleware

 |       |

 |       | Retry temporary failures

 |

 |-- ModelFallbackMiddleware

 |       |

 |       | Switch model if needed

 |

 v

SEARCH TOOL

 |

 |-- ToolRetryMiddleware

 |       |

 |       | Retry temporary failures

 |

 v

RESEARCH RESULTS

 |

 v

LLM GENERATES REPORT

 |

 v

FINAL ANSWER

```

 

### Throughout Execution

 

- `ModelCallLimitMiddleware` monitors model calls.

- `ToolCallLimitMiddleware` monitors tool calls.

 

> **Note:** This is a conceptual flow, not the exact internal execution order. Middleware hooks can operate at different stages, and their ordering can affect behavior.

 

---

 

# 8. Important Concept for LangChain Academy

 

**Middleware is not the same as an agent or a tool.**

 

| Component | Responsibility | Example |

|---|---|---|

| Agent | Decides what to do next | Research agent |

| LLM | Performs language reasoning and generation | GPT, Claude |

| Tool | Performs an external operation | Web search |

| Middleware | Controls or modifies execution | ModelRetryMiddleware |

 

## Remember This Analogy

 

Imagine a software development company:

 

| Component | Real-Life Analogy |

|---|---|

| Agent | Software developer |

| LLM | Developer's reasoning capability |

| Tools | IDE, GitHub, database |

| TodoListMiddleware | Project manager tracking tasks |

| ModelRetryMiddleware | Retry a failed operation |

| ModelFallbackMiddleware | Use a backup service |

| ModelCallLimitMiddleware | Resource usage policy |

| PIIMiddleware | Data protection policy |

 

---

 

# 9. Key Takeaways

 

**LangChain middleware adds execution controls and supporting capabilities around an agent without requiring you to implement every behavior manually.**

 

For LangChain Academy, remember these five categories:

 

1. **Reliability**

   - Retry failed model calls.

   - Retry failed tool calls.

   - Switch to backup models.

 

2. **Cost and Safety**

   - Limit model calls.

   - Limit tool calls.

   - Prevent uncontrolled execution loops.

 

3. **Privacy**

   - Detect sensitive information.

   - Redact, mask, hash, or block PII.

 

4. **Planning**

   - Create task lists.

   - Track task progress.

   - Update plans during execution.

 

5. **Middleware Composition**

   - Combine multiple middleware components.

   - Build more reliable and secure agents.

   - Add execution controls without rewriting agent logic.

 

---

 

# 10. Quick Revision Table

 

| Middleware | Main Purpose | Example |

|---|---|---|

| ModelRetryMiddleware | Retry failed LLM calls | Retry GPT after timeout |

| ToolRetryMiddleware | Retry failed tool calls | Retry weather API |

| ModelFallbackMiddleware | Switch to backup LLM | GPT → Claude |

| ModelCallLimitMiddleware | Restrict LLM calls | Maximum 5 model calls |

| ToolCallLimitMiddleware | Restrict tool calls | Maximum 3 searches |

| PIIMiddleware | Protect personal information | Redact email addresses |

| TodoListMiddleware | Plan and track tasks | Create research checklist |

 

## Final Summary

 

**Middleware = Additional functionality that controls or modifies an AI agent's execution.**

 

Remember:

 

- **Retry:** Try again.

- **Fallback:** Try another model.

- **Call Limit:** Stop excessive calls.

- **PII:** Protect sensitive information.

- **Todo List:** Plan and track work.

 

These middleware components are especially useful when building production-ready LangChain agents.
