# Understanding the Authentication Decision Tree

 

This diagram explains how to choose the correct authentication method when connecting an AI agent to an external service or API, such as GitHub, Gmail, Google Drive, Slack, an MCP server, or another API.

 

The key question is **which credentials the agent should use and whose identity it should represent**.

 

## 1. Two important concepts

 

### A. Shared credentials

 

Every caller uses the same credentials to access the external service.

 

**Example: Weather API**

 

- User A asks for weather.

- User B asks for weather.

- User C asks for weather.

 

All requests use the application's weather API key. This is **application-level authentication**.

 

### B. Per-user credentials

 

Each caller authorizes access under their own identity.

 

**Example: Gmail**

 

- User A connects their Gmail account.

- User B connects their Gmail account.

- User C connects their Gmail account.

 

When User A asks the agent to read emails, the agent uses User A's authorization. This is **user-level authorization**.

 

| Shared credentials | Per-user credentials |

|---|---|

| Same service credentials for all callers | Different authorization for each caller |

| Agent acts as the application or shared integration | Agent acts on behalf of an individual user |

| Example: Weather API | Example: Gmail |

| Typically configured once | Each user authorizes access |

 

---

 

## 2. Understanding each branch

 

### Case 1: Opaque Secret

 

**Question:** Does the service use a fixed API key?

 

**If yes → Opaque Secret.**

 

An opaque secret is a credential the application passes to a service without interpreting its contents.

 

**Example: Weather API**

 

```python

WEATHER_API_KEY = "abc123xyz"  # Illustrative only; store real keys securely.

 

headers = {"X-API-Key": WEATHER_API_KEY}

```

 

```text

User A → Weather in London?

User B → Weather in Delhi?

User C → Weather in Mumbai?

```

 

All three requests use the same API key. Individual OAuth authorization is not needed for this service.

 

### Case 2: MCP OAuth

 

**Questions:**

 

1. Should the agent act as each caller? **Yes**.

2. Is the service an MCP server? **Yes**.

 

**Result → MCP OAuth.**

 

**Example: AI agent connecting to a protected MCP server for Google Drive**

 

```text

User A → AI Agent → MCP Server → User A's files

User B → AI Agent → MCP Server → User B's files

```

 

1. User A signs in and authorizes access.

2. User B signs in separately.

3. The agent uses the appropriate authorization for each caller.

4. The MCP server handles requests according to that caller's permissions.

 

**Why MCP OAuth?** MCP defines an OAuth-based authorization framework for protected MCP servers. User A's authorization must not be reused as User B's.

 

### Case 3: General OAuth

 

**Questions:**

 

1. Should the agent act as each caller? **Yes**.

2. Is the service an MCP server? **No**.

 

**Result → General OAuth.**

 

**Example: Gmail API**

 

```text

User A → AI Agent → Gmail API → User A's emails

User B → AI Agent → Gmail API → User B's emails

```

 

1. User A selects **Connect Gmail**.

2. Google asks User A to authorize the application.

3. User A grants the requested permissions.

4. The application obtains an access token.

5. The agent uses that token to access User A's authorized Gmail resources.

 

User B completes a separate authorization flow.

 

**MCP OAuth vs. General OAuth**

 

| MCP OAuth | General OAuth |

|---|---|

| For protected MCP servers | For ordinary OAuth-protected APIs |

| Follows MCP authorization specifications | Follows the service's OAuth requirements |

| Example: MCP server exposing Drive tools | Example: Direct Gmail REST API |

 

Both can support per-user authorization.

 

---

 

## 3. What if the agent does not act as each caller?

 

Next ask: **Does the service give your application its own credentials?**

 

### Case 4: Client Credentials

 

**Questions:**

 

1. Fixed API key? **No**.

2. Agent acts as each caller? **No**.

3. Service gives the application its own credentials? **Yes**.

 

**Result → OAuth Client Credentials.**

 

**Example: Company inventory API**

 

```python

CLIENT_ID = "company_agent_123"

CLIENT_SECRET = "secret_xyz"  # Illustrative only; store securely.

```

 

```text

AI Agent

   ↓

Client ID + Client Secret

   ↓

Authorization Server

   ↓

Access Token

   ↓

Company Inventory API

```

 

The application exchanges its credentials for an access token. Individual users do not need to sign in to the inventory service.

 

This is commonly called **machine-to-machine authentication**.

 

### Case 5: OAuth with `--authorize`

 

**Questions:**

 

1. Fixed API key? **No**.

2. Agent acts as each caller? **No**.

3. Service gives the application its own credentials? **No**.

 

**Result → Shared OAuth authorization (`--authorize` in this diagram).**

 

**Example: Shared Google Drive integration**

 

```text

Administrator

   ↓

Authorizes shared integration

   ↓

Application securely stores authorized credentials

   ↓

AI Agent

   ↓

Google Drive API

```

 

All callers use the shared integration's authorization, subject to the application's own access controls.

 

**General OAuth vs. OAuth with `--authorize`**

 

- **General OAuth:** Each user signs in and grants authorization separately. The agent acts on behalf of that user.

- **OAuth with `--authorize`:** An operator authorizes a shared integration once. The resulting authorization is reused across callers.

 

> **Note:** `--authorize` is a CLI option in a particular integration workflow, not a separate OAuth grant type defined by the OAuth standard.

 

---

 

## 4. Complete comparison

 

| Authentication method | Credentials belong to | Shared across callers? | Example |

|---|---|---|---|

| **Opaque Secret** | Application | Yes | Weather API key |

| **MCP OAuth** | Individual user's authorization | No | User-specific MCP tools |

| **General OAuth** | Individual user's authorization | No | Gmail API |

| **Client Credentials** | Application | Yes | Company inventory API |

| **OAuth `--authorize`** | Shared authorized integration | Yes | Shared Google Drive integration |

 

---

 

## 5. Real-world example: One AI agent using all five

 

Imagine an enterprise AI assistant built using LangGraph:

 

1. **Check weather:** Fixed weather API key → **Opaque Secret**.

2. **Access users' files through an MCP server:** Each user authorizes their own files → **MCP OAuth**.

3. **Read users' Gmail messages directly:** Each user authorizes Gmail → **General OAuth**.

4. **Retrieve company inventory:** Application receives a client ID and secret → **Client Credentials**.

5. **Read a shared team calendar:** Administrator authorizes the integration once → **OAuth with `--authorize`**, if the integration supports it.

 

---

 

## 6. The easiest way to remember

 

### Question 1: Does the service use a fixed API key?

 

- **Yes:** Opaque Secret.

- **No:** Continue.

 

### Question 2: Should the agent act on behalf of each individual user?

 

- **Yes:** Use per-user OAuth:

  - MCP server → **MCP OAuth**.

  - Normal API → **General OAuth**.

- **No:** Continue.

 

### Question 3: Does the application receive its own credentials?

 

- **Yes:** **Client Credentials**.

- **No:** **Shared OAuth authorization** (`--authorize` in the diagram).

 

## Key takeaway

 

The most important distinction is **authentication as the user vs. authentication as the application**.

 

- **Per-user OAuth:** "I am accessing this service on behalf of Pravargav."

- **Shared authentication:** "I am accessing this service as the AI application."

 

> **Security reminder:** Shared credentials do not automatically mean every caller should access everything. The application must still enforce its own user permissions.

 

Once you understand **whose identity the agent uses**, choosing the authentication method becomes much easier.
