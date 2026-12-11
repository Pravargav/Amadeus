# LangSmith: Product Analytics with Insights Explained

 

This LangChain Academy lab teaches you how to use **LangSmith Insights** to:

 

1. Analyze thousands of agent conversations.

2. Discover recurring customer problems.

3. Identify common patterns and trends.

4. Generate automated analytics reports.

5. Convert findings into evaluation datasets.

6. Improve your AI agent using offline evaluations.

 

---

 

# 1. What Is LangSmith Insights?

 

Imagine you work for **ACME Industries**, a company selling five products:

 

1. Anvils

2. Rocket Skates

3. Giant Magnets

4. Portable Holes

5. Earthquake Pills

 

Your company has built an AI customer-support agent using LangGraph.

 

Every day, hundreds of customers interact with your agent.

 

## Example Conversations

 

**Customer 1:**

 

> My rocket skates are not starting. How do I fix them?

 

**Customer 2:**

 

> How do I return my giant magnet?

 

**Customer 3:**

 

> My portable hole is not working properly.

 

**Customer 4:**

 

> How long does shipping take?

 

**Customer 5:**

 

> How do I activate my rocket skates?

 

Suppose your agent receives **10,000 conversations every day**.

 

As a developer, you want to understand:

 

- Which product generates the most customer questions?

- What problems are customers experiencing?

- Which questions are repeated frequently?

- Where is your agent struggling?

- What improvements should your team prioritize?

 

## Without LangSmith Insights

 

You would need to:

 

1. Open individual traces.

2. Read customer conversations.

3. Manually identify recurring topics.

4. Categorize problems.

5. Calculate how frequently each problem occurs.

6. Prepare a report.

 

Doing this for thousands of conversations is time-consuming.

 

## With LangSmith Insights

 

LangSmith analyzes conversations and automatically discovers patterns.

 

For example, an illustrative report might show:

 

| Category | Percentage | Common Problem |

|----------|------------|----------------|

| Rocket Skates | 35% | Activation failures |

| Giant Magnets | 25% | Magnetic strength |

| Portable Holes | 20% | Installation issues |

| Anvils | 15% | Product durability |

| Earthquake Pills | 5% | Usage instructions |

 

These percentages are hypothetical.

 

### Key Concept

 

> **LangSmith Tracing** tells you what happened in an individual agent execution.

>

> **LangSmith Insights** helps you discover patterns across many executions.

 

---

 

# 2. Creating an Insights Report

 

You can create reports in two ways:

 

1. Through the LangSmith UI.

2. Programmatically using the LangSmith SDK.

 

Both methods use similar inputs:

 

- Optional filters

- Optional custom categories

- Guided questions

 

## A. Guided Questions

 

When creating a report, LangSmith asks two important questions.

 

### Question 1: What Does Your Agent Do?

 

Example:

 

```text

It's a customer support agent for ACME Industries.

```

 

This gives Insights context about your application.

 

### Question 2: What Do You Want to Learn?

 

Example:

 

```text

What specific questions are customers asking?

 

Where are customers struggling?

 

Are there common confusion points or recurring errors?

```

 

This tells Insights what to investigate.

 

## Why Are Guided Questions Important?

 

Imagine two developers analyzing the same 1,000 conversations.

 

### Developer A Asks:

 

> What are customers discussing?

 

Insights produces a broad overview of customer topics.

 

### Developer B Asks:

 

> Which products generate the most troubleshooting requests, and what errors occur most frequently?

 

Insights focuses on product-related troubleshooting patterns.

 

Both analyze the same conversations, but their reports answer different questions.

 

### Key Takeaway

 

**More specific questions generally produce more actionable insights.**

 

---

 

# 3. Creating Reports Using the SDK

 

Instead of manually creating reports through the UI, you can automate report generation using Python.

 

## Example

 

```python

from langsmith import Client

import os

 

client = Client()

 

report = client.generate_insights(

    name="Product Trends - March 2026",

    instructions=(

        "What are users asking about? "

        "Where are they struggling? "

        "Are there common confusion points or recurring errors?"

    ),

    openai_api_key=os.environ["OPENAI_API_KEY"],

)

```

 

## Code Explanation

 

| Component | Purpose |

|-----------|---------|

| `Client()` | Creates a LangSmith client |

| `generate_insights()` | Requests an Insights report |

| `name` | Specifies the report name |

| `instructions` | Defines what Insights should investigate |

| `openai_api_key` | Provides the API key used for analysis |

 

## Why Use the SDK?

 

Imagine your company wants to generate customer analytics every Monday.

 

Instead of manually creating reports, you can automate the workflow.

 

### Important

 

Report generation can take up to **30 minutes**.

 

---

 

# 4. Understanding the Insights Report

 

A completed report has three layers:

 

1. Executive summary

2. Top-level categories

3. Subcategories

 

---

 

## Layer 1: Executive Summary

 

This provides the most important findings.

 

For example:

 

> 32% of conversations involve Rocket Skates activation issues.

>

> 18% of conversations involve Giant Magnet performance questions.

>

> 12% of conversations involve shipping delays.

 

These figures are illustrative.

 

The executive summary helps managers quickly understand major customer problems.

 

It can also include clickable references to example traces.

 

### Purpose

 

**Identify the biggest problems without manually reading every conversation.**

 

---

 

## Layer 2: Top-Level Categories

 

These represent broad conversation topics.

 

### Example

 

```text

Customer Conversations

        |

        +-- Rocket Skates

        |

        +-- Giant Magnets

        |

        +-- Portable Holes

        |

        +-- Anvils

        |

        +-- Earthquake Pills

```

 

Each category contains related conversations.

 

For example:

 

```text

Rocket Skates: 350 conversations

 

Giant Magnets: 250 conversations

 

Portable Holes: 200 conversations

 

Anvils: 150 conversations

 

Earthquake Pills: 50 conversations

```

 

These are hypothetical counts.

 

Categories help you understand which product areas generate the most discussions.

 

---

 

## Layer 3: Subcategories

 

Subcategories provide more detailed information.

 

### Example

 

```text

Rocket Skates

    |

    +-- Activation Problems

    |

    +-- Battery Issues

    |

    +-- Speed Control Problems

    |

    +-- Safety Questions

```

 

Suppose Rocket Skates has 350 conversations.

 

Insights might discover:

 

| Subcategory | Conversations |

|-------------|---------------|

| Activation problems | 150 |

| Battery issues | 100 |

| Speed control | 60 |

| Safety questions | 40 |

 

Now you know that **activation problems are the most frequently discussed Rocket Skates issue**.

 

You can click a subcategory to inspect its individual traces.

 

## Important Distinction

 

| Level | Answers |

|-------|---------|

| Executive summary | What are the biggest findings? |

| Categories | What broad topics are customers discussing? |

| Subcategories | What specific problems exist within each topic? |

 

---

 

# 5. Scheduling Recurring Reports

 

Imagine you generate an Insights report today.

 

It shows:

 

```text

Rocket Skates activation errors: 32%

```

 

Your engineering team fixes the activation problem.

 

How do you know whether the fix worked?

 

You generate another report next week.

 

Suppose it shows:

 

```text

Rocket Skates activation errors: 8%

```

 

This suggests the issue is becoming less common.

 

However, you should also consider changes in traffic volume and the mix of conversations before concluding that the fix caused the decrease.

 

## Available Scheduling Options

 

| Schedule | Execution Time |

|----------|----------------|

| Daily | Every day at 8:00 UTC |

| Weekly | Every Monday at 8:00 UTC |

| Custom | Based on a cron expression |

 

## What Is a Dynamic Time Range?

 

Suppose your report configuration uses:

 

```text

Time range: Last 7 days

```

 

If the report runs on December 7, it analyzes the preceding seven days.

 

If it runs again on December 14, it analyzes the new preceding seven days.

 

You do not need to manually update the dates.

 

## Why Save the Report Configuration?

 

Saving the configuration helps keep the following consistent:

 

- Guided questions

- Categories

- Filters

- Analysis settings

 

This makes week-over-week comparisons more meaningful.

 

### Key Concept

 

**Scheduled Insights reports help you monitor how customer problems change over time.**

 

---

 

# 6. Cost Considerations

 

According to the lesson's estimates:

 

| Model Provider | Estimated Cost for 1,000 Threads |

|----------------|-----------------------------------|

| OpenAI | $1–$2 |

| Anthropic | $3–$4 |

 

These are approximate lesson estimates, not guaranteed current prices.

 

Actual costs depend on:

 

- Model selection

- Conversation length

- Number of threads

- Token consumption

 

### Important

 

Insights requires an eligible paid LangSmith plan, and generating reports may incur additional LLM API costs.

 

---

 

# 7. From Insights to Annotation Queues

 

This is one of the most important concepts for the LangChain Academy exam.

 

Let's understand it with an example.

 

Suppose Insights discovers:

 

> 150 customers are reporting Rocket Skates activation problems.

 

You now know a problem exists.

 

But does that automatically mean the agent is answering incorrectly?

 

**Not necessarily.**

 

Customers might be experiencing genuine product defects.

 

Alternatively, the agent might be giving incorrect troubleshooting instructions.

 

You need to investigate.

 

This is where **annotation queues** come in.

 

## Step 1: Insights Discovers a Pattern

 

```text

Insights Report

      |

      v

Rocket Skates

      |

      v

Activation Problems

      |

      v

150 Conversations

```

 

## Step 2: Send Traces to an Annotation Queue

 

You select the activation-problem subcategory.

 

Then you add its traces to an annotation queue.

 

An annotation queue is a collection of traces awaiting human review.

 

## Step 3: Human Review

 

Your support or engineering team examines the conversations.

 

### Example

 

**Customer:**

 

> My Rocket Skates are not activating.

 

**Agent:**

 

> Press the red button three times.

 

**Human Reviewer:**

 

> Incorrect. The correct procedure is to hold the blue button for five seconds.

 

The reviewer can add:

 

```text

Correctness: False

 

Issue: Incorrect activation instructions

 

Expected Answer:

Hold the blue button for five seconds.

```

 

This structured feedback makes the trace useful for future evaluation.

 

---

 

# 8. From Annotation Queues to Datasets

 

Once humans confirm the problem, you can add reviewed examples to a LangSmith dataset.

 

## Example Dataset

 

| User Input | Expected Output |

|------------|-----------------|

| How do I activate Rocket Skates? | Hold the blue button for five seconds |

| Why won't my Rocket Skates start? | Check the battery and activation procedure |

| How do I reset Rocket Skates? | Follow the documented reset procedure |

 

These are hypothetical product instructions.

 

The dataset contains examples of expected agent behavior.

 

## Why Create a Dataset?

 

Because you want to test whether your agent provides correct answers after you modify it.

 

This leads to **offline evaluations**.

 

---

 

# 9. Using Offline Evaluations to Prevent Regressions

 

Suppose your agent previously answered:

 

```text

Question:

How do I activate Rocket Skates?

 

Agent Answer:

Press the red button three times.

 

Expected Answer:

Hold the blue button for five seconds.

```

 

Your engineering team updates the agent.

 

Now you run an offline evaluation.

 

```text

Dataset Input

      |

      v

Updated Agent

      |

      v

Generated Answer

      |

      v

Evaluator

      |

      v

Compare Against Expected Behavior

      |

      v

Pass / Fail

```

 

If the agent produces the expected answer, the evaluation passes.

 

If it produces incorrect instructions, the evaluation fails.

 

This helps prevent **regressions**, meaning previously fixed problems reappearing after future changes.

 

## Complete Workflow

 

```text

Insights

    |

    v

Annotation Queue

    |

    v

Human Review

    |

    v

Dataset

    |

    v

Offline Evaluation

    |

    v

Agent Improvement

```

 

## Component Responsibilities

 

| Component | Responsibility |

|-----------|----------------|

| Insights | Discover recurring problems |

| Annotation queue | Enable human review |

| Dataset | Store confirmed examples |

| Offline evaluation | Test agent behavior |

| Agent improvement | Fix problems and reduce regressions |

 

## Why Not Move Directly from Insights to a Dataset?

 

Because Insights identifies patterns, but those patterns still need validation.

 

Human reviewers can:

 

1. Confirm whether the problem is genuine.

2. Identify incorrect agent behavior.

3. Provide correct answers.

4. Document edge cases.

5. Add structured feedback.

 

### Exam Takeaway

 

**Human review improves the quality and reliability of evaluation datasets.**

 

---

 

# 10. Lab: Product Analytics with Insights

 

The lab has two parts:

 

1. Open-ended discovery

2. Category-driven analysis

 

Both analyze the same batch of traces.

 

The difference is **who defines the categories**.

 

---

 

# Part 1: Open-Ended Discovery

 

## Step 1: Upload Traces

 

Run:

 

```bash

cd lca-production-monitoring/python/module-2

 

uv run python upload_traces.py --project ACME-product-analytics

```

 

This uploads sample customer-support traces into the `ACME-product-analytics` project.

 

## Step 2: Create an Insights Report

 

Navigate to:

 

**LangSmith → Tracing Project → + New → New Insights Report**

 

Configure the following.

 

### Report Name

 

```text

General Customer Trends

```

 

### What Does Your Agent Do?

 

```text

It's a customer support agent for ACME Industries.

```

 

### What Do You Want to Learn?

 

```text

How are customers using the agent?

 

What topics come up most?

```

 

Click **Run job**.

 

## What Happens?

 

You have not defined any categories.

 

Therefore, Insights discovers categories from the conversation data.

 

For example, it might discover:

 

```text

Customer Conversations

        |

        +-- Product Troubleshooting

        |

        +-- Shipping Questions

        |

        +-- Account Problems

        |

        +-- Warranty Questions

        |

        +-- Return Requests

```

 

These are illustrative categories, not confirmed lab results.

 

## Key Concept

 

**Open-ended discovery = Let Insights discover patterns automatically.**

 

## When Is It Useful?

 

Use this approach when:

 

- You do not know what customers are discussing.

- You want to discover unexpected problems.

- You want a broad overview of customer behavior.

- You are exploring a new dataset.

 

---

 

# Part 2: Category-Driven Analysis

 

Now you create another report using the same traces.

 

But this time, you explicitly define the categories.

 

## Step 1: Create Another Report

 

Navigate to:

 

**LangSmith → Tracing Project → + New → New Insights Report**

 

### Report Name

 

```text

Product Line Breakdown

```

 

### What Does Your Agent Do?

 

```text

It's a customer support agent for ACME Industries.

```

 

### What Do You Want to Learn?

 

```text

What specific questions are customers asking about each product line?

 

Where are they struggling?

 

Are there common confusion points?

```

 

## Step 2: Generate Configuration

 

Instead of selecting **Run job**, click:

 

**Generate config**

 

This opens the manual configuration interface.

 

Here you can customize:

 

- Categories

- Summary prompt

- Trace filters

- Other report settings

 

## Step 3: Define Categories

 

Create these six categories:

 

```text

1. Anvils

 

2. Rocket Skates

 

3. Giant Magnets

 

4. Portable Holes

 

5. Earthquake Pills

 

6. None

```

 

## Why Include "None"?

 

Not every customer question relates to a specific product.

 

For example:

 

**Customer:**

 

> How do I change my account password?

 

This question is not specifically about:

 

- Anvils

- Rocket Skates

- Giant Magnets

- Portable Holes

- Earthquake Pills

 

Therefore, it belongs in the **None** category.

 

The None category catches conversations that do not fit the five product lines.

 

## Step 4: Verify the Trace Filter

 

Confirm:

 

```text

Number of traces: 500

 

Time range: Last 24 hours

```

 

Then click **Run job**.

 

## Step 5: Examine the Results

 

Insights groups conversations into your predefined categories.

 

It also discovers subcategories within each product.

 

### Example: Rocket Skates

 

```text

Rocket Skates

    |

    +-- Activation Issues

    |

    +-- Battery Problems

    |

    +-- Speed Control

```

 

### Example: Giant Magnets

 

```text

Giant Magnets

    |

    +-- Magnetic Strength

    |

    +-- Installation

    |

    +-- Safety Questions

```

 

### Example: None

 

```text

None

    |

    +-- Account Management

    |

    +-- General Support

```

 

These examples illustrate the expected report structure.

 

## Key Concept

 

**Category-driven analysis = You define the broad categories, and Insights discovers detailed patterns within them.**

 

---

 

# 11. Open-Ended vs. Category-Driven Analysis

 

This is the most important comparison in the lab.

 

| Feature | Open-Ended Discovery | Category-Driven Analysis |

|---------|----------------------|--------------------------|

| Categories | Automatically discovered | Defined by you |

| Primary goal | Discover unknown patterns | Investigate known business areas |

| Flexibility | High | More structured |

| Best for | Exploration | Focused analysis |

| Example question | What are customers discussing? | Which product has the most problems? |

| Subcategories | Automatically discovered | Automatically discovered within defined categories |

 

## Real-World Analogy

 

Imagine you have 1,000 customer-support tickets.

 

### Open-Ended Discovery

 

You ask an analyst:

 

> Read these tickets and tell me what customers are discussing.

 

The analyst identifies topics independently.

 

### Category-Driven Analysis

 

You ask:

 

> Categorize these tickets by our five products, then identify the most common issues for each product.

 

The analyst follows your predefined structure.

 

### Key Difference

 

**Both methods analyze the same data, but answer different business questions.**

 

---

 

# 12. Understanding the Lab Questions

 

## Question 1

 

**Which of ACME's product lines is talked about the most by customers?**

 

A) Anvils

 

B) Rocket Skates

 

C) Giant Magnets

 

D) Portable Holes

 

E) Earthquake Pills

 

### How to Find the Answer

 

1. Open the **Product Line Breakdown** report.

2. Look at the top-level categories.

3. Compare their conversation counts or percentages.

4. Identify the product with the highest count.

 

### Answer

 

The provided lesson does not reveal the correct option.

 

You must examine the generated report.

 

---

 

## Question 2

 

**What topic appears in the "None" category that doesn't fit into any specific product line?**

 

A) Shipping logistics

 

B) Warranty questions

 

C) Account management

 

D) Return requests

 

### How to Find the Answer

 

1. Open the Product Line Breakdown report.

2. Find the **None** category.

3. Expand its subcategories.

4. Identify the topic that does not relate to a specific product.

 

### Answer

 

The correct answer depends on the actual report results.

 

---

 

# 13. Important Concepts for the LangChain Academy Exam

 

| Concept | What to Remember |

|---------|------------------|

| LangSmith Insights | Analyzes conversations to discover patterns |

| Guided questions | Tell Insights what to investigate |

| Open-ended discovery | Automatically discovers categories |

| Custom categories | Let you define top-level groupings |

| Executive summary | Highlights major findings |

| Subcategories | Reveal specific patterns within categories |

| Dynamic time range | Automatically analyzes a rolling time window |

| Scheduled reports | Track trends over time |

| Annotation queues | Enable human review of traces |

| Datasets | Store examples for evaluation |

| Offline evaluations | Test agent behavior against expected outcomes |

 

---

 

# 14. Final Summary

 

Remember these three major workflows.

 

## Workflow 1: Discover Customer Problems

 

```text

Traces

   |

   v

Insights Report

   |

   v

Categories

   |

   v

Subcategories

   |

   v

Findings

```

 

## Workflow 2: Improve Agent Quality

 

```text

Insights

   |

   v

Annotation Queue

   |

   v

Human Review

   |

   v

Dataset

   |

   v

Offline Evaluation

   |

   v

Agent Improvement

```

 

## Workflow 3: Monitor Product Trends

 

```text

Scheduled Insights Reports

          |

          v

    Compare Trends

          |

          v

    Identify Changes

          |

          v

 Prioritize Improvements

```

 

---

 

# 15. Most Important Exam Takeaways

 

1. **LangSmith Insights analyzes conversations at scale**, rather than requiring you to inspect every trace manually.

 

2. **Open-ended discovery** is useful when you want Insights to identify unknown patterns.

 

3. **Category-driven analysis** is useful when you already know which business areas you want to investigate.

 

4. **Guided questions determine the focus** of the analysis.

 

5. **Annotation queues provide human validation** before confirmed problems become evaluation examples.

 

6. **Offline evaluations help verify fixes** and prevent regressions.

 

7. **Scheduled reports help monitor changes** in customer behavior over time.

 

---

 

# 16. The Most Important Concept

 

### LangSmith Insights

 

Helps you discover **what customers are experiencing**.

 

### Annotation Queues

 

Help humans verify **whether those experiences reveal genuine problems**.

 

### Datasets

 

Store **confirmed examples and expected behavior**.

 

### Offline Evaluations

 

Help developers **verify that fixes work and prevent regressions**.

 

## Remember This Workflow for the Exam

 

**Insights → Annotation Queue → Human Review → Dataset → Offline Evaluation → Agent Improvement**

 

> **Final Takeaway:**

>

> LangSmith Insights transforms large volumes of agent conversations into actionable product insights.

>

> Human annotation validates those findings.

>

> Evaluation datasets and offline evaluations help turn those findings into measurable improvements in agent quality.

