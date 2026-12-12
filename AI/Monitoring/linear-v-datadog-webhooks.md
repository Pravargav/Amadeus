# Monitoring Errors and Latency in LangSmith

This LangChain Academy lesson explains how to monitor AI agents in production, detect failures automatically, and notify your team using **Linear** and **Datadog**.

Let's understand it step by step with a real-world example.

## 1. First, Understand the Big Picture

Imagine you've built an AI customer support agent using LangGraph.

Your agent performs these tasks:

1. Receives a customer's question.
2. Calls an LLM to understand the question.
3. Uses a tool to retrieve customer information.
4. Generates a response.
5. Returns the response to the customer.

Now imagine your agent is deployed in production and handles **10,000 requests daily**.

Three major problems can occur:

| Problem | Example | Monitoring |
|---|---|---|
| Error | Agent crashes while fetching customer data | Error monitoring |
| Latency | Agent takes 20 seconds instead of 3 seconds | Latency monitoring |
| Poor response quality | Agent responds quickly but gives incorrect information | User sentiment monitoring |

> **Important:** An agent can be technically successful but still provide a bad user experience.

That's why LangSmith supports different types of monitoring.

---

## 2. Error Monitoring: LangSmith + Linear

### What is error monitoring?

Error monitoring detects when your agent fails during execution.

For example:

```text
Customer: "What is my order status?"
    ↓
LangGraph Agent
    ↓
LLM understands question
    ↓
Calls get_order_status()
    ↓
Database connection fails ❌
    ↓
Agent returns an error
```

Without monitoring, your developers might not realize something is broken until customers complain.

With LangSmith monitoring, you can detect errors automatically.

### How does LangSmith detect errors?

LangSmith collects execution traces. A trace records the steps involved in an agent execution.

```text
Trace: Customer Support Agent
├── LLM Call                 ✅
├── Retrieve Customer Data   ✅
├── Get Order Status         ❌
│   └── DatabaseTimeoutError
└── Agent Response           ❌
```

LangSmith can identify which execution step failed. This makes debugging much easier.

---

## 3. What Is an Error Alert?

An **alert** is an automated notification triggered when a monitored metric crosses a configured threshold.

In your lesson, the alert configuration is:

| Setting | Value | Meaning |
|---|---|---|
| Metric | Errored Runs | Monitor failed executions |
| Threshold | 1 | Trigger when the error count reaches the configured threshold |
| Aggregation window | 5 minutes | Evaluate errors within a five-minute window |
| Notification | Linear webhook | Send the alert to Linear |

### Example

Imagine your agent processes these requests:

| Time | Request | Status |
|---|---|---|
| 10:00 | Request 1 | ✅ Success |
| 10:01 | Request 2 | ✅ Success |
| 10:02 | Request 3 | ❌ Error |
| 10:03 | Request 4 | ✅ Success |
| 10:04 | Request 5 | ✅ Success |

Within five minutes, one request failed. Because your threshold is 1, the alert condition is met.

**But what happens after LangSmith detects the error?** That's where Linear comes in.

---

## 4. Why Integrate LangSmith with Linear?

**Linear** is an issue-tracking tool, similar in purpose to Jira.

Developers use it to:

- Create bug tickets.
- Assign issues to developers.
- Track issue status.
- Manage engineering work.

LangSmith detects problems, while Linear helps teams manage the work needed to fix them.

### Without Linear integration

```text
Agent fails
    ↓
LangSmith detects error
    ↓
Developer manually checks LangSmith
    ↓
Developer manually creates ticket
    ↓
Developer investigates
```

### With Linear integration

```text
Agent fails
    ↓
LangSmith detects error
    ↓
Alert condition is met
    ↓
Webhook sends HTTP request
    ↓
Linear API receives request
    ↓
Linear creates issue automatically
    ↓
Developer investigates
```

**Key distinction:**

- **LangSmith:** Detects the problem.
- **Linear:** Tracks the problem until it's resolved.

### What is a webhook here?

A **webhook** allows one application to automatically send an HTTP request to another application when an event occurs.

Your lesson uses:

[Linear GraphQL API](https://api.linear.app/graphql)

This is Linear's GraphQL API endpoint. LangSmith sends a GraphQL mutation to create an issue.

The request contains:

- `teamId`: Identifies the Linear team.
- `title`: The issue title.
- `description`: Information about the alert.
- `priority`: The issue priority.

For example, Linear might create:

```text
Issue: ENG-245

Title:
LangSmith: Error rate spike detected

Description:
Errors exceeded threshold.

Alert Rule:
Production Agent Errors

Triggered Value:
1

Priority:
Urgent
```

The developer can then investigate the error in LangSmith.

> **Note:** The example describes the intended integration. Actual alert delivery and issue creation depend on valid credentials and webhook configuration.

---

## 5. How Do Developers Investigate Errors?

Once the alert fires, developers need to understand why the agent failed.

LangSmith provides two approaches.

### Method 1: LangSmith UI

Developers can:

1. Open their tracing project.
2. Filter runs by error status.
3. Select the relevant time window.
4. Open a failed trace.
5. Examine the trace tree.
6. Identify the failing tool, model call, or chain.

Example:

```text
Agent Execution
    ↓
LLM Call ✅
    ↓
Database Tool ❌
    ↓
Error: Connection Timeout
```

Now the developer knows that the database tool is the immediate failure point.

### Method 2: LangSmith CLI with a coding agent

Instead of manually investigating hundreds of traces, a coding agent can query them programmatically.

For example:

```text
100 failed traces
       ↓
Coding agent analyzes errors
       ↓
Groups similar failures
       ↓
Findings:
60 → Database timeouts
25 → Model API errors
15 → Invalid tool inputs
```

This helps identify recurring problems.

---

## 6. Error Dashboards in LangSmith

LangSmith provides dashboards to understand error trends.

| Dashboard | What it tells you |
|---|---|
| Successful vs. errored runs | How many executions succeeded or failed |
| Trace error rate | Percentage of traces containing errors |
| Error rate by tool type | Which tools fail most frequently |
| Error rate by run type | Whether failures occur in LLM, chain, or tool runs |

For example, suppose your agent executes 1,000 requests:

- 950 succeed.
- 50 fail.

Then:

**Error Rate = (50 / 1000) × 100 = 5%**

A rising error rate might indicate a production regression.

---

## 7. Latency Monitoring: LangSmith + Datadog

Now let's understand the second part of your lesson.

### What is latency?

**Latency** is the time required to complete an operation.

For example:

```text
Customer sends question
    ↓
Agent processes request
    ↓
Agent returns answer
```

Suppose the entire process takes 3 seconds.

**End-to-end latency = 3 seconds**

Now imagine it suddenly takes 20 seconds.

The agent might still return a correct response. There is no error. But the user experience is poor.

That's why error monitoring alone is insufficient.

---

## 8. What Is a Latency Alert?

A latency alert detects when execution time exceeds an acceptable limit.

Your lesson uses:

| Setting | Value |
|---|---|
| Metric | Latency |
| Threshold | Application-specific |
| Aggregation method | Average |
| Aggregation window | 5 minutes |
| Notification | Datadog webhook |

### Example

Suppose you configure:

**Average latency threshold = 10 seconds**

Your agent processes five requests:

| Request | Latency |
|---|---|
| Request 1 | 5 seconds |
| Request 2 | 8 seconds |
| Request 3 | 12 seconds |
| Request 4 | 15 seconds |
| Request 5 | 20 seconds |

Average latency:

$$
\frac{5+8+12+15+20}{5}=12\text{ seconds}
$$

Since:

$$
12 > 10
$$

The latency alert condition is met. LangSmith can then send a notification to Datadog.

> **Important:** With average aggregation, one slow request doesn't necessarily trigger an alert. The aggregated average must cross the threshold.

---

## 9. Why Integrate LangSmith with Datadog?

This is one of the most important concepts in the lesson.

**If LangSmith already monitors latency, why do we need Datadog?**

Because they monitor different parts of your application.

### LangSmith monitors AI agent behavior

LangSmith provides visibility into:

- LLM calls.
- Prompts and responses.
- Token usage.
- Tool execution.
- Agent traces.
- Model latency.
- Retry loops.

### Datadog monitors infrastructure and application performance

Datadog provides visibility into:

- CPU usage.
- Memory consumption.
- Network latency.
- Server performance.
- Application performance.
- Downstream service health.

### Practical example

Your agent normally responds in 3 seconds. Suddenly, response time increases to 20 seconds.

What caused the slowdown?

**Scenario A: Infrastructure problem**

```text
Agent latency: 20 seconds
    ↓
Datadog investigation
    ↓
CPU utilization: 98%
    ↓
Server overloaded
```

Datadog helps identify the infrastructure bottleneck.

**Scenario B: LLM problem**

```text
Agent latency: 20 seconds
    ↓
LangSmith investigation
    ↓
LLM Call 1: 4 seconds
LLM Call 2: 5 seconds
LLM Call 3: 8 seconds
    ↓
Multiple retries detected
```

LangSmith helps identify the agent-level bottleneck.

### Comparison

| Feature | LangSmith | Datadog |
|---|---|---|
| LLM traces | ✅ | Not its primary focus |
| Prompts and completions | ✅ | Requires suitable LLM instrumentation |
| Tool execution | ✅ | Possible with instrumentation |
| Token usage | ✅ | Possible with LLM integrations |
| CPU and memory | Not its primary focus | ✅ |
| Infrastructure monitoring | Limited | ✅ |
| Application performance monitoring | AI-focused | ✅ |
| Agent debugging | ✅ | Complementary capabilities |

### Simple analogy

Imagine an AI agent is a restaurant.

- **LangSmith** monitors the chef: how the food is prepared, which ingredients are used, and why preparation is slow.
- **Datadog** monitors the restaurant infrastructure: electricity, kitchen equipment, ventilation, and delivery systems.

Both help diagnose delays, but from different perspectives.

---

## 10. How Does the Datadog Webhook Work?

The workflow is similar to the Linear integration.

```text
AI Agent
    ↓
Response becomes slow
    ↓
LangSmith detects latency spike
    ↓
Latency threshold exceeded
    ↓
Webhook sends HTTP request
    ↓
Datadog Events API
    ↓
Event appears in Datadog
    ↓
Engineer investigates
```

Your lesson uses the endpoint:

[Datadog Events API](https://api.datadoghq.com/api/v1/events)

The webhook sends information such as:

```json
{
  "title": "LangSmith Latency Alert",
  "text": "Average latency exceeded threshold",
  "priority": "normal",
  "tags": [
    "source:langsmith",
    "alert_type:latency"
  ],
  "alert_type": "warning"
}
```

Datadog receives the event. Engineers can view it alongside their infrastructure metrics.

### Why use Workspace Secrets?

The Datadog webhook requires an API key.

Instead of hardcoding the key into every alert, the lesson recommends storing it as a LangSmith Workspace Secret.

Benefits:

- Better credential management.
- Reuse across multiple alerts.
- Easier key rotation.

---

## 11. Latency Dashboards in LangSmith

LangSmith provides several latency dashboards.

| Dashboard | Purpose |
|---|---|
| Trace latency | Measures complete agent execution time |
| LLM call latency | Measures time spent on LLM calls |
| Latency by tool call | Identifies slow tools |
| Latency by run type | Compares latency across chains, tools, and LLM runs |

### Example

Suppose an agent takes 15 seconds.

LangSmith reveals:

```text
Total Agent Execution: 15 seconds

LLM Call:         3 seconds
Database Tool:    9 seconds
Second LLM Call:  3 seconds
```

The database tool accounts for most of the execution time. Developers can focus their optimization efforts there.

---

## 12. How Do Error, Latency, and User Sentiment Monitoring Work Together?

This connects the current lesson to the previous and next lessons in LangChain Academy.

Consider three scenarios.

### Scenario 1: Agent crashes

```text
User asks question
    ↓
Agent encounters error
    ↓
LangSmith detects failure
    ↓
Linear issue created
    ↓
Developer fixes bug
```

**Monitoring:** Error monitoring

### Scenario 2: Agent becomes slow

```text
User asks question
    ↓
Agent takes 25 seconds
    ↓
LangSmith detects latency spike
    ↓
Datadog event created
    ↓
Engineer investigates performance
```

**Monitoring:** Latency monitoring

### Scenario 3: Agent gives incorrect answers

```text
User asks question
    ↓
Agent responds in 2 seconds
    ↓
No execution errors
    ↓
Answer is incorrect
    ↓
User gives negative feedback
    ↓
Sentiment monitoring detects issue
```

**Monitoring:** User sentiment monitoring

Notice that Scenario 3 would not necessarily be detected by error or latency monitoring.

The agent executed successfully and responded quickly, but its answer was wrong.

This is why all three monitoring signals are useful.

---

## 13. Where Does A/B Testing Fit?

The next lesson introduces **A/B testing**.

Imagine your agent has a latency problem.

### Current implementation: Version A

- Average latency: 12 seconds
- Error rate: 5%
- Positive user feedback: 70%

You optimize the prompts and tools.

### Updated implementation: Version B

- Average latency: 6 seconds
- Error rate: 2%
- Positive user feedback: 85%

> These are hypothetical results.

A/B testing helps compare the versions using real measurements rather than assuming the new implementation is better.

You can evaluate:

1. Did latency improve?
2. Did the error rate decrease?
3. Did user satisfaction improve?
4. Did the changes introduce new problems?

---

## 14. Final Summary for LangChain Academy

Remember these five components:

| Component | Responsibility | Example |
|---|---|---|
| **LangGraph** | Executes and orchestrates the AI agent | Customer support workflow |
| **LangSmith** | Traces, monitors, and evaluates agent execution | Detects errors and latency |
| **Linear** | Tracks engineering issues | Creates bug tickets |
| **Datadog** | Monitors application and infrastructure performance | Investigates performance degradation |
| **A/B Testing** | Compares different agent versions | Measures whether a fix improves performance |

### The most important takeaway

**LangSmith detects agent problems. Linear helps manage fixes. Datadog provides broader performance visibility. A/B testing measures whether changes actually improve the agent.**

Think of the complete production workflow:

1. **Build:** LangGraph orchestrates the agent.
2. **Observe:** LangSmith captures execution traces.
3. **Detect:** LangSmith alerts identify errors and latency spikes.
4. **Notify:** Webhooks send alerts to Linear or Datadog.
5. **Investigate:** Engineers examine traces and infrastructure metrics.
6. **Fix:** Developers resolve the underlying problem.
7. **Validate:** A/B testing and monitoring measure the improvement.

> **Final distinction:** Linear and Datadog are integrations, not mandatory dependencies of LangSmith. LangSmith can monitor agent behavior without them. These integrations help connect agent monitoring to the engineering tools a team already uses.
