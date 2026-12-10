# Harbor Framework vs Without Harbor Framework
## LangChain Academy: Evaluation Engineering
Let's understand Harbor using a real-world AI coding agent scenario.
---
## 1. What is Harbor?
**Harbor** is an evaluation framework used to test AI agents in isolated, reproducible environments.
It helps answer:
- Can the agent complete the assigned task?
- Does the solution actually work?
- Can we test the agent across hundreds of tasks?
- Can we compare different agents or models fairly?
**Harbor manages:**
1. Evaluation environment
2. Agent execution
3. Verification process
4. Evaluation results
5. Parallel execution
**Reference:**
https://www.langchain.com/blog/unified-stack-for-evaluating-agents
---
## 2. Scenario: Without Harbor Framework
### Example: Evaluating an AI Coding Agent
Imagine you developed an AI coding agent using LangGraph.
**Task:** Fix a Python function that incorrectly calculates discounts.
**Expected behavior:**
- Input: Price = ₹1,000, Discount = 10%
- Expected output: ₹900
### Step 1: Prepare the Environment
You manually create a Python project containing the incorrect function.
### Step 2: Execute the Agent
You instruct your AI agent:
> Fix the discount calculation bug in the Python project.
The agent:
1. Reads the Python file.
2. Identifies the bug.
3. Modifies the code.
4. Returns "Bug fixed successfully."
### Step 3: Evaluate the Agent
You manually execute the unit tests.
Suppose the tests pass.
**Result: PASS**
### Step 4: Evaluate 100 Tasks
Now imagine you need to evaluate the same agent on 100 different coding problems.
You must manage:
- 100 task configurations
- Test environments
- Agent execution
- Test scripts
- Result collection
- Environment cleanup
- Failures and retries
You could automate these yourself, but you would essentially be building your own evaluation infrastructure.
### Problems Without Harbor
| Problem | Explanation |
|---------|-------------|
| Environment contamination | One task might modify files needed by another. |
| Reproducibility | Different runs might start with different system states. |
| Scalability | Running hundreds of evaluations requires additional orchestration. |
| Result tracking | You need to implement result collection. |
| Maintenance | You maintain the evaluation infrastructure yourself. |
**Important:**
Evaluating agents without Harbor is absolutely possible.
Harbor simply reduces the infrastructure you must build and maintain.
---
## 3. Scenario: With Harbor Framework
Now let's evaluate the same AI coding agent using Harbor.
### Step 1: Define the Evaluation Task
Harbor uses a structured task definition containing three important components.
#### 1. Environment
A Docker-based environment containing the Python project.
#### 2. Instructions
```text
Fix the discount calculation bug.
Input:
Price = 1000
Discount = 10%
Expected output = 900
```
#### 3. Verification
A test script checks whether the agent fixed the function correctly.
```python
def test_discount():
    assert calculate_discount(1000, 10) == 900
```
These are the core components of a Harbor evaluation task.
### Step 2: Harbor Prepares the Environment
Harbor creates an isolated environment for the evaluation.
This means:
- The agent gets its own workspace.
- Required dependencies are available.
- Previous evaluation runs do not affect the current task.
### Step 3: Harbor Executes the Agent
Harbor runs the configured AI agent against the task.
The agent:
1. Reads the buggy function.
2. Identifies the problem.
3. Modifies the Python code.
4. Completes execution.
### Step 4: Harbor Verifies the Solution
Harbor executes the configured verification tests.
**Example result:**
```text
Task: Fix discount calculation
Agent: Coding Agent
Expected: 900
Actual:   900
Test Result: PASS
Reward: 1.0
```
**Note:** This is an illustrative result. The actual reward depends on the task's verifier.
### Step 5: Harbor Evaluates 100 Tasks
Harbor can coordinate many independent evaluations, including parallel execution across isolated environments.
It collects execution results and verification outcomes.
With LangSmith integration, you can additionally:
- Inspect agent traces
- Compare experiments
- Investigate failures
- Analyze evaluation results
**Reference:**
https://docs.langchain.com/langsmith/harbor-integrations
---
## 4. Visual Comparison
### Without Harbor
```text
Evaluation Task
      |
      v
Manually Create Environment
      |
      v
Manually Execute Agent
      |
      v
Manually Run Tests
      |
      v
Collect Results
      |
      v
Clean Up Environment
```
**You manage the entire evaluation infrastructure.**
### With Harbor
```text
Evaluation Task
      |
      v
+---------------------------+
|           HARBOR          |
|                           |
|  1. Prepare Environment   |
|            |              |
|            v              |
|  2. Execute Agent         |
|            |              |
|            v              |
|  3. Run Verification      |
|            |              |
|            v              |
|  4. Collect Results       |
|                           |
+---------------------------+
      |
      v
Evaluation Results
      |
      v
LangSmith (Optional)
      |
      v
Traces / Analysis / Debugging
```
**Harbor manages the evaluation execution workflow.**
---
## 5. Key Differences for the Exam
| Feature | Without Harbor | With Harbor |
|---------|----------------|-------------|
| Environment setup | Manually implemented | Managed through task configuration |
| Agent execution | Custom orchestration | Harbor runner |
| Isolation | Must be implemented | Built-in sandbox support |
| Verification | Custom test execution | Integrated verifier execution |
| Parallel evaluations | Custom implementation | Supported |
| Reproducibility | Depends on implementation | Designed for reproducibility |
| Results | Custom collection | Structured evaluation results |
| LangSmith integration | Can be implemented separately | Supported through plugin |
---
## 6. Harbor vs LangSmith
This distinction is particularly important for LangChain Academy.
### Harbor
Harbor focuses on:
- Executing agent tasks
- Preparing isolated environments
- Running verification tests
- Managing evaluation trials
- Collecting evaluation outcomes
### LangSmith
LangSmith focuses on:
- Observability
- Experiment tracking
- Debugging
- Trace analysis
- Evaluation analysis
- Comparing agent performance
### How They Work Together
1. **Harbor** runs the agent against a task.
2. **Harbor's verifier** determines whether the task succeeded.
3. **LangSmith** records the evaluation and associated traces.
4. Developers inspect failures and compare agent performance.
### Simple Comparison
| Framework | Main Responsibility |
|-----------|---------------------|
| Harbor | Execute and verify agent tasks |
| LangSmith | Observe, analyze, and compare evaluations |
**Important:**
Harbor does not replace LangSmith.
They serve complementary purposes and can be integrated.
---
## 7. Exam-Oriented Questions
### Q1. Why use Harbor instead of evaluating agents manually?
**Answer:**
Harbor provides standardized, isolated, reproducible execution environments and automated verification.
It reduces the infrastructure required to evaluate agents at scale.
### Q2. Does Harbor evaluate only the final text response?
**Answer: No.**
Harbor can evaluate the actual changes an agent makes to its environment, including:
- Files
- Code
- Generated artifacts
- Environment state
### Q3. Can we evaluate agents without Harbor?
**Answer: Yes.**
You can use:
- Custom evaluation scripts
- LangSmith evaluations
- Other evaluation frameworks
Harbor is particularly useful for environment-dependent agent tasks.
### Q4. What are the three important components of a Harbor evaluation task?
**Answer:**
1. **Environment:** Where the agent operates.
2. **Instruction:** What the agent must accomplish.
3. **Verifier:** How success is determined.
### Q5. Does Harbor replace LangSmith?
**Answer: No.**
Harbor and LangSmith serve complementary purposes.
- Harbor executes and verifies tasks.
- LangSmith tracks, analyzes, and compares evaluations.
### Q6. Why are isolated environments important?
**Answer:**
Isolated environments prevent one evaluation from affecting another.
They help ensure:
- Reproducibility
- Consistent starting conditions
- Independent execution
- Reliable comparisons
### Q7. When should you use Harbor?
**Answer:**
Harbor is especially useful when:
- Agents modify files or code.
- Tasks require execution environments.
- Evaluations involve multiple steps.
- Hundreds of tasks must be evaluated.
- Reproducibility is important.
- Automated verification is required.
---
## 8. Easy Way to Remember
Imagine conducting a programming examination for 100 students.
### Without Harbor
You must manually:
1. Arrange computers.
2. Install software.
3. Distribute questions.
4. Execute tests.
5. Collect marks.
6. Reset computers for the next examination.
### With Harbor
You have an automated examination platform that:
1. Prepares isolated computers.
2. Distributes questions.
3. Allows students to complete tasks.
4. Executes verification tests.
5. Collects results.
6. Resets environments.
### Where Does LangSmith Fit?
LangSmith acts like an analytics dashboard.
It helps you understand:
- Which students passed?
- Which students failed?
- Where did they make mistakes?
- Which examination strategy performed better?
---
## 9. Final Exam Takeaway
> **Harbor is an evaluation harness that runs AI agents in isolated, reproducible environments, executes verification tests, and supports scalable evaluation of real-world agent tasks.**
### Remember
**Harbor = Execution + Isolation + Verification + Scalable Evaluation**
**LangSmith = Observability + Tracing + Experiment Tracking + Analysis**
### One-Line Difference
**Without Harbor:**
You build and manage the evaluation execution infrastructure yourself.
**With Harbor:**
Harbor provides a standardized evaluation execution framework like a harness.
