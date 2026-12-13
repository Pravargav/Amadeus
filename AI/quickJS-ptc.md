
# Interpreters in LangChain Deep Agents

## 1. What is an Interpreter?

An **interpreter** is a lightweight environment that lets an AI agent execute code it generates. The LLM writes JavaScript, the interpreter runs it, and the LLM uses the actual result.

### Example: Calculate an average

**Without an interpreter:** The LLM attempts the calculation through language generation, which can introduce arithmetic mistakes.

**With an interpreter:**

1. The LLM generates JavaScript.
2. The interpreter executes it.
3. The result returns to the LLM.
4. The LLM responds using that result.

```javascript
const numbers = [10, 20, 30, 40, 50];
const average = numbers.reduce((a, b) => a + b, 0) / numbers.length;
average;
```

**Output:** `30`

> **Remember:** The LLM decides *what* to run; the interpreter actually runs it.

---

## 2. What is `CodeInterpreterMiddleware`?

`CodeInterpreterMiddleware` adds an **`eval` tool** to a Deep Agent. The tool accepts JavaScript code and executes it using QuickJS.

```python
from langchain_quickjs import CodeInterpreterMiddleware
from deepagents import create_deep_agent

agent = create_deep_agent(
    model=model,
    tools=[query_chinook],
    middleware=[
        CodeInterpreterMiddleware(ptc=["query_chinook"])
    ],
)
```

| Component | Responsibility |
|---|---|
| `create_deep_agent()` | Creates the AI agent |
| `model` | LLM that reasons and generates code |
| `tools` | Tools available to the agent |
| `CodeInterpreterMiddleware` | Adds interpreter functionality |
| `eval` | Executes generated JavaScript |
| `ptc` | Lists tools callable from JavaScript |
| QuickJS | Runs JavaScript in an embedded runtime |

### Execution flow

1. User requests a calculation.
2. LLM decides to use `eval` and generates JavaScript.
3. Middleware executes it in QuickJS.
4. The result returns as a tool result.
5. LLM formulates the final answer.

---

## 3. What is QuickJS?

**QuickJS** is a lightweight embedded JavaScript engine. It provides standard JavaScript features without a full Node.js environment.

```javascript
const numbers = [5, 10, 15];
const doubled = numbers.map(n => n * 2);
doubled;
```

**Output:** `[10, 20, 30]`

| Available directly | Not available directly |
|---|---|
| JavaScript calculations | Python execution |
| Arrays, objects, `Map`, `Set` | Node.js APIs |
| Loops and conditions | npm packages |
| JSON, sorting, filtering | Filesystem access |
| `Promise`, `async`/`await` | Network requests |
| `console.log` | Shell commands |

**Allowed:**

```javascript
const values = [10, 20, 30];
values.reduce((a, b) => a + b, 0);
```

**Not directly allowed:**

```javascript
const fs = require("fs");
fs.readFileSync("data.csv");
```

External capabilities can be accessed **indirectly through explicitly allowlisted tools**, using Programmatic Tool Calling.

---

## 4. What is Programmatic Tool Calling (PTC)?

**Programmatic Tool Calling (PTC)** lets JavaScript inside the interpreter call permitted agent tools and process their results without returning every intermediate result to the LLM.

### Scenario: Sales database analysis

**User:** Find the highest-revenue category, its best-selling product, and total company revenue.

The workflow needs three queries:

1. Find the top category.
2. Find the top product in that category.
3. Find total company revenue.

### Approach A: Without PTC

```text
User → LLM → Tool 1 → LLM → Tool 2 → LLM → Tool 3 → LLM → Answer
```

Every intermediate result is returned to the LLM.

**Tool 1:**

```json
{"category": "Electronics", "revenue": 50000}
```

**Tool 2:**

```json
{"product": "Laptop", "revenue": 30000}
```

**Tool 3:**

```json
{"total_revenue": 200000}
```

This can require additional model calls, context tokens, latency, and cost.

### Approach B: With PTC

```text
User → LLM → eval(JavaScript) → QuickJS
                                  ├─ Tool 1
                                  ├─ Tool 2
                                  ├─ Tool 3
                                  └─ Combine results
                            → LLM → Answer
```

**Illustrative code (the tools must exist and be allowlisted):**

```javascript
const category = JSON.parse(await tools.getTopCategory({}));

const product = JSON.parse(await tools.getTopProduct({
  category: category.name
}));

const revenue = JSON.parse(await tools.getTotalRevenue({}));

({
  category: category.name,
  product: product.name,
  totalRevenue: revenue.total
});
```

**Important:** QuickJS runs the JavaScript, but the called tools still execute in their host environment (for example, Python). The interpreter orchestrates the calls and processes their results.

---

## 5. Why Use PTC When Agents Already Have Tools?

PTC can improve efficiency when a task involves **many dependent calls, loops, or large intermediate results**.

### Example: Analyze 100 customers

```javascript
const customers = JSON.parse(await tools.getCustomers({}));
const results = [];

for (const customer of customers) {
  const orders = JSON.parse(await tools.getOrders({
    customerId: customer.id
  }));

  results.push({
    customer: customer.name,
    orderCount: orders.length
  });
}

results;
```

The interpreter processes the customer records without the LLM inspecting each intermediate tool response.

| Feature | Normal tool calling | PTC |
|---|---|---|
| Orchestration | LLM chooses each call | LLM writes orchestration code |
| Intermediate results | Usually returned to LLM | Stay inside interpreter |
| Loops | Often require repeated orchestration | JavaScript loops |
| Sequential calls | May require several model calls | Can occur within one `eval` |
| Context use | Can be high | Often lower with large results |
| Model calls | Potentially more | Potentially fewer |
| Cost | Workload-dependent | Not necessarily cheaper |
| Best for | Simple interactions | Chained operations |

> **Caution:** Fewer model calls do not necessarily mean fewer tokens or lower cost. Writing code and recovering from execution errors also consume tokens.

---

## 6. What Does `ptc=["query_chinook"]` Mean?

```python
CodeInterpreterMiddleware(ptc=["query_chinook"])
```

This is an **allowlist**: only the specified tools are callable *from JavaScript through PTC*.

```javascript
const result = await tools.queryChinook({
  sql: "SELECT * FROM Artist LIMIT 5"
});
console.log(result);
```

Python name: `query_chinook`  
JavaScript name: `tools.queryChinook()`

For example, suppose the agent has:

```python
tools = [
    query_database,
    send_email,
    delete_records,
    get_customer_details,
]
```

But middleware specifies:

```python
CodeInterpreterMiddleware(ptc=["query_database"])
```

Then JavaScript can call `tools.queryDatabase(...)` through PTC, but not the other three tools.

**Security distinction:** The PTC allowlist limits what interpreter-generated code can call. It does **not** automatically prevent the LLM from calling other agent tools directly.

---

## 7. Interpreter vs. Shell-Capable Backend

An **interpreter** is a lightweight JavaScript runtime for computation and orchestration. A **shell-capable backend** provides broader execution capabilities such as commands, packages, files, and tests.

| Feature | Interpreter | Shell-capable backend |
|---|---|---|
| Runtime | QuickJS | Shell and installed runtimes |
| JavaScript | Yes | If supported |
| Python | Not directly | If installed |
| External packages | Not directly | If available/allowed |
| Files | Through allowlisted tools | Through filesystem/shell |
| Network | Through allowlisted tools | Depends on configuration |
| Infrastructure | Embedded in agent process | Local or remote environment |
| Tool orchestration | Strong with PTC | Possible |
| App development | Limited | More suitable |

### Which should you choose?

- **Calculate sales totals:** Interpreter.
- **Install packages, read Excel, generate charts, save PDF:** Shell-capable backend.
- **Query customers and retrieve their orders:** Interpreter with PTC, if the tools are allowlisted.

---

## 8. Does the Interpreter Remember Variables?

Yes, across `eval` calls within a turn. Across turns, behavior depends on the SDK.

**First call:**

```javascript
var customerName = "Rahul";
var balance = 5000;
```

**Second call:**

```javascript
console.log(customerName);
console.log(balance);
```

**Output:**

```text
Rahul
5000
```

| SDK | State behavior |
|---|---|
| Python | Saves interpreter snapshot in agent state by default; can persist across turns with a checkpointer |
| TypeScript | Discards interpreter at the end of each turn |

### Connection to LangGraph checkpoints

```text
Thread: customer-analysis-123

Turn 1 → Run analysis → Save interpreter state in checkpoint
Turn 2 → Restore state → Continue analysis
```

**Important:** Conversation messages and interpreter variables are different types of state.

---

## 9. Why Not Always Use an Interpreter?

An interpreter adds instructions, code-generation overhead, and the possibility of execution errors.

For a simple request such as *“What is the status of ticket INC123?”*, a direct tool call is usually enough.

```text
Direct:      LLM → get_ticket_status → LLM
Interpreter: LLM → eval → JavaScript → get_ticket_status → LLM
```

For example, this code fails if `data` is undefined:

```javascript
const result = data.map(x => x.price);
```

The LLM may need another model call to inspect and correct the error.

| Scenario | Recommended approach |
|---|---|
| One simple tool call | Normal tool calling |
| Multiple dependent calls | PTC |
| Large JSON transformations | Interpreter |
| Calculations and aggregation | Interpreter |
| Installing Python libraries | Shell backend |
| Running application tests | Shell backend |
| Simple conversational response | LLM directly |

---

## 10. Real-World Example: ServiceNow Ticket Analysis

**User:** Retrieve all open incidents, group by priority, and count tickets for each assignment group.

Assume `get_open_incidents` is implemented and allowlisted.

### Without interpreter

The LLM receives all incident records and must process them in its context.

### With interpreter and PTC

```javascript
const incidents = JSON.parse(await tools.getOpenIncidents({}));
const summary = {};

for (const incident of incidents) {
  const priority = incident.priority;
  const group = incident.assignment_group;

  if (!summary[priority]) summary[priority] = {};
  if (!summary[priority][group]) summary[priority][group] = 0;

  summary[priority][group]++;
}

JSON.stringify(summary);
```

### Execution steps

1. JavaScript calls the incident retrieval tool.
2. The tool retrieves incident records.
3. QuickJS receives and groups the records.
4. Only the aggregate summary returns to the LLM.
5. The LLM generates a readable report.

**Benefit:** The LLM focuses on interpreting the summary rather than processing every incident record.

---

## 11. How Interpreters Fit Into the LangChain Ecosystem

| Component | Responsibility |
|---|---|
| LangChain | Agent and tool abstractions |
| LangGraph | Stateful workflows and checkpoints |
| Deep Agents | Advanced agent architecture |
| Middleware | Extends agent behavior |
| `CodeInterpreterMiddleware` | Adds JavaScript execution |
| QuickJS | Executes JavaScript |
| PTC | Orchestrates allowlisted tools from JavaScript |
| LangSmith | Traces and monitors execution |

### End-to-end workflow

```text
User request
    ↓
Deep Agent / LLM
    ↓
CodeInterpreterMiddleware adds eval
    ↓
eval tool → QuickJS → JavaScript
                       ↓
               Allowlisted PTC tools
                       ↓
               Process tool results
                       ↓
                Return final result
                       ↓
                      LLM
                       ↓
                 Agent response
```

**Troubleshooting:** PTC is encouraged through instructions; the LLM may still call a tool directly. Inspect the LangSmith trace to determine whether a tool ran inside `eval` or as a separate agent step.

---

## 12. Key Concepts for LangChain Academy

| Concept | Remember this |
|---|---|
| Interpreter | Executes LLM-generated code |
| QuickJS | Lightweight JavaScript runtime |
| `CodeInterpreterMiddleware` | Adds interpreter capability |
| `eval` | Executes JavaScript |
| PTC | Programmatic Tool Calling |
| `ptc=["tool_name"]` | Allowlist for JavaScript tool calls |
| Intermediate results | Stay in interpreter during PTC |
| Context optimization | Avoids sending every intermediate result to LLM |
| Python persistence | Can persist across turns with checkpointing |
| TypeScript persistence | Interpreter discarded after each turn |
| Shell backend | General-purpose execution, packages, files, commands |

### Three important distinctions

**1. Interpreter vs. LLM**
- LLM decides what to execute.
- Interpreter executes the JavaScript.

**2. PTC vs. normal tool calling**
- Normal: LLM coordinates individual tool calls.
- PTC: JavaScript coordinates multiple tool calls inside one `eval` execution.

**3. Interpreter vs. shell backend**
- Interpreter: Lightweight computation and tool orchestration.
- Shell backend: General-purpose code execution and environment operations.

### One-sentence takeaway

> An **interpreter** lets an AI agent execute JavaScript, while **PTC** lets that JavaScript orchestrate permitted tools without repeatedly sending intermediate results back to the LLM.

