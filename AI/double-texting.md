
# LangGraph Double Texting

 

## What is Double Texting?

 

Double texting occurs when a user sends a new message before the previous run on the same thread has finished executing.

 

### Example

 

```text

Run 1:

User: "Book me a flight to Delhi"

AI: Searching flights...

AI: Calling APIs...

 

Before Run 1 finishes:

 

Run 2:

User: "Actually make it Mumbai"

```

 

Now there are two active runs on the same thread.

 

The challenge is determining what should happen to the second request while the first request is still running.

 

---

 

## Why is this Important?

 

Without proper handling:

 

```text

Run 1 → Books Delhi ticket

Run 2 → Books Mumbai ticket

```

 

The user may end up with two bookings.

 

This problem is known as **Double Texting** in LangGraph.

 

---

 

# Real-World Analogy

 

Imagine texting a travel agent:

 

```text

Message 1:

"Book me an Indigo flight to Delhi."

 

The agent starts working.

 

Before the response arrives:

 

Message 2:

"Actually, make it Mumbai."

```

 

The travel agent now has four possible choices:

 

1. Reject the second message

2. Queue the second message

3. Interrupt the first task

4. Undo the first task and restart

 

These correspond to LangGraph's four concurrency strategies.

 

---

 

# 1. Reject

 

## Behavior

 

If a run is already active, reject all incoming requests until it finishes.

 

### Timeline

 

```text

Run 1 running

       ↓

User sends Run 2

       ↓

Run 2 rejected

```

 

### Example

 

```text

User:

Transfer ₹10,000 to John

 

System starts processing.

 

User:

Transfer ₹20,000 instead

```

 

Response:

 

```text

Error:

Another run is already active.

```

 

### Best For

 

- Banking applications

- Payment systems

- Trading platforms

- Financial transactions

 

### Database Analogy

 

```text

Row lock acquired.

Concurrent update rejected.

```

 

---

 

# 2. Enqueue

 

## Behavior

 

Store incoming requests in a queue and process them one after another.

 

### Timeline

 

```text

Run 1 -----------> Complete

 

Run 2                      -----------> Complete

 

Run 3                                         -----------> Complete

```

 

### Example

 

Customer support chatbot:

 

```text

User:

Where is my order?

 

User:

Can I change the address?

 

User:

Can I cancel the order?

```

 

Queue:

 

```text

Run 1

Run 2

Run 3

```

 

The system processes requests sequentially.

 

### Benefits

 

- No message is lost

- Maintains conversation order

 

### Drawbacks

 

- User must wait

 

### Best For

 

- Customer support agents

- Ticketing systems

- Workflow automation

 

### Database Analogy

 

```text

Transaction queue

FIFO processing

```

 

---

 

# 3. Interrupt

 

## Behavior

 

Stop or pause the current run and immediately start processing the new request.

 

### Timeline

 

```text

Run 1 executing

      ↓

Run 2 arrives

      ↓

Interrupt Run 1

      ↓

Start Run 2

```

 

### Example

 

```text

User:

Plan a 10-day Europe trip

```

 

Agent begins:

 

```text

Searching flights

Finding hotels

Building itinerary

```

 

User then says:

 

```text

Forget Europe.

Plan a Japan trip.

```

 

Result:

 

```text

Europe planning interrupted.

Japan planning begins.

```

 

### Benefits

 

- Adapts quickly to changed user intent

- Better conversational experience

 

### Drawbacks

 

- Previous work may be wasted

 

### Best For

 

- AI assistants

- Chatbots

- Research agents

- Copilots

 

### Database Analogy

 

```text

Cancel running transaction

Start new transaction

```

 

---

 

# 4. Rollback

 

## Behavior

 

Undo all changes made by the current run and start the new run.

 

### Timeline

 

```text

Run 1

 Human

 AI

 Tool

   ↓

Rollback

 

Run 2

 Human

 AI

 Tool

 AI

```

 

### Example

 

Food ordering agent:

 

```text

Run 1:

Order Pizza

```

 

Actions performed:

 

```text

Cart updated

Inventory reserved

Coupon applied

```

 

User immediately says:

 

```text

Actually order Burger

```

 

System performs:

 

```text

Undo cart update

Release inventory

Remove coupon effect

```

 

Then starts:

 

```text

Burger order workflow

```

 

### Benefits

 

- Keeps system state consistent

- Prevents partial side effects

 

### Drawbacks

 

- Requires rollback support

- More complex implementation

 

### Best For

 

- E-commerce agents

- Reservation systems

- Order-processing workflows

 

### Database Analogy

 

```sql

BEGIN;

 

UPDATE inventory;

 

-- User changes mind

 

ROLLBACK;

```

 

---

 

# Comparison of All Four Strategies

 

| Strategy | What Happens to Run 2? | What Happens to Run 1? | Use Cases |

|-----------|----------------------|------------------------|-----------|

| Reject | Rejected | Continues | Banking, Trading |

| Enqueue | Waits in queue | Continues | Support systems |

| Interrupt | Starts immediately | Stops | Chatbots, Copilots |

| Rollback | Starts immediately | Reverted | E-commerce, Reservations |

 

---

 

# Thread, Run, and Double Texting

 

Recall the hierarchy:

 

```text

Thread

 ├── Run 1

 │    ├── Checkpoint 1

 │    ├── Checkpoint 2

 │    └── Checkpoint 3

 │

 └── Run 2

      ├── Checkpoint 4

      └── Checkpoint 5

```

 

When a new request arrives on the same thread while another run is executing:

 

```text

Thread

   ↓

Active Run Detected

   ↓

Apply Concurrency Strategy

```

 

Possible actions:

 

```text

Reject

Enqueue

Interrupt

Rollback

```

 

---

 

# Database Mapping (Easy for Java Developers)

 

| LangGraph Concept | Database Equivalent |

|-------------------|---------------------|

| Thread | Session |

| Run | Transaction |

| State | Database Record |

| Checkpoint | Savepoint |

| Interrupt | Transaction Cancel |

| Rollback | Transaction Rollback |

| Reject | Lock Conflict |

| Enqueue | Transaction Queue |

 

---

 

# What Do Real AI Systems Typically Use?

 

| System Type | Common Strategy |

|-------------|----------------|

| ChatGPT | Interrupt |

| Microsoft Copilot | Interrupt |

| Customer Support Bot | Enqueue |

| Banking Agent | Reject |

| Trading Agent | Reject |

| E-commerce Agent | Rollback / Interrupt |

| Research Agent | Interrupt |

 

---

 

# Memory Trick

 

Think of a restaurant waiter:

 

### Reject

 

```text

"Please wait.

I'm still processing your first order."

```

 

### Enqueue

 

```text

"I'll note your next request

and come back after this one."

```

 

### Interrupt

 

```text

"Okay, forget the old order.

Let's handle the new one."

```

 

### Rollback

 

```text

"I'll cancel the kitchen order,

undo everything,

and start from scratch."

```

 

