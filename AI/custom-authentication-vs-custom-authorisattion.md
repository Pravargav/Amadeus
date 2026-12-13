
# LangSmith Agent Server: Custom Authentication vs Custom Authorization

In LangSmith Agent Server, **authentication** and **authorization** are two different security steps:

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access?

Let's understand both using a practical example.

---

## 1. Why do we need Authentication and Authorization?

Imagine you deployed a LangGraph chatbot that serves three users:

- Alice (`user-123`)
- Bob (`user-456`)
- Charlie (`user-789`)

Each user has their own conversations. Suppose Alice creates a thread containing confidential information.

Without proper security:

- Bob might access Alice's thread.
- Charlie might read Alice's conversation history.
- An unknown user might execute your agent.

We solve these problems using two security mechanisms.

| Feature | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you access? |
| Purpose | Verify identity | Control permissions |
| LangGraph decorator | `@auth.authenticate` | `@auth.on` |
| Input | API key, JWT, etc. | Verified user + requested resource |
| Output | User identity | Access filters or permission decisions |
| Failure | Usually HTTP 401 | Usually HTTP 403 or resource not found |

**Important:** Authentication happens before authorization.

---

## 2. How an HTTP request reaches Agent Server

Suppose Alice wants to create a new conversation. Her application sends:

```http
POST /threads
Host: my-deployment.langgraph.app
x-api-key: ak_live_a8f3c2...
```

This request passes through several components.

### Step 1: Uvicorn receives the request

Uvicorn is the Python ASGI web server. It receives the HTTP request and forwards it to the application.

Think of Uvicorn as the **reception desk**.

### Step 2: Authentication verifies Alice

Agent Server invokes:

```python
@auth.authenticate
```

The authentication handler:

1. Reads Alice's API key.
2. Checks whether it is valid.
3. Determines Alice's identity.
4. Returns her user information.

For example:

```python
{
    "identity": "user-123",
    "email": "alice@example.com"
}
```

Now Agent Server knows the requester is Alice.

### Step 3: Authorization checks permissions

Agent Server invokes the relevant `@auth.on` handler. It checks which resources Alice can access.

For example:

```python
{"owner": "user-123"}
```

This ensures the operation is scoped to Alice's resources.

### Step 4: Agent Server processes the request

Once the security checks succeed, Agent Server performs the requested operation. For example, the SDK call:

```python
client.threads.create()
```

creates a new thread through the corresponding server endpoint.

**Overall flow:**

1. HTTP request arrives.
2. Uvicorn forwards the request.
3. `@auth.authenticate` verifies identity.
4. `@auth.on` applies access restrictions.
5. Agent Server performs the operation.

---

## 3. Custom Authentication: `@auth.authenticate`

Let's examine your example.

```python
from langgraph_sdk import Auth

auth = Auth()

@auth.authenticate
async def get_current_user(
    headers: dict
) -> Auth.types.MinimalUserDict:
    api_key = headers.get(b"x-api-key")

    if not api_key or not is_valid_key(api_key):
        raise Auth.exceptions.HTTPException(
            status_code=401,
            detail="Invalid API key"
        )

    return {
        "identity": "user-123",
        "email": "alice@example.com"
    }
```

### Understanding each part

#### 1. Create the authentication object

```python
auth = Auth()
```

This object is used to register authentication and authorization handlers.

#### 2. Register the authentication function

```python
@auth.authenticate
```

This tells Agent Server: When a protected request arrives, execute this function to identify the user.

#### 3. Extract credentials

```python
api_key = headers.get(b"x-api-key")
```

This extracts the API key from the incoming request. Notice that `headers` uses byte strings:

```python
b"x-api-key"
```

#### 4. Validate credentials

```python
if not api_key or not is_valid_key(api_key):
```

The function checks whether the API key exists and is valid. `is_valid_key()` is a placeholder for your actual validation logic.

#### 5. Reject invalid requests

```python
raise Auth.exceptions.HTTPException(
    status_code=401,
    detail="Invalid API key"
)
```

HTTP `401` means the request lacks valid authentication credentials.

#### 6. Return the authenticated user

```python
return {
    "identity": "user-123",
    "email": "alice@example.com"
}
```

The `identity` field is required. The email is optional.

In a real application, the identity must be derived from the validated credential. You should not return `"user-123"` for every API key.

### Important concept

Authentication does not automatically mean Alice can access every thread. It only establishes that the request belongs to Alice. Authorization determines which resources she can access.

---

## 4. What parameters can `@auth.authenticate` receive?

The decorator uses **parameter injection**. Agent Server inspects your function signature and supplies the requested values.

| Parameter | Meaning |
|---|---|
| `request` | Raw ASGI request |
| `path` | Requested URL path |
| `method` | HTTP method |
| `path_params` | URL path parameters |
| `query_params` | Query-string parameters |
| `headers` | HTTP headers |
| `authorization` | Authorization header value |

For example:

```python
@auth.authenticate
async def authenticate_user(
    authorization: str | None,
    path: str,
    method: str
):
    ...
```

Agent Server automatically provides those values. You don't have to manually extract them from the request object.

### `headers` vs `authorization`

Suppose your application sends:

```http
x-api-key: abc123
```

Use:

```python
headers.get(b"x-api-key")
```

But if your application sends:

```http
Authorization: Bearer eyJhbGci...
```

You can use:

```python
authorization
```

Both are ways to obtain authentication credentials.

---

## 5. Custom Authorization: `@auth.on`

Alice is authenticated. But how do we ensure she cannot read Bob's conversations?

This is where **custom authorization** comes in.

Imagine the database contains these threads:

| Thread ID | Owner | Conversation |
|---|---|---|
| `thread-101` | `user-123` | Alice's travel plans |
| `thread-102` | `user-456` | Bob's financial report |
| `thread-103` | `user-123` | Alice's coding questions |
| `thread-104` | `user-789` | Charlie's project |

Alice should access only:

- `thread-101`
- `thread-103`

Bob should access only:

- `thread-102`

This is achieved using **metadata and filters**.

### 5.1 Stamp metadata when creating resources

```python
@auth.on.threads.create
async def on_thread_create(ctx, value):
    metadata = value.setdefault("metadata", {})
    metadata["owner"] = ctx.user.identity
    return {"owner": ctx.user.identity}
```

#### Step 1: Get the authenticated user

```python
ctx.user.identity
```

Suppose Alice is logged in. The value is:

```python
"user-123"
```

`ctx` is the authorization context. It contains information about the authenticated user.

#### Step 2: Access metadata

```python
metadata = value.setdefault("metadata", {})
```

This gets the existing metadata dictionary. If it doesn't exist, Python creates an empty dictionary.

#### Step 3: Assign ownership

```python
metadata["owner"] = ctx.user.identity
```

The new thread gets metadata:

```python
{
    "owner": "user-123"
}
```

This is called **stamping the resource**. The thread is now associated with Alice.

#### Step 4: Return the authorization filter

```python
return {"owner": ctx.user.identity}
```

This tells Agent Server to scope the operation using the authenticated user's identity.

**Important distinction:**

- Updating `metadata` stores ownership information.
- Returning the filter enforces the ownership restriction.

Both are important.

---

## 6. How authorization works when reading threads

Suppose Alice requests:

```http
GET /threads/thread-102
```

But `thread-102` belongs to Bob.

Your handler:

```python
@auth.on.threads.read
async def on_thread_read(ctx, value):
    return {
        "owner": ctx.user.identity
    }
```

Alice's identity is:

```python
"user-123"
```

So the filter becomes:

```python
{
    "owner": "user-123"
}
```

Conceptually, Agent Server restricts the lookup to:

```sql
SELECT *
FROM threads
WHERE thread_id = 'thread-102'
  AND owner = 'user-123';
```

Since `thread-102` belongs to Bob, no matching resource is returned.

This SQL is only an analogy for how the authorization filter behaves.

### Why is this useful?

Without authorization, an authenticated user might access another user's resources if they know the resource ID. With ownership-based authorization, knowing the thread ID is not enough.

---

## 7. General authorization vs resource-specific authorization

Your example demonstrates two approaches.

### Approach A: General handler

```python
@auth.on
async def add_owner(ctx, value):
    filters = {
        "owner": ctx.user.identity
    }
    metadata = value.setdefault("metadata", {})
    metadata.update(filters)
    return filters
```

This is a general authorization handler. It can apply across supported resource actions unless a more specific handler overrides it.

### Approach B: Specific handler

```python
@auth.on.threads.create
async def on_thread_create(ctx, value):
    metadata = value.setdefault("metadata", {})
    metadata["owner"] = ctx.user.identity
    return {
        "owner": ctx.user.identity
    }
```

This applies specifically to thread creation.

Similarly:

```python
@auth.on.threads.read
async def on_thread_read(ctx, value):
    return {
        "owner": ctx.user.identity
    }
```

This applies to thread reads.

### Comparison

| Handler | Scope |
|---|---|
| `@auth.on` | General authorization handler |
| `@auth.on.threads.create` | Thread creation |
| `@auth.on.threads.read` | Thread reading |
| `@auth.on.threads.search` | Thread searches |

**Rule:** The most specific matching handler takes precedence.

For example, if both `@auth.on` and `@auth.on.threads.create` exist, the thread-specific handler is used for thread creation.

---

## 8. Where can your LangGraph agent access the authenticated user?

Once authentication succeeds, the user information can be accessed from different locations.

### Option 1: Inside authorization handlers

```python
ctx.user.identity
```

Used inside `@auth.on`.

### Option 2: Inside graph nodes using config

```python
def my_node(state, config):
    user = config["configurable"].get(
        "langgraph_auth_user"
    )
    print(user["identity"])
```

Useful when your agent needs to personalize responses.

### Option 3: Using runtime

```python
runtime.server_info.user.identity
```

Useful when working with runtime-aware nodes or middleware.

Note that `runtime.server_info` can be `None` when the graph runs outside Agent Server.

---

## 9. Register custom authentication in `langgraph.json`

Creating `auth.py` is not sufficient. Agent Server must know where to find your authentication configuration.

```json
{
    "auth": {
        "path": "auth.py:auth"
    }
}
```

This means:

- `auth.py`: Python module containing your handlers.
- `auth`: The `Auth()` object defined in that module.

Agent Server loads the registered handlers when the deployment starts.

---

## 10. What about custom routes?

By default, custom HTTP routes bypass `@auth.authenticate`.

For example, you might create:

```http
GET /custom/health
```

or:

```http
POST /custom/login
```

These are not necessarily protected by the Agent Server authentication handler.

To enable authentication for custom routes:

```json
{
    "http": {
        "enable_custom_route_auth": true
    }
}
```

This applies authentication to all custom routes.

If you need some routes to remain public, you must design that behavior explicitly, following the supported custom-route authentication pattern.

For example:

- `/login`: Public
- `/profile`: Authenticated
- `/admin`: Authenticated with additional admin authorization

**Security note:** Do not assume that an endpoint is protected merely because other Agent Server endpoints require authentication.

---

## 11. Complete practical scenario

Let's connect authentication and authorization with `client.assistants`, `client.threads`, and `client.runs`.

Suppose Alice uses your deployed AI chatbot.

### Step 1: Alice sends a request

```python
client.threads.create()
```

The SDK sends an HTTP request to Agent Server.

### Step 2: Authentication runs

```python
@auth.authenticate
```

Agent Server validates Alice's credentials and identifies her as:

```python
{
    "identity": "user-123"
}
```

### Step 3: Authorization runs

```python
@auth.on.threads.create
```

The handler attaches:

```python
{
    "owner": "user-123"
}
```

as thread metadata.

### Step 4: Agent Server creates the thread

Suppose the resulting thread ID is:

```text
thread-101
```

### Step 5: Alice executes the agent

```python
client.runs.wait(
    thread_id="thread-101",
    assistant_id="agent",
    input={
        "messages": [
            {
                "role": "user",
                "content": "Hello"
            }
        ]
    }
)
```

The run executes using Alice's thread. Authorization must also be applied to the relevant run and thread operations, not just thread creation.

### Step 6: Bob attempts to access Alice's thread

Bob requests:

```http
GET /threads/thread-101
```

His authenticated identity is:

```python
"user-456"
```

The authorization filter requires:

```python
{
    "owner": "user-456"
}
```

But the thread belongs to:

```python
"user-123"
```

Therefore, Bob cannot access it.

---

## 12. Final comparison

| Concept | Purpose | Example |
|---|---|---|
| `@auth.authenticate` | Verify the requester | Validate Alice's API key |
| `AuthContext` | Provide authenticated user information | `ctx.user.identity` |
| `@auth.on` | Apply general authorization | Filter resources by owner |
| `@auth.on.threads.create` | Control thread creation | Stamp Alice as owner |
| `@auth.on.threads.read` | Control thread reads | Return only Alice's threads |
| `metadata` | Store resource ownership information | `owner: user-123` |
| Returned filter | Enforce resource restrictions | `{"owner": "user-123"}` |
| `langgraph.json` | Register authentication handlers | `"path": "auth.py:auth"` |

## Key takeaway

Remember these three statements:

1. **Authentication identifies the user.** `@auth.authenticate` answers: *Who is making this request?*
2. **Authorization restricts access.** `@auth.on` answers: *Which resources can this user access?*
3. **Metadata and filters enforce isolation.** Stamp resources with ownership information when creating them, then filter access using the authenticated user's identity.

### One important security consideration

The ownership-filter approach works only when the relevant resource operations are correctly protected. You must ensure that reads, searches, updates, runs, and other applicable operations cannot bypass your ownership rules.

**In simple terms: Authentication establishes identity; authorization uses that identity to protect resources.**

