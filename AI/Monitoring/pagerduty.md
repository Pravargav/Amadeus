# What is PagerDuty?

 

**PagerDuty** is an incident management and alerting platform used to notify the right engineers when something goes wrong in a production system.

 

Its main purpose is to help teams **detect, respond to, and resolve production incidents quickly**.

 

---

 

# 1. Real-World Example

 

Imagine you deployed a LangGraph AI agent into production.

 

Your application serves 10,000 customers daily.

 

Suddenly, something goes wrong:

 

- LLM API calls start failing.

- Response latency increases.

- Error rates jump from 1% to 30%.

- Customers cannot use the application.

 

## Without PagerDuty

 

```text

Production AI Agent

       |

       v

Error Rate Increases

       |

       v

Nobody Notices Immediately

       |

       v

Customers Report Problems

       |

       v

Engineers Investigate

       |

       v

Problem Resolved

```

 

## With PagerDuty

 

```text

Production AI Agent

       |

       v

LangSmith Monitoring

       |

       v

Error Rate Exceeds Threshold

       |

       v

PagerDuty Alert

       |

       v

On-Call Engineer Notified

       |

       v

Engineer Investigates

       |

       v

Incident Resolved

```

 

### Key Concept

 

**PagerDuty ensures that the responsible engineer gets notified when an incident occurs.**

 

---

 

# 2. How Does PagerDuty Work?

 

PagerDuty typically works through five stages.

 

| Stage | Explanation |

|-------|-------------|

| 1. Detection | A monitoring tool detects an issue |

| 2. Alerting | PagerDuty receives an alert |

| 3. Notification | The on-call engineer receives a notification |

| 4. Escalation | If nobody responds, PagerDuty alerts another engineer |

| 5. Resolution | Engineers investigate and resolve the incident |

 

Notifications can include:

 

- Push notifications

- SMS

- Phone calls

 

The notification method depends on the configuration.

 

---

 

# 3. LangSmith vs. PagerDuty

 

Since you're learning LangSmith Production Monitoring, this comparison is important.

 

| Feature | LangSmith | PagerDuty |

|---------|-----------|-----------|

| Primary purpose | AI observability | Incident management |

| Monitor LLM traces | Yes | Not its primary purpose |

| Track token usage | Yes | No native LLM tracing |

| Monitor LLM costs | Yes | Not its primary purpose |

| Detect AI application errors | Yes | Receives alerts from monitoring systems |

| Notify on-call engineers | Through integrations | Yes |

| Escalation policies | Not its primary focus | Yes |

| Incident response | Provides debugging information | Coordinates response |

 

## Simple Analogy

 

Think of a hospital:

 

- **LangSmith = Medical monitoring equipment:** Detects that something is wrong.

- **PagerDuty = Emergency notification system:** Alerts the responsible doctor.

- **Engineer = Doctor:** Investigates and fixes the problem.

 

### Key Difference

 

**LangSmith identifies problems in AI applications.**

 

**PagerDuty ensures the appropriate engineers are notified and can respond.**

 

---

 

# 4. What Is an On-Call Engineer?

 

An **on-call engineer** is responsible for responding to production incidents during an assigned period.

 

## Example

 

| Engineer | On-Call Schedule |

|----------|------------------|

| Engineer A | Monday |

| Engineer B | Tuesday |

| Engineer C | Wednesday |

 

Suppose an incident occurs on Tuesday.

 

PagerDuty automatically notifies **Engineer B**.

 

If Engineer B does not acknowledge the incident within the configured time, PagerDuty can escalate it to another engineer or team.

 

This is called an **escalation policy**.

 

## What Is an Escalation Policy?

 

An escalation policy defines who should be notified and what happens if the initial responder does not acknowledge an incident.

 

### Example

 

```text

Production Incident

        |

        v

PagerDuty Alert

        |

        v

Engineer B Notified

        |

        v

Acknowledged?

        |

        +---- Yes ----> Investigate Incident

        |

        +---- No

                |

                v

        Escalate to Engineer C

                |

                v

        Still Not Acknowledged?

                |

                v

        Escalate to Team Lead

```

 

### Key Concept

 

**Escalation policies help prevent critical incidents from being ignored.**

 

---

 

# 5. How Does PagerDuty Integrate with LangSmith?

 

Consider an AI agent running in production.

 

You configure monitoring for:

 

- Error rate greater than 10%.

- P95 latency greater than 10 seconds.

- Unexpected increases in LLM costs.

 

When an alert condition is triggered, the configured integration can send an event to PagerDuty.

 

PagerDuty then notifies the responsible engineer.

 

## Example Workflow

 

```text

Customer Request

        |

        v

LangGraph AI Agent

        |

        v

LLM Calls / Tool Calls

        |

        v

LangSmith Tracing

        |

        v

LangSmith Monitoring

        |

        v

Error Rate > 10%

        |

        v

Monitoring Alert Triggered

        |

        v

PagerDuty Integration

        |

        v

On-Call Engineer Notified

        |

        v

Engineer Investigates

        |

        v

Incident Resolved

```

 

### Important

 

This workflow requires configuring the appropriate alerting and PagerDuty integration.

 

---

 

# 6. Key Takeaways for LangChain Academy

 

Remember these distinctions:

 

| Tool | Main Responsibility |

|------|---------------------|

| LangGraph | Build and orchestrate AI agents |

| LangSmith | Trace, monitor, debug, and evaluate AI agents |

| PagerDuty | Alert engineers and coordinate incident response |

 

## Real-World Production Architecture

 

```text

                Customer

                   |

                   v

              AI Application

                   |

                   v

                LangGraph

                   |

                   v

             LLM / Tool Calls

                   |

                   v

                LangSmith

                   |

                   v

          Monitoring and Alerts

                   |

                   v

                PagerDuty

                   |

                   v

             On-Call Engineer

                   |

                   v

           Incident Resolution

```

 

---

 

# 7. Final Summary

 

### LangGraph

 

**Builds and runs the AI agent.**

 

### LangSmith

 

**Monitors, traces, debugs, and evaluates the AI agent.**

 

### PagerDuty

 

**Alerts the responsible engineers when something goes wrong.**

 

## Remember This for the Exam

 

> **LangGraph runs the agent.**

>

> **LangSmith monitors the agent.**

>

> **PagerDuty alerts the engineers when something goes wrong.**

 

All three can work together in a production AI application.
