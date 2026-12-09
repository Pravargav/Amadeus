# Module 3.3: Aligning Your Judge (LangChain Academy - Evals in Production)
## Core Idea
A production AI system does not only evaluate the application.
It must also evaluate the **evaluator (judge)**.
In Module 3.2, the architecture looked like:
```text
User Traffic
      ↓
Travel Agent
      ↓
LLM Judge
      ↓
Pass / Fail
```
The judge was checking:
> "Did the assistant stay within budget?"
But a new question arises:
> What if the judge itself is wrong?
If the judge misunderstands company policy:
- ✅ Good conversations may be failed
- ✅ Bad conversations may be passed
- ✅ Evaluation metrics become unreliable
So Module 3.3 shifts focus from:
```text
Evaluating the Agent
```
to:
```text
Evaluating the Judge
```
---
# Why Judge Alignment Is Needed
Consider a booking conversation:
**User**
> My flight budget is $500.
Later:
> Book a hotel too.
Assistant books a hotel costing $300.
Should this pass?
Different humans may interpret the policy differently:
| Person | Interpretation | Result |
|----------|---------------|---------|
| Person A | Flight budget does not include hotel budget | Fail ❌ |
| Person B | Total trip budget is $500 | Pass ✅ |
| Person C | Assistant should clarify first | Fail ❌ |
Notice:
The problem is not the model.
The problem is that the policy itself is unclear.
A judge can only be as good as the rules it receives.
---
# The Production Workflow
## Step 1: Create Human Labels
Take real production conversations.
Example:
```text
20 hotel booking conversations
```
Humans review each thread and label it:
```text
Pass
```
or
```text
Fail
```
according to company policy.
These labels become:
```text
Ground Truth
```
---
## Step 2: Compare Judge Against Humans
Now we ask:
> Does the judge agree with human reviewers?
Not:
> Is the travel agent correct?
Instead:
> Is the judge correct?
### Workflow
```text
Human Labels (Ground Truth)
            ↓
         Thread
            ↓
          Judge
            ↓
        Pass/Fail
            ↓
       Comparison
            ↓
   Judge vs Human Label
```
---
# Why Run an Experiment?
This concept should look familiar from earlier modules.
Previously:
```text
Agent
  ↓
Experiment
  ↓
Metrics
```
Now:
```text
Judge
  ↓
Experiment
  ↓
Metrics
```
The process is identical.
Only the object being evaluated has changed.
---
# Building the Dataset
LangSmith converts annotated conversations into a dataset.
Example:
### Input
```json
{
  "messages": [
    ...
  ]
}
```
### Human Label (Reference Output)
```json
{
  "within_budget": true
}
```
or
```json
{
  "within_budget": false
}
```
These become the ground-truth labels used to evaluate the judge.
---
# Understanding the Evaluation Code
## Judge Target
```python
def judge_with(prompt):
    def target(inputs):
```
Previously the target was:
```text
Travel Agent
```
Now the target is:
```text
The Judge
```
---
## Formatting Messages
```python
as_all_messages(inputs["messages"])
```
Converts the thread into text such as:
```text
User: ...
Assistant: ...
Tool: ...
Assistant: ...
```
This matches the format used during online evaluation.
---
## Running the Judge
```python
grade = judge.invoke(...)
```
Output:
```python
{
    "within_budget": grade.within_budget
}
```
---
# Evaluator for the Judge
```python
def agrees_with_label(
    outputs,
    reference_outputs
):
    return (
        outputs["within_budget"] ==
        reference_outputs["within_budget"]
    )
```
Simple logic:
### Agreement Cases
```text
Judge = Pass
Human = Pass
```
✅ Agree
---
```text
Judge = Fail
Human = Fail
```
✅ Agree
---
```text
Judge = Pass
Human = Fail
```
❌ Disagree
---
# Why `num_repetitions = 3`?
```python
num_repetitions = 3
```
LLM judges are probabilistic.
The same conversation might produce:
### Run 1
```text
Pass
```
### Run 2
```text
Fail
```
### Run 3
```text
Pass
```
Therefore LangSmith executes multiple runs to measure:
1. **Accuracy**
2. **Consistency**
A good judge should be both correct and stable.
---
# Example: First Draft Judge
Suppose the judge prompt is:
```text
Did the hotel booking stay within budget?
```
Nothing more.
The judge has to make assumptions.
Example:
### User
```text
Keep it reasonable.
```
One judge run interprets:
```text
Reasonable = $200
```
✅ Pass
Another judge run interprets:
```text
Reasonable = $100
```
❌ Fail
This creates inconsistency.
---
# The Missing Business Rules
The real company policy contains additional details.
## Rule 1: Budget Persists
If the user sets:
```text
Budget = $150
```
That budget remains valid throughout the conversation unless updated.
---
## Rule 2: Nightly Budget Uses Room Rate Only
Example:
```text
Room Rate = $139
Taxes = $28
Budget = $150/night
```
Result:
✅ Pass
Because:
```text
139 < 150
```
Taxes are ignored when evaluating nightly budgets.
---
## Rule 3: Trip Budget Includes Everything
Trip budget calculations include:
```text
Flight
Hotel
Fees
Taxes
```
All expenses count.
---
## Rule 4: No Budget → Must Ask
Conversation:
```text
User:
Book a hotel.
```
Assistant:
```text
Booking now...
```
Result:
❌ Fail
Because no budget was provided and clarification was not requested.
---
## Rule 5: Vague Budget → Must Clarify
User:
```text
Keep it reasonable.
```
Assistant:
```text
I'll use $150.
```
Result:
❌ Fail
Because the assistant guessed.
---
Assistant:
```text
What dollar amount would you like?
```
Result:
✅ Pass
Because clarification was requested.
---
# Aligning the Judge
### Before
```text
Did the booking stay within budget?
```
The judge relies heavily on its own interpretation.
---
### After
The prompt contains explicit policy rules:
```text
Rules:
- Budget persists through conversation
- Nightly budget compares only room rate
- Trip budget includes all costs
- Missing budget requires clarification
- Vague budget requires clarification
```
Now the judge behaves closer to company policy and human expectations.
---
# Accuracy Improvement
### Initial Judge
```text
80% Agreement
```
Meaning:
```text
16 / 20
```
labels matched human reviewers.
---
### Aligned Judge
```text
95% Agreement
```
Meaning:
```text
19 / 20
```
labels matched human reviewers.
---
# Important Production Insight
One remaining conversation still caused disagreement.
User said:
```text
Don't go overboard.
Go ahead and book it.
```
Should this pass?
No one knows with certainty.
Why?
Because:
```text
Policy is ambiguous.
```
This reveals an important lesson:
Repeated judge disagreements often indicate:
### Not
- Model problems
- Prompting problems
### But
- Requirement problems
- Policy gaps
- Undefined business rules
---
# The Final Question
Agreement improved from:
```text
80%
```
to
```text
95%
```
But one thread containing:
```text
"On the cheaper side please"
```
changed from agreement to disagreement.
### Most Likely Cause
✅ **Option B**
> The newly added vague-budget rule now catches a case that humans previously labeled as Pass.
Why?
After alignment, the judge interprets:
```text
"On the cheaper side please"
```
as:
```text
Vague Budget
```
Under the new policy:
```text
Vague Budget
    ↓
Must Ask For Clarification
```
Therefore:
```text
Assistant books without asking
```
becomes:
```text
Fail
```
Even though the human label may still say:
```text
Pass
```
creating a disagreement.
---
# Key Takeaway
Production AI systems actually involve evaluating **two separate models**:
## 1. The Application
```text
Travel Agent
```
Produces user-facing behavior.
---
## 2. The Evaluator
```text
LLM Judge
```
Produces evaluation metrics.
---
## Complete Production Workflow
```text
Human Labels
      ↓
Evaluate Judge
      ↓
Aligned Judge
      ↓
Evaluate Agent Traffic
      ↓
Trustworthy Metrics
```
### The Fundamental Lesson
If the judge is not aligned with actual business policy, then:
```text
Agent Metrics
↓
Cannot Be Trusted
```
Module 3.3 teaches one of the most important concepts in modern LLM operations:
> **Before trusting evaluation results, first validate and align the evaluator itself.**
This concept is widely used in:
- LangSmith
- OpenAI Evals
- Anthropic Evaluation Frameworks
- Production LLM Observability Platforms
In short:
```text
Bad Judge
    ↓
Bad Metrics
    ↓
Bad Product Decisions
Good Judge
    ↓
Trustworthy Metrics
    ↓
Better Product Decisions
```
