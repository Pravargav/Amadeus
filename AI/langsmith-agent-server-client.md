
# LangSmith Agent Server: `client.assistants` vs `client.threads` vs `client.runs`

LangSmith Agent Server provides APIs for deploying and executing agent workflows. The SDK `client` exposes different resource groups:

- **`client.assistants`**: Configure which graph/agent to use.
- **`client.threads`**: Manage persistent conversation state.
- **`client.runs`**: Execute an agent.
- **`client.crons`**: Schedule recurring executions.
- **`client.store`**: Manage long-term memory across threads.

## 1. Core concepts

| Component | Purpose | Analogy |
|---|---|---|
| Graph | Defines agent logic and workflow | Program |
| Assistant | Configured instance of a deployed graph | Configured program |
| Thread | Maintains state across runs | Conversation notebook |
| Run | One graph/assistant execution | Program execution |
| Cron | Schedules recurring runs | Scheduled task |
| Store | Persists information across conversations | Long-term database |

**Mental model:** Assistant configuration + thread state + input → run execution of a graph.

## 2. `client.assistants`: Configure the agent

An assistant is a configured instance of a deployed graph. One graph can have multiple assistant configurations (for example, different models or prompts).

```python
assistant = await client.assistants.create(
    graph_id="agent",
    config={"configurable": {"model": "openai:gpt-4o"}}
)

assistant = await client.assistants.get(assistant["assistant_id"])
assistants = await client.assistants.search()
```

> The model configuration is illustrative; your graph must support that configurable field. Creating an assistant does not execute it.

## 3. `client.threads`: Manage conversation state

A thread is a persistent container for graph state. Runs on the same thread can build on earlier messages and state.

**Example:**

- Run 1: User says, “My name is Rahul.”
- Run 2: User asks, “What is my name?”
- The agent can answer “Rahul” if the graph maintains messages in its state.

```python
thread = await client.threads.create()
thread_id = thread["thread_id"]

thread = await client.threads.get(thread_id)
state = await client.threads.get_state(thread_id)
history = await client.threads.get_history(thread_id)
```

> Threads hold state; they do not execute an agent by themselves.

## 4. `client.runs`: Execute the agent

A run represents one execution. It combines the assistant's configuration, input, and optionally a thread's existing state.

```python
from langgraph_sdk import get_client

client = get_client(url="http://localhost:2024")
thread = await client.threads.create()

response = await client.runs.wait(
    thread_id=thread["thread_id"],
    assistant_id="agent",
    input={
        "messages": [
            {"role": "user", "content": "Hello!"}
        ]
    }
)
print(response)
```

| Method | Purpose |
|---|---|
| `client.runs.create()` | Start a run and return run information |
| `client.runs.wait()` | Execute and wait for the final result |
| `client.runs.stream()` | Stream output during execution |
| `client.runs.get()` | Retrieve run details |
| `client.runs.cancel()` | Cancel a run |
| `client.runs.join()` | Wait for an existing run to finish |

Agent Server also supports **stateless runs**, which do not persist state in a thread.

## 5. `client.crons`: Schedule executions

Crons schedule recurring runs, for example:

- Generate a report each morning.
- Check application health hourly.
- Summarize tickets every Friday.

A cron schedules executions of an existing assistant; it does not define a new agent.

## 6. `client.store`: Long-term memory

| Threads | Store |
|---|---|
| Maintain conversation-specific state | Persist data beyond a single thread |
| Typically accessed by thread ID | Organized by namespaces and keys |
| Useful for chat history and workflow state | Useful for preferences and shared memory |

**Example:** Rahul says “I prefer Python” in Thread 1. Thread 2 does not automatically inherit that state. If the application stores and retrieves this preference using the Store, the agent can use it in Thread 2.

## 7. How everything works together

Consider a travel assistant:

1. **Graph:** Deploy a travel-planning workflow.
2. **Assistant:** Configure the graph with a model and travel-planning instructions.
3. **Thread:** Create a conversation for a user planning a Japan trip.
4. **Runs:** Plan five days, find cheaper hotels, then adjust the itinerary. These runs share the thread's evolving state.
5. **Store:** Save the user's preference for budget hotels for future conversations.
6. **Cron:** Schedule a recurring travel-information check.

## 8. What is `client`?

```python
from langgraph_sdk import get_client

client = get_client(url="http://localhost:2024")

# API resource groups:
client.assistants
client.threads
client.runs
client.crons
client.store
```

These are **not five separate agents**. They are interfaces to different Agent Server resources. The server also exposes system operations and protocols such as MCP and A2A.

## 9. Related terminology

| Term | Meaning |
|---|---|
| Agent | Logic that decides what actions to perform |
| Graph | Workflow implementing the agent |
| Assistant | Configured instance of a graph |
| Thread | Persistent execution state |
| Run | One execution |
| Session | Application-level grouping, not necessarily a separate Agent Server resource |
| Task | Unit of work within execution or server processing |
| Subagent | Specialized agent delegated work by a parent agent |

### Quick memory aid

- **Assistant = WHO/HOW:** Which configured agent executes?
- **Thread = WHERE:** Which conversation state is used?
- **Run = WHAT:** Execute with this input.
- **Store = REMEMBER:** What persists across conversations?
- **Cron = WHEN:** When should execution happen automatically?

## Official references

- [LangSmith Agent Server](https://docs.langchain.com/langsmith/agent-server)
- [Agent Server API reference](https://docs.langchain.com/langsmith/server-api-ref)
- [Use threads](https://docs.langchain.com/langsmith/use-threads)


