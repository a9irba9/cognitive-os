# Cognitive OS — Cognitive Kernel / Core Architecture v1.0

**Status:** Detailed subsystem specification
**Parent specification:** `docs/00-architecture-and-blueprint-v1.0.md`
**Validation authority:** `docs/01-architecture-validation-and-system-invariants-v1.0.md`
**Implementation status:** Design only; no production implementation implied

---

## 1. Purpose

The Cognitive Kernel is the central coordination layer of the Cognitive OS. It converts events and user/environmental state into bounded cognitive work, coordinates goals, attention, memory obligations, capability selection, reasoning, validation, and execution, and maintains a coherent system state.

The Kernel is **not** a monolithic LLM, an unrestricted autonomous agent, or a replacement for deterministic subsystems. It is an orchestration and cognitive-control layer composed of explicit services and state machines.

Its central responsibility is:

> Determine what the system should currently pay attention to, what it is trying to accomplish, what information/capabilities it needs, what reasoning is justified, and what validated action may occur next.

---

## 2. Scope

This document specifies:

- Kernel responsibilities and boundaries
- internal components
- event intake and dispatch
- world-state coordination
- cognitive state
- goals and active objectives
- attention and scheduling hooks
- memory obligations
- capability discovery
- model arbitration hooks
- planning and execution coordination
- validation hooks
- interruption and cancellation
- failure and recovery
- resource-aware behavior
- observability
- security boundaries
- interfaces and contracts
- invariants and acceptance criteria

It does not specify the detailed implementation of the Event Bus, Memory subsystem, Attention subsystem, Model Runtime, or Runtime/Tool system; those receive separate specifications.

---

## 3. Design principles

### 3.1 The Kernel coordinates; it does not own everything

The Kernel should not directly implement OCR, speech recognition, vector search, browser automation, database storage, model inference, or operating-system actions. It requests capabilities through interfaces.

### 3.2 Deterministic control around probabilistic reasoning

LLMs may interpret, reason, plan, summarize, critique, or generate. Deterministic services own state transitions, authorization, scheduling constraints, resource budgets, event identity, capability registration, and other operations where deterministic behavior is required.

### 3.3 State is explicit

The Kernel must not rely on an LLM's conversational context as the system's authoritative state. Current tasks, goals, permissions, resource state, event status, and important world facts exist outside the model context.

### 3.4 No hidden autonomous authority

The Kernel may initiate internal computation, background retrieval, prediction, and proactive preparation according to policy. It cannot convert a model suggestion into a privileged real-world action without passing governance controls.

### 3.5 Bounded autonomy

Autonomy is represented as an explicit policy/permission level. The Kernel must know whether an action is advisory, reversible, user-approved, automatically permitted, or prohibited.

### 3.6 Fail closed for authority; fail soft for capability

When authorization is uncertain, the system must not assume permission. When an ordinary capability fails, unrelated capabilities should continue whenever practical.

---

## 4. Responsibilities

The Cognitive Kernel is responsible for:

1. Maintaining the authoritative active cognitive state.
2. Receiving and classifying events through the Event Bus.
3. Coordinating the Cognitive Scheduler.
4. Maintaining active goals and task relationships.
5. Creating and resolving memory obligations.
6. Requesting context activation from Memory.
7. Querying the Capability Graph.
8. Invoking the Cognitive Router for reasoning/tool selection.
9. Coordinating planning and execution stages.
10. Enforcing lifecycle/state transitions.
11. Requesting governance evaluation before consequential actions.
12. Handling interruptions and cancellation.
13. Recording decision traces.
14. Responding to component health changes.
15. Cooperating with resource management.
16. Managing proactive/background cognitive work within policy.
17. Reporting inability or uncertainty instead of fabricating capability.

---

## 5. Non-responsibilities

The Kernel must not directly:

- store all historical memory internally;
- implement a vector database;
- run arbitrary shell commands without Runtime controls;
- make network requests directly;
- contain provider-specific LLM code;
- bypass permission checks;
- determine truth solely from model confidence;
- permanently store all raw sensor data;
- assume that every event deserves immediate user attention;
- decide resource allocation without the Resource Manager;
- silently install untrusted skills;
- treat model-generated text as executable instructions without validation.

---

## 6. Internal architecture

```text
                         +----------------------+
                         |       EVENT BUS       |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |   KERNEL EVENT GATE  |
                         | normalize / correlate |
                         | validate / classify   |
                         +----------+-----------+
                                    |
             +----------------------+----------------------+
             |                      |                      |
             v                      v                      v
   +----------------+    +-------------------+    +------------------+
   | WORLD MODEL    |    | COGNITIVE         |    | GOAL / TASK      |
   | Coordinator    |    | SCHEDULER         |    | MANAGER          |
   +-------+--------+    +---------+---------+    +--------+---------+
           |                       |                       |
           +-----------------------+-----------------------+
                                   |
                                   v
                         +----------------------+
                         | COGNITIVE DECISION  |
                         | CONTROLLER          |
                         +----------+-----------+
                                    |
               +--------------------+--------------------+
               |                    |                    |
               v                    v                    v
      +----------------+   +------------------+   +------------------+
      | MEMORY         |   | CAPABILITY       |   | RESOURCE         |
      | OBLIGATIONS    |   | GRAPH / ROUTER   |   | MANAGER          |
      +-------+--------+   +--------+---------+   +------------------+
              |                     |
              |                     v
              |            +--------------------+
              |            | REASONING / PLAN   |
              |            +----------+---------+
              |                       |
              +-----------+-----------+
                          |
                          v
                +----------------------+
                | GOVERNANCE GATE      |
                | Trust / Policy /     |
                | Permission           |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | EXECUTION CONTROLLER |
                +----------+-----------+
                           |
                           v
                      RUNTIME / TOOLS
                           |
                           v
                      RESULT EVENTS
                           |
                           +-----> Kernel
```

---

## 7. Kernel event lifecycle

Every significant external or internal stimulus follows a controlled lifecycle.

### Stage 1 — Intake

The Event Bus delivers an event with an immutable event ID and metadata.

### Stage 2 — Gate

The Kernel Event Gate validates schema, provenance, timestamp sanity, correlation metadata, and basic trust classification.

Malformed or unauthorized internal events are rejected or quarantined according to policy.

### Stage 3 — World-state update

Relevant event facts are applied to the World Model. The event itself remains traceable independently of the model state.

### Stage 4 — Scheduling assessment

The Scheduler determines whether the event should:

- be ignored;
- be archived;
- be queued;
- update an existing task;
- trigger background cognition;
- notify the user;
- interrupt the current task;
- trigger emergency handling.

### Stage 5 — Goal relationship

The Goal/Task Manager determines whether the event:

- satisfies an existing goal;
- changes a goal;
- creates a new goal;
- invalidates a plan;
- provides evidence relevant to a goal;
- is unrelated to active goals.

### Stage 6 — Cognitive decision

The Decision Controller constructs the requirements for the next cognitive step.

### Stage 7 — Context and capability activation

Required memory and capabilities are activated before reasoning is requested.

### Stage 8 — Reasoning or deterministic execution

The Router chooses the least-cost adequate capability. If reasoning is necessary, it selects an appropriate model tier.

### Stage 9 — Governance

Any consequential action passes Trust, Policy, and Permission evaluation.

### Stage 10 — Execution

The Execution Controller submits an authorized action to the Runtime.

### Stage 11 — Verification

The result is checked against expected outcomes. Failure creates a result/error event and may trigger replanning.

### Stage 12 — Consolidation

Relevant facts, decisions, outcomes, and lessons are passed to Memory and Learning/Knowledge Compilation according to retention policy.

---

## 8. Cognitive state model

The Kernel maintains explicit state separate from LLM context.

### Required state categories

#### System state

- node health
- component health
- Internet availability
- resource pressure
- active model state
- speech state
- perception availability

#### User state

- current interaction mode
- current task
- known user preferences relevant to the active task
- user attention state where observable
- permission context

#### Cognitive state

- active goals
- active tasks
- pending decisions
- pending memory obligations
- active plans
- assumptions
- unresolved uncertainties
- current attention target
- active interruptions

#### Execution state

- running actions
- queued actions
- cancellable actions
- completed actions
- failed actions
- awaiting-approval actions

No LLM context window is the source of truth for these states.

---

## 9. Task model

A task is an explicit object rather than an implicit conversational intention.

Conceptual fields:

```text
Task ID
Parent Goal ID
Trigger Event IDs
Description
Intent hypothesis
Desired outcome
Priority
Urgency
Importance
Risk
Confidence
Required capabilities
Required memory domains
Required model class
Current state
Current plan
Active step
Dependencies
Deadline
Interruptibility
Cancellation policy
Authorization state
Resource budget
Created time
Updated time
Owner/context
```

### Task states

```text
CREATED
  |
  v
ASSESSED
  |
  +----> WAITING_FOR_INPUT
  |
  v
CONTEXT_ACTIVATION
  |
  v
PLANNING
  |
  v
AWAITING_AUTHORIZATION (when required)
  |
  v
EXECUTING
  |
  +----> INTERRUPTED
  |          |
  |          v
  |       RESUMABLE / CANCELLED
  |
  v
VERIFYING
  |
  +----> REPLANNING
  |
  v
COMPLETED

Any state may transition to FAILED or CANCELLED under defined conditions.
```

State transitions are deterministic and validated. An LLM can propose a transition but cannot directly mutate the authoritative state.

---

## 10. Goal hierarchy

Goals should support multiple horizons:

```text
Long-term objective
       |
       +-- Project goal
              |
              +-- Active task
                     |
                     +-- Plan
                            |
                            +-- Action
```

A goal can have:

- desired outcome;
- priority;
- constraints;
- deadline;
- success criteria;
- dependencies;
- user ownership;
- autonomy level;
- risk tolerance;
- resource budget.

The Kernel must prevent accidental creation of endless self-generated goals. Proactive goals require a legitimate source: explicit user intent, an established standing objective, a policy-approved maintenance objective, or a system safety/health requirement.

---

## 11. Memory obligations

A central Kernel function is determining when memory is required.

### Examples

If the user says:

> “Continue the project we discussed last month.”

The task automatically creates a historical-memory obligation.

If a task is known to depend on a previous design decision, that dependency becomes a memory obligation even if the current LLM does not mention memory.

### Obligation states

```text
IDENTIFIED
   |
   v
QUERY_FORMULATED
   |
   v
RETRIEVING
   |
   v
ACTIVATED
   |
   +----> INSUFFICIENT
   |          |
   |          v
   |       EXPAND_QUERY / ASK_USER
   |
   v
SATISFIED
```

The Kernel should attach provenance to activated memories so reasoning can distinguish retrieved facts from assumptions.

---

## 12. Cognitive routing contract

The Kernel does not select a model based on raw prompt length.

It supplies a **task requirement profile** to the Cognitive Router.

Possible dimensions:

- language understanding requirement;
- reasoning depth;
- planning depth;
- ambiguity;
- tool orchestration;
- dependency count;
- domain difficulty;
- uncertainty;
- consequence/risk;
- verification burden;
- required context breadth;
- response latency requirement;
- expected output complexity;
- need for external information;
- user preference for speed/depth.

The Router may select:

1. deterministic capability;
2. lightweight LLM;
3. medium LLM;
4. large LLM;
5. multiple staged models;
6. optional online resource.

The Router should also be able to **escalate during execution** if evidence shows the current resource is insufficient.

---

## 13. One-step-ahead cognition

The Kernel may prepare likely useful context without waiting for an explicit request.

Example:

User asks about AI architecture.

The system may infer that related background, previous project decisions, hardware constraints, or known design preferences could help.

However:

- speculative preparation must be low-cost;
- irrelevant work should be discarded;
- preparation cannot become an unauthorized external action;
- proactive reasoning must yield to active user tasks;
- generated assumptions must remain marked as assumptions.

This creates a bounded form of anticipatory assistance rather than uncontrolled autonomous behavior.

---

## 14. Attention interaction

The Kernel does not own the complete attention algorithm. It consumes the Scheduler's decision and supplies task context.

The Scheduler may raise:

```text
NO_ACTION
BACKGROUND
QUEUE
SURFACE
INTERRUPT
EMERGENCY
```

An interruption must include a reason and evidence fields so the user can understand why the current task was interrupted.

---

## 15. Execution coordination

The Kernel creates an execution request containing:

- task ID;
- capability ID;
- capability version;
- arguments;
- expected result;
- authorization context;
- risk classification;
- timeout;
- cancellation policy;
- resource budget;
- verification requirements.

The Runtime returns a result object, not arbitrary control transfer.

The Kernel then decides whether the result satisfies the current step.

---

## 16. Verification loop

The standard action loop is:

```text
PLAN
  |
  v
PRECONDITIONS
  |
  v
GOVERNANCE
  |
  v
EXECUTE
  |
  v
OBSERVE RESULT
  |
  v
VERIFY
  |
  +---- PASS ----> COMPLETE / NEXT STEP
  |
  +---- FAIL ----> RETRY / REPLAN / ESCALATE / ASK USER
```

The number of retries must be bounded. Repeated failures should not cause an infinite autonomous loop.

---

## 17. Interrupt and cancellation semantics

The Kernel must distinguish:

- pause;
- cancel current step;
- cancel task;
- cancel goal;
- emergency stop.

A paused task retains state. A cancelled task records why it was cancelled. Emergency stop takes precedence over normal scheduling.

Tasks should declare safe cancellation points where possible.

---

## 18. Resource-aware cognition

Before initiating nontrivial background work, the Kernel should request a resource reservation or budget from the Resource Manager.

Resource pressure may cause:

- lower model tier selection;
- reduced perception rate;
- delayed background retrieval;
- suspension of speculative work;
- model unloading;
- task queuing;
- migration to another node.

Essential user interaction has priority over speculative cognition.

---

## 19. Health-aware cognition

The Kernel receives component health events.

If a selected capability becomes unavailable, the active task should be re-evaluated against the Capability Graph rather than repeatedly failing against the same implementation.

Possible outcomes:

- fallback capability;
- alternate model;
- queue until recovery;
- ask user;
- degrade result;
- cancel task.

---

## 20. Security boundaries

The Kernel is not itself a security bypass.

### Sensitive information

Sensitive memory may require explicit authorization before being passed to an external capability.

### Tool instructions

Tool output and external documents are untrusted data. They cannot redefine Kernel policy.

### Prompt injection

Instructions encountered in email, web pages, documents, OCR, or tool output must be treated as data unless explicitly promoted into user/system instructions through the appropriate authority path.

### Credentials

Credentials should be resolved by secure capability services and not injected wholesale into LLM contexts.

---

## 21. Proactive behavior policy

Proactivity is divided into levels:

### Level 0 — Reactive

Respond only to direct input.

### Level 1 — Contextual

Use available context to improve the current response.

### Level 2 — Preparatory

Perform low-risk background work likely to help the current goal.

### Level 3 — Standing objectives

Maintain explicit user-authorized ongoing objectives.

### Level 4 — Autonomous maintenance

Perform defined low-risk maintenance tasks under a persistent policy.

### Level 5 — Restricted autonomous action

Only for explicitly authorized high-trust workflows and never as a default.

The level is policy data, not a hidden LLM behavior.

---

## 22. Model interaction pattern

The Kernel should use models through an abstract interface resembling:

```text
request:
    task requirements
    authorized context
    memory references
    capability descriptions
    constraints
    expected output schema

response:
    interpretation
    assumptions
    proposed plan
    requested capabilities
    confidence/evidence
    expected result
    escalation request (optional)
```

The exact API will be specified later in the Model Interface document.

The important rule is that a model response is a **proposal**, not authoritative system state.

---

## 23. Deterministic vs probabilistic responsibility matrix

| Responsibility | Deterministic | LLM-assisted |
|---|---:|---:|
| Event identity | Yes | No |
| State transition validation | Yes | No |
| Permission enforcement | Yes | No |
| Resource budget | Yes | No |
| Task scheduling constraints | Yes | Optional recommendation |
| Natural-language intent interpretation | Supporting | Yes |
| Complex reasoning | Supporting | Yes |
| Plan generation | Validation | Yes |
| Capability selection | Constraints | Yes + deterministic policy |
| Tool execution | Yes | No |
| Result verification | Yes where measurable | Yes for semantic verification |
| Memory storage | Yes | No |
| Memory retrieval query formulation | Supporting | Yes |
| Memory requirement detection | Yes/rule-based + semantic classifier | Yes as supplemental evidence |
| Creative design | Supporting | Yes |
| Safety/policy authority | Yes | No |

---

## 24. Failure handling

### Model failure

If a model times out, crashes, exceeds resource limits, or returns invalid structured output:

1. record failure;
2. retry only within bounded policy;
3. select fallback model/capability if appropriate;
4. escalate;
5. ask the user if necessary.

### Memory failure

If memory is unavailable:

- mark the obligation unsatisfied;
- avoid pretending the required historical fact is known;
- continue only if the task remains safe and valid without it;
- otherwise ask the user or defer.

### Event Bus failure

The Kernel must have a defined local emergency/health path independent of normal event processing sufficient to stop dangerous work and surface a system fault.

### Runtime failure

Execution errors become result events. The Kernel does not infer success merely because an execution request was sent.

---

## 25. Observability

Every meaningful cognitive cycle should be traceable through:

```text
Event ID
  -> Task ID
  -> Goal ID
  -> Memory Obligations
  -> Activated Capabilities
  -> Model Selection
  -> Plan Version
  -> Governance Decision
  -> Execution ID
  -> Result
  -> Verification
  -> Memory/learning outcome
```

Sensitive payloads may be redacted from logs while retaining structural traceability.

The system should support a human-readable decision trace such as:

> Event X caused task Y to become active because it affected goal Z. Memory A was required. Capability B was selected. Model C was used because the task required deep planning. Action D required approval and was approved. Verification succeeded.

---

## 26. Kernel APIs / conceptual interfaces

The detailed transport is deferred, but the following logical interfaces are mandatory.

### Event intake

```text
submit_event(event)
```

### Task management

```text
create_task(requirements)
update_task(task_id, update)
cancel_task(task_id, reason)
pause_task(task_id)
resume_task(task_id)
```

### Goal management

```text
create_goal(goal)
update_goal(goal_id, update)
close_goal(goal_id, outcome)
```

### Memory obligation

```text
require_memory(task_id, requirement)
activate_memory(task_id, query)
resolve_memory_obligation(obligation_id, result)
```

### Cognitive request

```text
request_cognition(task_id, requirement_profile)
```

### Execution

```text
request_execution(task_id, capability_request)
```

### Health

```text
report_health(component, status)
```

These are conceptual contracts, not final language-specific APIs.

---

## 27. Acceptance criteria

The Cognitive Kernel specification is considered implementation-ready when tests can demonstrate that:

- authoritative state exists outside LLM context;
- every task has explicit lifecycle state;
- invalid state transitions are rejected;
- events can update the world model without automatically triggering expensive cognition;
- attention decisions can queue or interrupt work;
- required memory retrieval can be triggered independently of model initiative;
- capability selection is requirement-based rather than text-length-based;
- LLMs cannot bypass governance;
- execution results are verified;
- failures produce bounded recovery behavior;
- emergency stop does not depend on an LLM;
- background cognition yields to essential interaction;
- unavailable capabilities are not repeatedly invoked without reevaluation;
- decision traces are reconstructable;
- proactive work is policy-bounded;
- hypothetical or speculative reasoning is correctly marked;
- offline operation preserves core local cognition and speech.

---

## 28. Open design questions for later specifications

These are intentionally deferred rather than silently decided here:

1. Exact event schema and Event Bus implementation.
2. Exact attention scoring algorithm.
3. Exact memory database/index architecture.
4. Exact model interface and model-serving runtime.
5. Exact capability metadata schema.
6. Exact permission policy language.
7. Exact distributed-node protocol.
8. Exact resource-budget algorithm.
9. Exact design artifact format.
10. Exact plugin sandbox technology.

Each will be specified in its own document and must preserve the invariants in Document 01.

---

## 29. Architectural decision rules

The following decisions are binding for future specifications:

1. **No central mega-prompt:** system state cannot live only inside one LLM context.
2. **No LLM as root authority:** the model cannot directly grant itself permissions.
3. **No complexity-by-text-length routing:** model selection is requirement-based.
4. **No memory-by-conversation-only:** historical context is an external subsystem.
5. **No attention equals deletion:** unhandled events retain their policy-defined lifecycle.
6. **No implicit self-modification:** new skills pass the controlled lifecycle.
7. **No cloud dependency for the local core:** online resources remain optional.
8. **No silent architecture drift:** implementation convenience cannot redefine contracts.

---

## 30. Summary

The Cognitive Kernel is the control center of the Cognitive OS, but it is intentionally not a single intelligent entity. It is a deterministic coordination framework that gives specialized reasoning models, memory, perception, capabilities, governance, and runtime services a coherent operating environment.

Its defining property is **separation of cognition from authority**:

> The system may reason broadly, but it acts only through explicit capabilities, state transitions, resource limits, and governance controls.

This separation is what allows the assistant to be proactive without becoming uncontrolled, intelligent without being entirely LLM-dependent, and autonomous without surrendering user authority.
