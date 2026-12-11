# Tracking User Sentiment in LangSmith: Complete Explanation

 

Let's understand this lesson from **LangChain Academy** step by step, including:

 

1. Why user sentiment tracking is necessary

2. What online evaluations are

3. What LLM-as-a-Judge means

4. How agents work **with and without evaluations**

5. Explicit feedback vs inferred sentiment

6. Single-trace vs thread-based evaluations

7. How everything works together in production

 

---

 

# 1. Why Do We Need User Sentiment Tracking?

 

Imagine you developed an AI customer support agent using LangGraph.

 

A user asks:

 

**User:** My payment failed, but money was deducted.

 

**Agent:** Please check your transaction history.

 

**User:** I already checked. The money is gone.

 

**Agent:** Please verify your bank statement.

 

**User:** You aren't helping me. Forget it.

 

Now consider what your monitoring system records.

 

| Metric | Result |

|---|---|

| API response | 200 OK ✅ |

| Agent execution | Successful ✅ |

| Latency | 1.2 seconds ✅ |

| Exceptions | None ✅ |

| User satisfaction | Negative ❌ |

 

**The problem:** Technically, everything worked perfectly.

 

But the user was frustrated because the agent failed to solve the problem.

 

Traditional monitoring tools cannot reliably detect this.

 

This is where **user sentiment tracking** becomes useful.

 

### What is user sentiment?

 

User sentiment represents how users feel about their interaction with an AI agent.

 

For example:

 

- Positive: "Thanks! That solved my problem."

- Neutral: "Okay, understood."

- Negative: "You keep repeating the same answer."

 

In this lesson, LangSmith converts these signals into:

 

- `1` = Positive or neutral

- `0` = Negative

 

---

 

# 2. What Is an Online Evaluation?

 

First, understand what an evaluation means.

 

An **evaluation (eval)** is a process that checks whether an AI agent is performing according to predefined expectations.

 

For example, you might evaluate:

 

- Is the answer correct?

- Did the agent follow instructions?

- Was the response relevant?

- Was the user satisfied?

- Did the agent hallucinate?

 

## Offline evaluation vs online evaluation

 

There are two major approaches.

 

| Feature | Offline evaluation | Online evaluation |

|---|---|---|

| When | Before or during development | During production |

| Input | Test datasets | Real production traces |

| Purpose | Test agent quality | Monitor actual agent quality |

| Example | Test 100 predefined questions | Evaluate real customer conversations |

| Trigger | Developer runs an evaluation | New traces or completed threads |

| Primary use | Development and regression testing | Continuous monitoring |

 

### Example: Offline evaluation

 

Suppose you build a banking chatbot.

 

Before deploying, you create a dataset:

 

```python

test_cases = [

    {

        "question": "What is my balance?",

        "expected": "Show account balance"

    },

    {

        "question": "How do I reset my PIN?",

        "expected": "Explain PIN reset steps"

    }

]

```

 

You execute your agent against these test cases.

 

An evaluator checks whether its responses meet your expectations.

 

This is **offline evaluation**.

 

### Example: Online evaluation

 

Now your banking agent is deployed.

 

Thousands of real users interact with it.

 

You want to know:

 

> Are customers satisfied with the responses they're receiving?

 

Instead of manually reviewing conversations, you configure an online evaluator in LangSmith.

 

For eligible production traces or threads:

 

1. The user interacts with your agent.

2. LangSmith captures the conversation trace.

3. An online evaluator is triggered.

4. The evaluator examines the interaction.

5. It generates a feedback score.

6. LangSmith stores the result for monitoring.

 

**Important:** Online evaluation doesn't necessarily mean the evaluation happens before the agent responds.

 

It usually happens asynchronously, after a trace arrives or a conversation becomes idle.

 

Therefore, it generally doesn't add latency to the user's response.

 

---

 

# 3. What Is LLM-as-a-Judge?

 

An **LLM-as-a-Judge** is an evaluation technique in which **one LLM evaluates the output or behavior of another AI system**.

 

Let's understand this with an example.

 

Suppose your application uses GPT-4.1 as its main agent.

 

You can use Gemini 2.5 Flash as an evaluator.

 

There are now two distinct roles.

 

### Agent LLM

 

Responsible for answering the user's questions.

 

### Judge LLM

 

Responsible for evaluating the agent's performance.

 

For example:

 

**User:**

> How can I reset my password?

 

**Agent:**

> Go to Settings, select Security, and click Reset Password.

 

**Judge LLM:**

> The agent provided clear instructions relevant to the user's question.

 

**Evaluation result:**

 

```json

{

  "is_relevant": true

}

```

 

The judge doesn't answer the user's question.

 

It evaluates the agent's answer.

 

## How does the judge know what to evaluate?

 

You provide an evaluation prompt.

 

For example:

 

```text

You are an AI response evaluator.

 

Evaluate whether the assistant's response

answers the user's question.

 

Return:

 

true  = Relevant

false = Irrelevant

```

 

The judge receives:

 

```text

User:

How can I reset my password?

 

Assistant:

Go to Settings and select Security.

```

 

It produces:

 

```json

{

  "is_relevant": true

}

```

 

This evaluation result can be stored in LangSmith.

 

### Important distinction

 

**Online evaluation and LLM-as-a-Judge are not the same thing.**

 

- Online evaluation describes **when and where evaluation happens**.

- LLM-as-a-Judge describes **how evaluation is performed**.

 

An online evaluator can use an LLM judge, but it can also use deterministic checks, such as validating JSON format.

 

Likewise, an LLM judge can be used for offline evaluations.

 

---

 

# 4. With and Without Online Evaluations and LLM Judges

 

Let's compare three scenarios.

 

## Scenario A: Without Online Evaluations or LLM Judges

 

You deploy a customer support agent.

 

A customer says:

 

```text

User:

My refund hasn't arrived.

 

Agent:

Refunds usually take 5 days.

 

User:

It's already been 15 days.

 

Agent:

Please wait for 5 business days.

 

User:

This is useless.

```

 

Your monitoring dashboard shows:

 

```text

Agent Status: SUCCESS

 

Response Time: 900ms

 

API Errors: 0

 

Tool Errors: 0

```

 

Everything looks healthy.

 

But your agent has failed the customer.

 

### What is missing?

 

You have technical observability, but no automated quality assessment.

 

Someone must manually inspect the conversation to identify the problem.

 

---

 

## Scenario B: With Online Evaluations but Without an LLM Judge

 

Now suppose you configure an online evaluator using predefined rules.

 

For example:

 

```python

def evaluate_response(response):

    if not response:

        return 0

 

    if len(response) < 10:

        return 0

 

    return 1

```

 

This evaluator runs on production traces.

 

It checks whether responses are empty or unusually short.

 

For the previous conversation:

 

```text

Agent:

Please wait for 5 business days.

```

 

The evaluator returns:

 

```python

score = 1

```

 

Why?

 

Because the response passes the programmed checks.

 

But the user is still unhappy.

 

**Limitation:** Rule-based evaluators are useful for measurable conditions, but simple rules cannot reliably interpret conversational meaning or frustration.

 

---

 

## Scenario C: With Online Evaluations and an LLM Judge

 

Now configure an LLM judge to evaluate user sentiment.

 

The judge receives the full conversation:

 

```text

User:

My refund hasn't arrived.

 

Assistant:

Refunds usually take 5 days.

 

User:

It's already been 15 days.

 

Assistant:

Please wait for 5 business days.

 

User:

This is useless.

```

 

The judge evaluates:

 

- Did the user's problem get resolved?

- Did the user express dissatisfaction?

- Did the conversation end negatively?

 

It returns:

 

```json

{

  "user_sentiment": false

}

```

 

LangSmith records:

 

```text

User Sentiment: 0

 

Classification: Negative

```

 

Now your monitoring dashboard can identify a conversation that requires investigation.

 

### Comparison

 

| Capability | No eval | Rule-based online eval | Online LLM judge |

|---|---|---|---|

| Detect API errors | ✅ | ✅ | ✅ |

| Check response format | Manual | ✅ | ✅ |

| Understand conversation meaning | ❌ | Limited | ✅ |

| Detect implied frustration | ❌ | Limited | ✅ |

| Automatically evaluate production conversations | ❌ | ✅ | ✅ |

| Requires LLM evaluation cost | No | No | Yes |

 

Note that an LLM judge can make mistakes. Its verdicts should be checked against human reviews.

 

---

 

# 5. Explicit Feedback vs Inferred Sentiment

 

LangSmith supports two complementary approaches to sentiment tracking.

 

## A. Explicit feedback

 

The user directly tells you whether they liked the response.

 

For example:

 

```text

Agent:

Your refund will be processed within 3 days.

 

Was this helpful?

 

👍  👎

```

 

Suppose the user clicks 👍.

 

Your application calls:

 

```python

from langsmith import Client

 

client = Client()

 

client.create_feedback(

    trace_id=trace_id,

    key="user_sentiment",

    score=1

)

```

 

LangSmith stores the feedback against the associated trace.

 

If the user clicks 👎:

 

```python

client.create_feedback(

    trace_id=trace_id,

    key="user_sentiment",

    score=0

)

```

 

### What is `trace_id`?

 

A trace identifies a particular agent execution.

 

For example:

 

```text

Conversation Thread: THREAD_101

 

    Trace 1:

    User: What is my balance?

    Agent: ₹10,000

 

    Trace 2:

    User: Show my transactions.

    Agent: Here are your transactions.

```

 

Each agent execution has its own trace ID.

 

Feedback can therefore be associated with the specific response the user rated.

 

**Important:** In the lesson's example, `session_id` refers to the LangSmith project's UUID, not the LangGraph conversation thread ID.

 

---

 

## B. Inferred sentiment

 

What happens if the user never clicks 👍 or 👎?

 

This is very common.

 

You still want to understand whether the user was satisfied.

 

Here, an LLM judge examines the conversation and infers sentiment.

 

Example:

 

```text

User:

How do I install LangGraph?

 

Agent:

Install it using pip.

 

User:

Okay, got it. Thanks!

```

 

The judge returns:

 

```json

{

  "user_sentiment": true

}

```

 

Another example:

 

```text

User:

How do I install LangGraph?

 

Agent:

Use pip install langgraph.

 

User:

It doesn't work.

 

Agent:

Try installing LangGraph.

 

User:

You're just repeating yourself.

```

 

The judge returns:

 

```json

{

  "user_sentiment": false

}

```

 

### Key difference

 

| Explicit feedback | Inferred sentiment |

|---|---|

| User provides feedback | LLM predicts sentiment |

| Uses thumbs up/down | Uses conversation text |

| Direct signal | Indirect signal |

| Requires user participation | Automatic |

| Usually sparse | Can cover many conversations |

| No judge required | Requires sentiment evaluator |

 

**Best practice:** Use both, but distinguish user-provided feedback from model-inferred sentiment when analyzing results.

 

---

 

# 6. Single-Trace Evaluation vs Thread-Based Evaluation

 

This is one of the most important concepts in your lesson.

 

You have already studied **threads and checkpoints in LangGraph**.

 

Let's connect those concepts.

 

## First, understand the hierarchy

 

Imagine this conversation:

 

```text

Thread: customer_123

 

    Turn 1

    User: My payment failed.

    Agent: Check your transaction history.

 

    Turn 2

    User: I already checked.

    Agent: Contact your bank.

 

    Turn 3

    User: You aren't helping.

    Agent: Sorry for the inconvenience.

```

 

A thread groups related conversation turns.

 

Each turn may produce an agent trace containing model calls, tool calls, and other operations.

 

Now consider two types of evaluation.

 

## A. Single-trace evaluator

 

A single-trace evaluator evaluates one trace at a time.

 

For example:

 

```text

User:

My payment failed.

 

Agent:

Check your transaction history.

```

 

The evaluator might determine:

 

```json

{

  "response_relevant": true

}

```

 

The response is related to the question.

 

However, this doesn't establish whether the overall conversation was successful.

 

The user may become frustrated in subsequent turns.

 

### Best uses

 

- Response formatting

- Hallucination checks

- Safety checks

- Answer relevance

 

---

 

## B. Thread-based evaluator

 

A **thread-based evaluator** examines the complete conversation.

 

It sees:

 

```text

User:

My payment failed.

 

Agent:

Check your transaction history.

 

User:

I already checked.

 

Agent:

Contact your bank.

 

User:

You aren't helping.

 

Agent:

Sorry for the inconvenience.

```

 

The evaluator now has enough context to identify the user's frustration.

 

It returns:

 

```json

{

  "user_sentiment": false

}

```

 

### When does a thread-based evaluator execute?

 

It waits until the thread becomes idle.

 

For example, suppose the configured idle time is 5 minutes.

 

```text

10:00 - User sends message 1

10:01 - Agent responds

 

10:02 - User sends message 2

10:03 - Agent responds

 

10:04 - User sends message 3

10:05 - Agent responds

 

10:10 - Thread has been idle for 5 minutes

        Sentiment evaluation becomes eligible

```

 

The idle period helps the evaluator assess the conversation as a whole rather than judging it prematurely.

 

### Comparison

 

| Feature | Single-trace evaluator | Thread-based evaluator |

|---|---|---|

| Evaluates | Individual trace | Conversation thread |

| Trigger | Trace arrives | Thread becomes idle |

| Context | One execution | Multiple conversation turns |

| Best for | Response-level quality | Conversation-level quality |

| User sentiment | Limited context | Better context |

 

---

 

# 7. How to Configure User Sentiment Evaluation in LangSmith

 

Your lesson provides a practical setup.

 

### Step 1: Create an evaluator

 

Navigate to:

 

**Tracing Project → New → New Evaluator → Evaluate a multi-turn thread**

 

Name:

 

`user-sentiment`

 

### Step 2: Configure the evaluation

 

| Setting | Value |

|---|---|

| Evaluator name | user-sentiment |

| Evaluation type | Multi-turn thread |

| Model | Gemini 2.5 Flash or GPT-4.1 nano |

| Sampling rate | 30–50% |

| Output format | Boolean |

| Feedback key | user_sentiment |

 

### Step 3: Configure the judge prompt

 

```text

You are an expert conversation evaluator.

 

Evaluate the user's overall sentiment

throughout the conversation.

 

Positive:

- User expresses gratitude.

- User confirms resolution.

- User appears satisfied.

 

Negative:

- User expresses frustration.

- User repeatedly reports unresolved problems.

- User indicates dissatisfaction.

 

Neutral sentiment should be treated

as positive.

 

Give more importance to the final

human message.

 

Return a Boolean value.

```

 

### Step 4: Save the evaluator

 

Once activated, the evaluator automatically processes eligible conversation threads.

 

For example:

 

```text

Thread A → Positive → 1

 

Thread B → Negative → 0

 

Thread C → Positive → 1

 

Thread D → Negative → 0

```

 

You can now monitor sentiment trends across production conversations.

 

---

 

# 8. Why Use a Sampling Rate of 30–50%?

 

Suppose your agent handles 10,000 conversations daily.

 

If you evaluate every conversation:

 

```text

10,000 conversations

        ↓

10,000 LLM judge calls

```

 

This may become expensive.

 

Instead, configure a 30% sampling rate.

 

```text

10,000 conversations

        ↓

30% sampling

        ↓

Approximately 3,000 evaluations

```

 

You can use those evaluations to estimate overall trends.

 

Sampling reduces cost, but it also means some conversations won't be evaluated.

 

For high-risk workflows, you may want a higher evaluation rate.

 

---

 

# 9. What Happens After Detecting Negative Sentiment?

 

Evaluations become useful when you act on their results.

 

Suppose LangSmith identifies:

 

```text

Thread ID: 12345

 

User Sentiment: Negative

 

Score: 0

```

 

You can configure an automation:

 

1. Detect negative sentiment.

2. Route the conversation to an annotation queue.

3. Have a human reviewer inspect the interaction.

4. Identify why the agent failed.

5. Improve the prompt, tools, or workflow.

6. Test the improved agent using offline evaluations.

7. Deploy the improvement.

8. Monitor subsequent conversations using online evaluations.

 

This creates a continuous improvement cycle.

 

The key is that **online evaluations detect production problems, while offline evaluations help validate fixes before deployment**.

 

---

 

# 10. Complete Production Architecture

 

Let's combine everything.

 

Imagine you developed a LangGraph agent and deployed it to production.

 

```text

User

  ↓

LangGraph Agent

  ↓

LangSmith Tracing

  ├── Explicit feedback (thumbs up/down)

  └── Inferred sentiment (thread-based online LLM judge)

           ↓

    LangSmith Feedback Scores

           ↓

    Human Review & Insights

           ↓

    Improve Agent

```

 

Notice something important:

 

**The agent and evaluator are separate components.**

 

The agent handles the user's request.

 

The evaluator monitors how well the agent performed.

 

The evaluator does not automatically correct the agent's answer.

 

---

 

# 11. Three Important Rules for LLM Judges

 

Your LangChain Academy lesson emphasizes three rules.

 

### Rule 1: Keep the judge focused

 

❌ Bad prompt:

 

> Evaluate the agent's accuracy, helpfulness, safety, tone, relevance, and user satisfaction.

 

✅ Better prompt:

 

> Determine whether the user appears satisfied with the conversation.

 

One judge should focus on one clearly defined criterion.

 

### Rule 2: Prefer binary or categorical results

 

Avoid asking for arbitrary scores such as:

 

```text

User satisfaction: 3.7/5

```

 

Instead:

 

```json

{

  "user_satisfied": false

}

```

 

Binary classifications are easier to monitor and act upon.

 

### Rule 3: Align with human reviewers

 

Suppose your LLM judge classifies this conversation as positive:

 

```text

User:

Sure, whatever. I'll figure it out myself.

```

 

A human reviewer might recognize frustration.

 

This is a judge error.

 

You should compare LLM judgments against human-labeled examples and refine the evaluator when necessary.

 

This process is called **judge alignment**.

 

---

 

# 12. Final Comparison: Four Important Concepts

 

| Concept | Meaning | Example |

|---|---|---|

| **Tracing** | Records what the agent did | Model calls, tool calls, latency |

| **Online evaluation** | Automatically evaluates production activity | Evaluate incoming traces |

| **LLM-as-a-Judge** | Uses an LLM to assess quality | Determine whether the user is satisfied |

| **User sentiment** | Measures or estimates user satisfaction | Thumbs down or negative conversation |

 

These concepts work together but are not interchangeable.

 

## Remember This for Your LangChain Academy Exam

 

**1. Tracing answers:**

> What happened inside the agent?

 

**2. Online evaluation answers:**

> How well is the agent performing in production?

 

**3. LLM-as-a-Judge answers:**

> Can another LLM assess a particular aspect of the agent's behavior?

 

**4. Explicit feedback answers:**

> What did the user directly report?

 

**5. Inferred sentiment answers:**

> Based on the conversation, how satisfied does the user appear?

 

**6. Thread-based evaluation answers:**

> How did the entire conversation go, rather than just one response?

 

### The most important takeaway

 

**An agent can be technically successful but conversationally unsuccessful.**

 

- **LangSmith tracing** helps you understand technical execution.

- **Online evaluations** continuously assess production quality.

- **LLM judges** interpret qualitative signals that simple rules may miss.

- **Thread-based sentiment evaluation** identifies frustration across conversations.

- **Human feedback** helps verify whether those judgments reflect real user experience.

 

Together, these capabilities help you move from simply monitoring whether an agent works to understanding **whether it actually helps users**.
