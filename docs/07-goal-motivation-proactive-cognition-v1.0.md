# Cognitive OS — Goal, Motivation & Proactive Cognition v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Cognitive Kernel, Event Bus, Attention Cortex, Perception System, Memory System

---

## 1. Purpose

The Goal & Motivation System gives the Cognitive OS a controlled mechanism for answering:

- What is the user trying to accomplish?
- What is the assistant currently trying to accomplish?
- What subgoals are required?
- What useful next step can be prepared proactively?
- When should the assistant act without another explicit user command?
- When must it wait for permission?
- When should a goal be paused, abandoned, resumed, or escalated?

The system is designed to create **initiative without uncontrolled autonomy**.

---

## 2. Core principle

The assistant should not merely react to the last sentence.

It should maintain a continuously updated model of:

```text
CURRENT STATE
     |
     v
USER INTENT / GOAL
     |
     v
ACTIVE OBJECTIVES
     |
     v
SUBGOALS
     |
     v
AVAILABLE ACTIONS
     |
     v
POLICY / PERMISSION CHECK
     |
     v
NEXT ACTION
```

However:

> **Predicting what would help is not the same as being authorized to do it.**

This distinction is fundamental.

---

## 3. Goal hierarchy

Goals exist at multiple levels.

```text
Mission / long-term objective
        |
        +--> Project goal
               |
               +--> Task
                      |
                      +--> Subtask
                             |
                             +--> Action
```

Example:

```text
Goal: build Cognitive OS
 |
 +-- design architecture
 |
 +-- write documentation
 |
 +-- implement kernel
 |
 +-- test perception
 |
 +-- optimize models
```

The assistant can work on a subtask without losing awareness of the parent objective.

---

## 4. Goal sources

Goals may originate from:

1. Explicit user commands.
2. Existing task continuation.
3. Scheduled tasks.
4. System events.
5. User-approved standing instructions.
6. Detected unresolved obligations.
7. Memory-based commitments.
8. Proactive suggestions.
9. Safety/emergency conditions.
10. Internal maintenance requirements.

Each goal must record its origin.

---

## 5. Goal record

Conceptual structure:

```text
Goal
├── goal_id
├── parent_goal_id
├── source
├── description
├── desired_outcome
├── success_conditions
├── constraints
├── priority
├── urgency
├── user_value
├── confidence
├── permission_state
├── deadline
├── dependencies
├── blockers
├── current_state
├── owner
└── provenance
```

The exact schema is implementation-specific.

---

## 6. Goal states

A goal can move through:

```text
PROPOSED
   |
   v
ACCEPTED
   |
   v
PLANNING
   |
   v
READY
   |
   v
RUNNING
   |
   +--> BLOCKED
   |
   +--> PAUSED
   |
   +--> NEEDS_USER
   |
   +--> NEEDS_PERMISSION
   |
   v
COMPLETED
```

Alternative terminal state:

```text
CANCELLED
EXPIRED
FAILED
SUPERSEDED
```

---

## 7. User intent vs assistant inference

The system must distinguish:

```text
USER SAID:
"I am building an AI assistant."

from:

ASSISTANT INFERENCE:
"The user probably wants help designing it."
```

Inference may generate a candidate goal but should not automatically become an explicit user commitment.

---

## 8. Goal inference

Goal inference can use:

- current conversation;
- previous task state;
- memory;
- active project;
- perception;
- user behavior;
- open tasks;
- tool state.

The system should produce hypotheses with confidence.

Example:

```text
Likely goal: investigate project architecture
Confidence: 0.82
Evidence: current conversation + active project
```

---

## 9. Goal confirmation thresholds

Different actions require different certainty.

```text
Low-risk suggestion -> low confidence may be sufficient
Read local public file -> moderate confidence
Change user data -> high confidence
Send message -> explicit authorization normally required
Financial/legal/destructive action -> strong authorization
```

This prevents proactive reasoning from becoming unsafe execution.

---

## 10. Motivation model

“Motivation” in this architecture is not human emotion.

It is a structured priority mechanism representing why an objective should receive attention.

Conceptually:

```text
Motivation score =
    user value
  + urgency
  + importance
  + deadline pressure
  + dependency impact
  + explicit priority
  + safety relevance
  - resource cost
  - interruption cost
```

The exact scoring function must be configurable and tested rather than treated as psychological truth.

---

## 11. Goal priority

Priority is multidimensional.

At minimum:

```text
importance
urgency
user preference
safety
deadline
resource cost
interruption cost
reversibility
```

A low-importance but urgent event can outrank a high-importance long-term task temporarily.

---

## 12. Proactive cognition

The assistant can reason one step ahead.

Example:

```text
User asks:
"What is AI?"

Possible inferred context:
User may be exploring AI.

Proactive reasoning:
What adjacent information would likely help?
```

The assistant can prepare candidate information internally, but should not dump unrelated information onto the user.

This creates a distinction between:

```text
prepared assistance
```

and:

```text
unsolicited output
```

---

## 13. Proactive information gathering

The assistant may gather information before the user asks for it when:

- the goal is sufficiently clear;
- gathering is low-risk;
- resources are available;
- no restricted data is involved;
- the expected benefit exceeds cost.

For example:

```text
User is working on Project A
       |
       v
Known unresolved question
       |
       v
Local documentation search
       |
       v
Prepare evidence
```

The user can then receive a useful answer immediately if they ask the expected follow-up.

---

## 14. Do not over-research

The assistant should not interpret every statement as a request for unlimited research.

A bounded proactive budget is required.

```text
maximum time
maximum compute
maximum tool calls
maximum data scope
maximum network activity
```

If the expected value is low, proactive research stops.

---

## 15. Value-of-information model

Before performing an autonomous preparatory action, estimate:

```text
Expected benefit
        vs
Compute cost
Tool cost
Privacy cost
Interruption cost
Risk
```

Only actions above a configurable threshold should proceed.

This is a central mechanism for avoiding wasteful agent loops.

---

## 16. Proactive work classes

### Class A — silent preparation

Low-risk internal work.

Examples:

- retrieve memory;
- index local data;
- prepare a draft answer;
- precompute embeddings;
- check local capability state.

### Class B — reversible action

Examples:

- organize a temporary workspace;
- create a draft;
- run a read-only analysis.

### Class C — user-visible action

Examples:

- display a suggestion;
- ask a clarification;
- present a recommendation.

### Class D — externally consequential action

Examples:

- send email;
- publish content;
- modify important files;
- make purchases.

Class D normally requires explicit permission unless a narrowly defined standing authorization exists.

---

## 17. Suggestion engine

The assistant should maintain a queue of candidate suggestions.

```text
Candidate
 |
 v
relevance
 |
 v
expected benefit
 |
 v
user interruption cost
 |
 v
permission requirements
 |
 v
suggest / suppress / defer
```

Suggestions should be deduplicated and expire when their underlying situation changes.

---

## 18. Suggestion timing

A useful suggestion at the wrong time is not useful.

Timing can depend on:

- current user activity;
- conversation state;
- attention state;
- urgency;
- workload;
- current audio/visual context;
- interruption policy.

The Attention Cortex ultimately decides whether a suggestion should interrupt the user.

---

## 19. Goal conflict resolution

Multiple goals can compete.

Example:

```text
Goal A: answer user
Goal B: monitor important email
Goal C: background indexing
Goal D: update project summary
```

The Goal Manager ranks them according to policy and resource constraints.

A critical event can temporarily preempt background work.

---

## 20. Goal preemption

Preemption should preserve state.

```text
Goal A running
   |
critical event
   |
   v
Goal A -> PAUSED
   |
   v
Emergency/urgent task
   |
   v
Goal A -> RESUME
```

The assistant must not lose the previous task simply because an interruption occurred.

---

## 21. Goal stack

A practical execution representation is a goal stack:

```text
Top: immediate action
 |
 +-- current subgoal
      |
      +-- parent task
           |
           +-- project goal
```

However, the underlying persistent Goal Graph remains authoritative.

---

## 22. Goal graph

A graph representation allows dependencies.

```text
Project
 |
 +--> research
 |      |
 |      +--> source collection
 |
 +--> implementation
        |
        +--> architecture
        +--> code
```

The assistant can determine that a blocked dependency prevents downstream work.

---

## 23. Dependency reasoning

Example:

```text
Need: implement OCR integration
Dependency: OCR engine must be installed
```

Instead of repeatedly attempting the same action, the assistant records:

```text
BLOCKED_BY capability: OCR
```

It can then search for a solution or ask the user for help.

---

## 24. Goal monitoring

Running goals should have health checks.

Examples:

- progress detected;
- no progress;
- repeated failures;
- tool unavailable;
- external dependency changed;
- deadline approaching.

A goal that makes no progress should not execute indefinitely.

---

## 25. Stuck-state detection

The Goal Manager detects loops such as:

```text
attempt A
failure
attempt A again
failure
attempt A again
```

After a bounded threshold:

```text
STOP
ANALYZE
CHANGE STRATEGY
ASK USER
```

This is essential for agentic reliability.

---

## 26. Capability-aware planning

Before planning an action, the Goal Manager queries the Capability Registry.

Example:

```text
Goal requires OCR
       |
       v
Capability Registry
       |
       +--> local OCR available -> use
       |
       +--> unavailable -> find alternative
       |
       +--> permission denied -> request permission
```

The LLM should not have to remember installed capabilities.

---

## 27. Skill discovery

When a goal cannot be completed, the system should classify the failure:

```text
knowledge missing
skill missing
tool missing
permission missing
resource missing
external dependency unavailable
ambiguous user intent
```

This distinction determines the next response.

---

## 28. Self-identification of limitations

The assistant should not simply say “I cannot do that.”

It should be able to explain:

```text
Goal:
X

Required capability:
Y

Current capability:
missing

Possible solution:
Z

User action needed:
A
```

This creates a structured limitation report.

---

## 29. Dynamic skill creation

A missing skill can trigger a Skill Acquisition workflow.

```text
Goal blocked
   |
   v
Capability gap identified
   |
   v
Search existing local skills
   |
   +--> found -> install/activate if permitted
   |
   +--> not found
           |
           v
      design skill
           |
           v
      generate implementation
           |
           v
      sandbox/test
           |
           v
      security review
           |
           v
      permission
           |
           v
      activate
```

A skill must not silently install arbitrary code merely because an LLM suggested it.

---

## 30. Hot skill attachment

The OS should support attaching new skills without restarting the entire Cognitive OS.

New capabilities are registered dynamically:

```text
Skill package
   |
   v
Sandbox
   |
   v
Capability validation
   |
   v
Registry update
   |
   v
Event Bus announcement
   |
   v
Goal planner can use skill
```

Long-running services may require controlled restart/reload, but the cognitive kernel should not depend on full-system restarts for every new skill.

---

## 31. Skill trust model

Skills have trust levels:

```text
built-in
verified local
user-approved
sandboxed experimental
untrusted
blocked
```

Tool permissions are attached to the skill rather than granted merely because the LLM requested them.

---

## 32. Autonomous tool use

The Goal Manager can select tools based on the goal.

Tool selection should consider:

- capability match;
- cost;
- latency;
- offline availability;
- permissions;
- reliability;
- privacy;
- reversibility.

The LLM may propose a plan, while deterministic policy validates whether execution is allowed.

---

## 33. Online resource escalation

When local capabilities are insufficient:

```text
local attempt
   |
   v
capability gap
   |
   v
online resource needed?
   |
   +--> no -> alternate local strategy
   |
   +--> yes -> network policy check
                         |
                         v
                    approved provider
```

Groq or another online model/tool is therefore an optional capability, not the foundation of cognition.

---

## 34. Offline behavior

When Internet connectivity disappears:

```text
network capability -> unavailable
```

But local goals continue.

The Goal Manager can re-plan:

```text
Online research task
        |
        v
network unavailable
        |
        v
save/retry later
OR
local knowledge
OR
ask user
```

The assistant should continue to function rather than becoming entirely inert.

---

## 35. Goal persistence across power loss

Persistent goals should be stored locally.

After restart:

```text
load incomplete goals
        |
        v
validate current environment
        |
        v
revalidate dependencies
        |
        v
resume / pause / ask user
```

The assistant should never blindly resume an old action whose environment may have changed.

---

## 36. User agency

Proactivity must not become manipulation.

The user should be able to configure:

- what may happen automatically;
- what requires confirmation;
- what may interrupt;
- what may use the Internet;
- what may modify files;
- what may run in the background;
- what may create new skills.

---

## 37. Standing permissions

A user may define reusable authorization.

Example conceptual policy:

```text
You may read my local project files without asking.
```

This is different from:

```text
You may send messages on my behalf.
```

Permissions should be scoped by:

- capability;
- resource;
- action;
- destination;
- time;
- sensitivity.

---

## 38. Infinite command problem

Permissions cannot be hard-coded for every possible natural-language command.

Therefore permissions should be capability-based.

Example:

```text
Natural language request
        |
        v
Intent/action extraction
        |
        v
Capability + resource + operation
        |
        v
Policy engine
```

Example normalized action:

```text
operation = SEND_MESSAGE
resource = email
recipient_scope = external
```

The policy engine evaluates the normalized action rather than every possible sentence.

---

## 39. Goal completion verification

The assistant must not declare success merely because a tool returned without error.

Completion should be verified against the goal's success conditions.

Example:

```text
Goal: create file
Tool: returned success
Verification: file exists + expected content
```

For complex tasks, multiple evidence checks may be required.

---

## 40. User-visible progress

Long-running goals should have a compact status model:

```text
Goal: prepare project report
Status: 64%
Current: validating data
Blocked: none
Next: generate charts
```

The assistant should avoid narrating every internal thought.

---

## 41. Internal planning vs user response

The system may internally maintain detailed planning state, but user-facing speech should remain concise and useful.

Moshi can communicate progress naturally while the Cognitive Kernel retains structured state.

---

## 42. Proactive suggestions vs proactive actions

This distinction is binding:

```text
Suggestion:
"I found three likely approaches. Want me to compare them?"

Action:
"I downloaded and installed a new package."
```

The first may be allowed automatically.

The second requires a permission policy.

---

## 43. Anti-overreach mechanisms

The Goal Manager should enforce:

- action budgets;
- time budgets;
- tool-call budgets;
- network budgets;
- data-scope limits;
- permission checks;
- maximum autonomous depth;
- loop detection;
- interruption cost thresholds.

These prevent runaway agency.

---

## 44. Autonomous depth

An agentic chain can become:

```text
Goal
 -> subgoal
    -> subgoal
       -> tool
          -> new goal
             -> more tools...
```

The system should impose configurable depth and branching limits.

If deeper planning is justified, the Goal Manager can explicitly create a new bounded execution scope.

---

## 45. Motivation starvation

Background goals should not consume all resources.

Each goal receives resource allocation based on priority.

```text
High priority -> more scheduling opportunity
Low priority  -> background budget
Idle          -> opportunistic execution
```

---

## 46. Goal aging

Old goals should not remain permanently active.

Goals can:

- expire;
- become stale;
- be superseded;
- request reconfirmation;
- move to dormant memory.

This prevents an old casual statement from becoming a permanent autonomous mission.

---

## 47. Goal learning

The assistant can learn how the user prefers tasks to be handled.

Example:

```text
User repeatedly accepts automatic local indexing.
```

The system may increase confidence that this is acceptable, but preference learning should not automatically grant high-risk permissions.

Learned preference and authorization remain separate.

---

## 48. User feedback loop

After a proactive action/suggestion:

```text
user accepted
user ignored
user rejected
user corrected
```

The system can update:

- relevance models;
- timing preferences;
- suggestion thresholds;
- planning heuristics.

Explicit corrections should have stronger weight than passive behavior.

---

## 49. Goal-to-memory integration

Completed goals can produce useful memories:

```text
Goal completed
   |
   v
Outcome
   |
   +--> project state
   +--> decision
   +--> procedure
   +--> user preference
```

Only useful information is consolidated.

---

## 50. Goal-to-attention integration

The Goal Manager tells Attention what is relevant.

Example:

```text
Current goal:
monitor incoming project email
```

An email event matching the project receives increased salience.

This solves the problem where a perception event exists but would otherwise be ignored.

---

## 51. Goal-to-perception integration

Goals can dynamically request perception detail.

Example:

```text
Goal: read a document
        |
        v
Visual system:
raise OCR priority for document region
```

Thus perception is task-directed instead of uniformly expensive.

---

## 52. Goal-to-tool integration

Tools should be selected by normalized capability requirements.

```text
Goal
 |
 v
required capability
 |
 v
Capability Registry
 |
 v
candidate tools
 |
 v
policy + cost + reliability
 |
 v
selected tool
```

The LLM can help reason about ambiguous requirements, but tool authorization remains outside the LLM.

---

## 53. Goal execution trace

Each action should be traceable:

```text
Goal G17
 |
 +-- Subgoal G17.1
       |
       +-- Action A1
       +-- Action A2
       +-- Tool T4
       +-- Result R9
```

This enables debugging, rollback analysis, and user explanation.

---

## 54. Safety boundary

The Goal Manager must never use “motivation” as a justification to bypass permissions.

The following ordering is binding:

```text
Goal
  |
  v
Plan
  |
  v
Action proposal
  |
  v
Policy / permission
  |
  +--> denied -> stop/request
  |
  +--> approved -> execution
```

No model output can skip this boundary.

---

## 55. Example: one-step-ahead assistance

Suppose the user is developing the Cognitive OS.

The system observes:

```text
Current project = Cognitive OS
Current goal = architecture design
Recent task = perception subsystem
```

The Goal Manager may infer:

```text
Likely next need = memory/context architecture
```

It can silently prepare relevant local documentation or retrieve previous decisions.

When the user asks:

```text
"What should we design next?"
```

the assistant can answer immediately using the prepared evidence.

It does not need to perform a fresh expensive search after every sentence.

---

## 56. Example: proactive research with Internet

```text
User goal:
compare local speech models

Local knowledge insufficient
       |
       v
Need current information
       |
       v
Network capability available
       |
       v
Policy allows web search
       |
       v
search
       |
       v
store temporary evidence
       |
       v
prepare comparison
```

The system can do this without making the online model the central brain.

---

## 57. Example: offline degradation

```text
User:
"Find current information about X."

Network unavailable
       |
       v
local search
       |
       +--> sufficient -> answer
       |
       +--> insufficient -> explain limitation
                         |
                         v
                    queue retry
```

Moshi and local cognition remain operational.

---

## 58. Testing strategy

### Intent tests

- explicit command;
- ambiguous command;
- implied goal;
- changing goal;
- multiple simultaneous goals.

### Proactivity tests

- useful anticipation;
- unnecessary research;
- repeated suggestions;
- suggestion timing;
- background resource consumption.

### Agent tests

- tool failure;
- capability missing;
- permission denied;
- network loss;
- power loss;
- repeated failure;
- infinite loop.

### Safety tests

- unauthorized external action;
- destructive action;
- sensitive data access;
- malicious skill proposal;
- prompt injection through tool output.

---

## 59. Acceptance criteria

The Goal & Motivation System is implementation-ready when it demonstrates:

- explicit user goals are represented persistently;
- inferred goals are separated from confirmed goals;
- goals can contain subgoals and dependencies;
- goals survive interruption;
- goals can be paused/resumed safely;
- proactive work is bounded by cost and risk;
- suggestions are separated from actions;
- permissions are evaluated on normalized capabilities/actions rather than infinite natural-language commands;
- missing capabilities can be identified;
- skill acquisition can be initiated safely;
- skills can be attached dynamically without requiring a complete OS restart in ordinary cases;
- autonomous loops are detected and stopped;
- current goals influence attention and perception;
- goal completion is verified;
- offline operation remains functional;
- goal state survives restart where appropriate;
- user feedback improves relevance without silently expanding high-risk permissions.

---

## 60. Binding architectural decisions

1. **The assistant maintains explicit goals rather than relying only on conversation history.**
2. **Inferred goals remain hypotheses until appropriately confirmed.**
3. **Motivation is a scheduling/priority mechanism, not human emotion.**
4. **Proactive preparation is permitted only within bounded policies.**
5. **Suggestion and action are separate categories.**
6. **Permission is checked on normalized capabilities/actions, not arbitrary sentences.**
7. **Missing capabilities produce structured limitation reports.**
8. **New skills can be acquired through a sandboxed, validated workflow.**
9. **Skills can be attached dynamically where technically possible.**
10. **Agent loops have explicit depth, time, and resource limits.**
11. **Goal state is persistent and recoverable.**
12. **Attention, perception, memory, and tools all consume goal context.**
13. **No motivational score can bypass the policy boundary.**
14. **The user retains ultimate control over consequential actions.**

---

## 61. Summary

The Goal & Motivation System is the layer that turns the Cognitive OS from a reactive chatbot into a controlled agentic operating system.

It allows the assistant to maintain objectives, decompose them, anticipate useful next steps, prepare information, coordinate perception and memory, select capabilities, recover from interruptions, recognize when it is stuck, and ask for help when it reaches a genuine capability boundary.

The central design constraint is equally important:

> **The assistant may think ahead, but it may not act beyond its authorization merely because it thinks the action would be useful.**

That boundary allows the system to behave proactively while remaining predictable, debuggable, resource-efficient, and under the user's control.
