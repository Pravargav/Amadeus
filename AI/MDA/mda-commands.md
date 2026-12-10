# MDA CLI: `mda init`, `mda dev`, `mda deploy`, and `agent.py`

 

In **LangChain Managed Deep Agents (MDA)**, these three commands manage the agent's lifecycle, while `agent.py` defines the agent itself.

 

Think of it as:

 

- **`mda init`** → Create the agent project.

- **`agent.py`** → Define the agent's brain and capabilities.

- **`mda dev`** → Run and test the agent locally.

- **`mda deploy`** → Deploy the agent to LangSmith.

 

MDA provides the Deep Agents framework and managed infrastructure, so you can focus on building agent behavior. [Documentation](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview)

 

## 1. `mda init`

 

**Purpose:** Initialize a new Managed Deep Agents project.

 

```bash

uvx --from managed-deepagents mda init research-agent

```

 

This creates a project with the necessary configuration and starter files.

 

A simplified project structure looks like:

 

```text

research-agent/

│

├── agent.py

├── instructions.md

├── tools/

├── skills/

├── .env

└── pyproject.toml

```

 

### Key files

 

| File | Purpose |

|---|---|

| `agent.py` | Defines the agent |

| `instructions.md` | Contains agent instructions |

| `tools/` | Custom tools available to the agent |

| `skills/` | Reusable agent skills |

| `.env` | API keys and environment variables |

| `pyproject.toml` | Python dependencies and project configuration |

 

The exact generated structure can vary with the CLI version. [Documentation](https://docs.langchain.com/langsmith/python/managed-deep-agents-quickstart)

 

## 2. `agent.py`

 

**Purpose:** Define what your agent is and what capabilities it has.

 

### Example

 

```python

from managed_deepagents import define_deep_agent

from tools.search import internet_search

 

agent = define_deep_agent(

    name="research-agent",

    model="openai:gpt-6.1-sol",

    tools=[internet_search],

)

```

 

### Explanation

 

1. **`define_deep_agent()`**: Creates the agent definition using the Managed Deep Agents SDK.

2. **`name`**: Identifies your agent.

3. **`model`**: Specifies which LLM the agent uses.

4. **`tools`**: Defines which external functions the agent can execute.

 

You can also configure middleware and other agent capabilities.

 

The agent's instructions can be maintained separately in `instructions.md`. [Documentation](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview)

 

### Important distinction

 

**`agent.py` is not the server.**

 

It defines the agent's behavior and configuration. The MDA runtime handles execution infrastructure.

 

## 3. `mda dev`

 

**Purpose:** Run your agent in a local development environment.

 

```bash

cd research-agent

uv run mda dev

```

 

### What happens?

 

1. MDA reads your project configuration.

2. It compiles the agent into a LangGraph application.

3. It starts a local LangGraph development server.

4. You can interact with your agent.

5. You can test and debug its behavior using LangSmith Studio.

 

### Example

 

You ask:

 

> Research the latest developments in AI agents.

 

Your locally running agent processes the request, calls configured tools when necessary, and generates a response.

 

You can inspect execution traces to understand how the agent behaved.

 

**Important:** `mda dev` is for local development, not production deployment.

 

Sources: [Managed Agents CLI](https://docs.langchain.com/langsmith/python/managed-agents-cli), [MDA Quickstart](https://docs.langchain.com/langsmith/python/managed-deep-agents-quickstart)

 

## 4. `mda deploy`

 

**Purpose:** Deploy your agent to a managed environment.

 

```bash

uv run mda deploy

```

 

### What happens?

 

1. MDA compiles your agent project.

2. It synchronizes relevant Context Hub content.

3. It uploads the deployment artifacts.

4. It deploys the agent to LangSmith.

5. The agent becomes accessible through the managed runtime.

 

### Hosted runtime capabilities

 

- Agent Server APIs

- Threads and runs

- Streaming

- MCP endpoint

- Managed execution infrastructure

 

Deployment requires LangSmith authentication and appropriate model-provider credentials.

 

Sources: [Managed Agents CLI](https://docs.langchain.com/langsmith/python/managed-agents-cli), [MDA Overview](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview)

 

## 5. Complete example: Building a research agent

 

### Step 1: Initialize

 

```bash

uvx --from managed-deepagents mda init research-agent

cd research-agent

uv sync

```

 

### Step 2: Configure `agent.py`

 

```python

from managed_deepagents import define_deep_agent

 

agent = define_deep_agent(

    name="research-agent",

    model="openai:gpt-6.1-sol",

)

```

 

### Step 3: Configure `.env`

 

```dotenv

OPENAI_API_KEY=your_openai_api_key

LANGSMITH_API_KEY=your_langsmith_api_key

```

 

### Step 4: Run locally

 

```bash

uv run mda dev

```

 

Test the agent through the local development environment.

 

### Step 5: Deploy

 

```bash

uv run mda deploy

```

 

Your agent is now deployed to the managed environment, assuming authentication and deployment succeed.

 

These commands follow the official Python MDA workflow. [Documentation](https://docs.langchain.com/langsmith/python/managed-agents-quickstart)

 

## 6. Real-world analogy: Building and launching an application

 

Imagine you are developing a **Java Spring Boot application**.

 

| Managed Deep Agents | Java application analogy |

|---|---|

| `mda init` | Generate a Spring Boot project |

| `agent.py` | Define application logic and configuration |

| `instructions.md` | Define behavioral rules for the AI |

| `mda dev` | Run the application locally |

| `mda deploy` | Deploy the application to a cloud environment |

| LangSmith Agent Server | Managed application runtime |

| LangSmith Studio | Development and debugging interface |

 

This is a conceptual comparison, not an exact architectural equivalence.

 

## 7. One important difference: `agent.py` vs. `mda dev`

 

These two are easy to confuse.

 

- **`agent.py` defines the agent.**

- **`mda dev` executes that agent in a local development environment.**

 

Similarly:

 

- `mda init` creates the project.

- `agent.py` defines its behavior.

- `mda dev` starts the development runtime.

- `mda deploy` publishes it to the managed runtime.

 

## Bonus: What is `mda build`?

 

There is another useful command:

 

```bash

uv run mda build

```

 

It compiles the project into a managed LangGraph application without deploying it. [Documentation](https://docs.langchain.com/langsmith/python/managed-agents-cli)

 

## Key takeaway

 

Remember this sequence:

 

**Initialize → Define → Develop/Test → Deploy**

 

```text

mda init → agent.py → mda dev → mda deploy

```

 

The first three prepare and test your agent. The final command makes it available through the managed deployment environment.
