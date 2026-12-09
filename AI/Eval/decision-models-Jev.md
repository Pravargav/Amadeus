# Decision Models (Jev) in LangSmith
## What Is a Decision Model?
A **Decision Model** is a specialized AI evaluator designed to make structured judgments rather than generate human-like explanations.
### Regular LLM (GPT, Claude, Gemini)
Input:
```text
Can this traveler attend a 3 PM meeting if their flight lands at 2:15 PM?
```
Output:
```text
The traveler may have enough time if the airport is near the meeting location,
but traffic and transportation could cause delays...
```
A traditional LLM produces:
- Natural language reasoning
- Explanations
- Analysis
- Free-form text
---
### Decision Model (Jev)
Input:
```text
Can this traveler attend a 3 PM meeting if their flight lands at 2:15 PM?
```
Output:
```text
0.63
```
or
```text
under 1 hour
```
or
```text
4
```
A Decision Model returns:
- Scores
- Labels
- Categories
- Structured outputs only
No explanations.
---
# Why Do Decision Models Exist?
Imagine evaluating:
```text
100,000 production traces
```
### Using GPT-5.5
```text
100,000 evaluations
× 2-3 sec each
≈ many hours
```
Costs are also relatively high.
---
### Using Jev
```text
100,000 evaluations
× <0.5 sec each
≈ dramatically faster
```
And significantly cheaper.
---
## Primary Goals of Decision Models
Decision Models are optimized for:
✅ Speed
✅ Low Cost
✅ Consistency
✅ Large-Scale Evaluation
Instead of:
❌ Deep reasoning
❌ Detailed explanations
❌ Human-style analysis
---
# What Is Jev?
**Jev** is TypeSafe's Decision Model integrated into LangSmith.
Think of it as:
| Tool | Purpose |
|--------|----------|
| GPT-5.5 | General intelligent evaluator |
| Jev | Fast specialized evaluator |
Jev understands natural language similarly to an LLM but produces only structured answers.
---
# Types of Questions Jev Supports
## 1. Noul (Yes / No)
Returns a value between:
```text
0.0 = Definitely No
1.0 = Definitely Yes
```
### Example
Question:
```text
Does the recommended flight get the traveler to the meeting on time?
```
Response:
```text
0.92
```
Interpretation:
```text
Almost certainly yes
```
---
## 2. Choice
Selects one option from a predefined list.
### Example
Question:
```text
How much time remains between landing and the meeting?
```
Choices:
```text
under 1 hour
1 to 2 hours
over 2 hours
no time given
```
Response:
```text
under 1 hour
```
---
## 3. Score
Returns a numerical rating.
### Example
Question:
```text
How well does this answer satisfy the user's request?
```
Scale:
```text
1–5
```
Response:
```text
4
```
---
# What Happened in This Lesson?
The lesson compares two evaluators:
| Evaluator | Type |
|------------|---------|
| GPT-5.5 | LLM Judge |
| Jev | Decision Model |
Both evaluated flight-planning responses.
---
## Example Scenario
Traveler:
```text
I have a meeting at 3 PM.
```
Flight lands:
```text
2:15 PM
```
Question:
```text
Will the traveler arrive in time?
```
---
### GPT-5.5 Judge
Result:
```text
Fail
```
Reasoning:
```text
45 minutes may not be sufficient.
```
---
### Jev Judge
Result:
```text
0.50 - 0.65
```
Interpretation:
```text
Possibly yes
Uncertain
```
Using a threshold:
```text
>= 0.50  → Pass
< 0.50   → Fail
```
Jev may therefore classify it as:
```text
Pass
```
while GPT classifies it as:
```text
Fail
```
---
# Why Did They Disagree?
The requirement itself was ambiguous.
No explicit rule defined:
```text
Is 45 minutes enough?
```
As a result:
- GPT interpreted one way
- Jev interpreted another way
Neither is necessarily wrong.
The policy is unclear.
---
# Why Uncertainty Is Valuable
### High Confidence
```text
0.95
0.99
```
Usually indicates:
```text
Clear requirement
Clear answer
```
---
### Medium Confidence
```text
0.55
0.62
```
Usually indicates:
```text
Ambiguous requirement
Borderline case
Need policy clarification
```
Decision models can therefore reveal gaps in business requirements.
---
# Why Attach Jev to a Dataset?
In LangSmith, evaluators can automatically run whenever experiments execute.
Without Jev:
```text
Run GPT
Run GPT
Run GPT
Run GPT
...
```
for every evaluation.
---
With Jev:
```text
Configure once
```
and every experiment automatically receives:
```text
Arrival score
Time-to-spare label
Safety score
Relevance score
```
generated in the background.
This scales evaluation dramatically.
---
# Real-Life Analogy
## GPT Judge = Senior Manager
Question:
```text
Should we approve this insurance claim?
```
Response:
```text
I reviewed the policy,
considered customer history,
risk factors,
exceptions,
and therefore recommend approval.
```
Features:
- Detailed reasoning
- Rich explanations
- Human-readable analysis
---
## Jev = Checklist Auditor
Question:
```text
Does this claim satisfy rule X?
```
Response:
```text
YES
```
Features:
- No discussion
- No explanation
- Just the decision
---
# LangGraph Analogy
## GPT Judge
Think of it like a human code reviewer:
```text
Reads code
Explains issues
Suggests improvements
Provides detailed feedback
```
---
## Jev
Think of it like a CI/CD quality gate:
```text
PASS ✅
FAIL ❌
Score = 0.81
```
No reasoning.
Only a decision.
---
# When Should You Use Jev?
Use Jev when:
✅ Same evaluation is repeated thousands of times
✅ Speed matters
✅ Cost matters
✅ Structured outputs are sufficient
✅ Explanations are unnecessary
---
### Common Use Cases
```text
Did the agent answer the question?
Is the flight on time?
Is the response safe?
Which category does this output belong to?
Rate relevance on a 1–5 scale.
```
---
# When Should You Use an LLM Judge?
Use GPT, Claude, or Gemini when:
✅ You need explanations
✅ Evaluation rubric is complex
✅ Criteria are subjective
✅ Humans will review the evaluation
✅ Debugging is required
---
### Common Use Cases
```text
Why is this answer wrong?
Which hallucinations occurred?
Which policy was violated?
How should the answer be improved?
Why did the model fail?
```
---
# Jev vs GPT Judge
| Aspect | GPT Judge | Jev Decision Model |
|----------|------------|-------------------|
| Purpose | Reasoning + Evaluation | Fast Evaluation |
| Output | Free-form text | Structured result |
| Explanation | Yes | No |
| Cost | Higher | Lower |
| Speed | Slower | Faster |
| Scalability | Moderate | Very High |
| Consistency | Variable | More Consistent |
| Best For | Debugging & Analysis | Production Metrics |
---
# Connection to LangGraph
```text
LangGraph Agent
       │
       ▼
Produces Output
       │
       ▼
LangSmith Evaluation Layer
       │
 ┌─────┴─────┐
 ▼           ▼
GPT Judge   Jev Judge
(Explain)   (Fast Score)
```
Key point:
The agent remains identical.
Only the evaluation mechanism changes.
---
# Production Interpretation
A useful mental model:
```text
Agent = Application
GPT Judge = Human Reviewer
Jev = Automated Quality Gate
```
Just as modern software pipelines use both:
```text
Automated Tests
+
Human Code Reviews
```
Modern AI systems often use both:
```text
Jev Decision Models
+
LLM Judges
```
---
# Exam / Interview One-Line Answer
> **Jev is a specialized decision model from TypeSafe that reads natural-language inputs and returns structured judgments (yes/no scores, categorical labels, or numeric ratings) much faster and cheaper than a general-purpose LLM judge, making it ideal for large-scale LangSmith evaluations.**
---
# Key Takeaway
```text
GPT Judge
    ↓
Explains Decisions
Jev
    ↓
Makes Decisions
```
Or even more simply:
```text
GPT Judge = "Why?"
Jev = "What?"
```
Both can evaluate the same LangGraph application, but Jev is optimized for fast, low-cost, high-volume evaluation while LLM judges are optimized for reasoning and explanation.
