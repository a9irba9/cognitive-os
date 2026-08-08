# Cognitive OS — Execution Coordination & Real-Time Action System v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Execution Coordination layer is the Cognitive OS equivalent of a cerebellar coordination system. It converts approved plans into coordinated, interruptible, observable actions without forcing the Brain to micromanage timing or low-level execution.

The Brain decides **what should happen and why**. The Execution System decides **how to coordinate the approved work safely and efficiently**.

```text
Brain
  |
  v
Intent / Plan
  |
  v
Policy + Capability Validation
  |
  v
Execution Coordinator
  |
  +--> Tool execution
  +--> TTS / Moshi
  +--> UI/device actions
  +--> background jobs
  +--> timers
  |
  v
Result / telemetry
  |
  v
Brain
```

## 2. Core separation

The architecture must keep these responsibilities separate:

- Brain: reasoning, planning, interpretation, goal selection.
- Policy: authorization and safety.
- Capability system: finding the appropriate tool/skill.
- Resource Manager: CPU/GPU/RAM scheduling.
- Execution Coordinator: sequencing, concurrency, cancellation, retries, timing.
- Device/tool adapters: actual external operations.
- Moshi: local voice interaction/mouth path.

The Brain must not directly control hardware or arbitrary processes.

## 3. Execution object

Every action should become an explicit execution object containing conceptually:

```text
execution_id
parent_goal_id
requesting_agent
capability_id
action
arguments
priority
authorization state
resource requirements
expected outputs
cancellation policy
time constraints
retry policy
privacy class
created_at
```

This gives every action an identity and lifecycle.

## 4. Execution lifecycle

```text
PROPOSED
  -> VALIDATING
  -> AUTHORIZED
  -> QUEUED
  -> RUNNING
  -> PAUSED / WAITING
  -> COMPLETED
  -> FAILED
  -> CANCELLED
  -> ROLLED_BACK / COMPENSATED
```

Only valid state transitions are allowed.

## 5. Plan versus execution

A plan may contain several actions:

```text
Plan
 |
 +--> search
 +--> analyze
 +--> write
 +--> speak
```

The coordinator converts the plan into a dependency graph rather than executing blindly in textual order.

## 6. Dependency graph

```text
A: retrieve data
       |
       v
B: analyze data
   /       \
  v         v
C: write   D: notify
```

Independent branches can run concurrently when policy and resources allow.

## 7. Sequential execution

Actions with dependencies remain sequential.

Example:

```text
download -> parse -> analyze -> report
```

The coordinator waits for the required predecessor rather than relying on the Brain to remember timing.

## 8. Parallel execution

Independent actions may run in parallel.

Example:

```text
retrieve email     retrieve calendar
       |                  |
       +--------+---------+
                v
             summarize
```

This reduces latency.

## 9. Resource-aware concurrency

Parallelism is bounded by available resources.

```text
GPU-heavy task running
      |
new GPU-heavy task
      |
queue / defer / CPU fallback
```

The Resource Manager remains authoritative over CPU, GPU, RAM, VRAM and process budgets.

## 10. Priority classes

Execution jobs should have priorities such as:

```text
CRITICAL
INTERACTIVE
ACTIVE_GOAL
BACKGROUND
MAINTENANCE
SPECULATIVE
```

Priority affects scheduling, but safety and authorization always take precedence over convenience.

## 11. Real-time interaction

Interactive operations require low-latency paths.

Examples:

- speech recognition;
- response generation;
- Moshi voice output;
- interruption detection;
- user cancellation.

Long-running jobs must not block these paths.

## 12. Moshi as the mouth

Moshi remains a specialized local speech/voice subsystem rather than the Brain.

Conceptually:

```text
Brain -> speech intent/text -> Voice Coordinator -> Moshi
```

Moshi should handle real-time vocal interaction while the Brain remains responsible for semantic intent and decisions.

## 13. Speech output queue

Speech should be represented as cancellable output jobs:

```text
speech_job_id
text / semantic speech payload
priority
emotion/style metadata
interruptibility
source
```

This allows the assistant to stop speaking when a higher-priority event arrives.

## 14. Speaking interruption

Example:

```text
Assistant speaking
       |
critical event
       |
       v
stop / duck speech
       |
       v
handle event
       |
       v
resume or replace speech
```

The user should not have to wait for a long response to finish before the assistant can react.

## 15. Speech chunking

Long responses should be spoken incrementally rather than waiting for the entire answer.

```text
Brain generates segment 1 -> speak
Brain generates segment 2 -> queue
Brain generates segment 3 -> queue
```

This reduces perceived latency.

## 16. Backpressure

If speech generation is faster than playback, the coordinator must prevent unbounded buffering.

It may:

- pause generation;
- discard obsolete low-priority speech;
- summarize queued material;
- replace queued output with a newer response.

## 17. Voice ownership

Only one primary voice output should normally control the user-facing channel at a time.

Background jobs cannot unexpectedly speak over an active interaction unless the event is authorized to interrupt.

## 18. Tool execution gateway

All tool calls pass through an execution gateway.

```text
Brain
  |
  v
Capability Resolver
  |
  v
Policy
  |
  v
Execution Gateway
  |
  v
Tool Adapter
```

This prevents direct arbitrary execution from the Brain.

## 19. Tool timeout

Every external operation should have a timeout appropriate to its class.

A stalled tool must not freeze the entire assistant.

## 20. Cancellation

Cancellation is a first-class capability.

Sources can include:

- user cancellation;
- higher-priority event;
- goal cancellation;
- resource pressure;
- policy revocation;
- timeout;
- system shutdown.

## 21. Cooperative cancellation

Tools should support cancellation where technically possible.

If a tool cannot be safely cancelled, the coordinator should isolate it and stop waiting for it where possible.

## 22. Preemption

A higher-priority job may preempt a lower-priority job when the underlying capability supports it.

Example:

```text
background indexing
       |
critical interactive task
       |
       v
pause indexing
       |
       v
run interactive task
       |
       v
resume indexing
```

## 23. Graceful degradation

If a preferred tool fails:

```text
preferred capability
       |
       X
       v
fallback capability
```

The Capability System determines whether a fallback exists.

## 24. Offline degradation

Internet-dependent actions should fail independently without disabling local operation.

For example:

```text
online search unavailable
       |
       v
local Brain + local TTS continue
```

The assistant should explain the unavailable capability rather than becoming silent.

## 25. Retry policy

Retries must be deliberate, not automatic for every failure.

Retry is appropriate for transient failures such as:

- temporary network errors;
- rate-limit responses where retry is allowed;
- recoverable service failures.

Do not blindly retry permanent errors.

## 26. Exponential backoff

Repeated transient failures should use bounded backoff.

This prevents retry storms and resource waste.

## 27. Idempotency

Actions that can be repeated safely should be marked idempotent.

Actions with side effects should carry stronger execution semantics.

Example distinction:

```text
read file -> generally repeatable
send payment -> not safely repeatable
```

The coordinator must know the action's side-effect class before retrying.

## 28. Transaction-like execution

For multi-step operations, the system should track completed side effects.

If later steps fail, it can attempt compensation where available.

```text
A done
B done
C failed
 |
 v
compensation for A/B where supported
```

Not every action is reversible; the system must represent that explicitly.

## 29. Dry-run mode

Capabilities that support it should expose a dry-run mode.

This allows the Brain to inspect the expected effects before committing an operation.

## 30. Preview-before-action

High-impact operations can use:

```text
plan -> preview -> confirmation -> execute
```

The Policy layer determines when confirmation is required.

## 31. Dynamic permission evaluation

Permissions must not be a giant hard-coded command list.

The Policy system evaluates structured attributes such as:

```text
actor
capability
resource
requested effect
risk
context
ownership
user authorization
```

The Execution Coordinator enforces the resulting decision.

## 32. Execution context

Every action executes inside a context containing:

```text
goal
user/session
permissions
resource budget
network state
privacy mode
deadline
cancellation token
```

This context follows the execution without requiring the Brain to restate it repeatedly.

## 33. Context propagation

Child actions inherit only permitted context.

Sensitive or privileged context should not automatically propagate to unrelated tools.

## 34. Parallel tool calls

The Brain may request several independent operations.

The coordinator can schedule them concurrently and return structured results.

## 35. Result aggregation

Results should be normalized before returning to the Brain.

```text
tool A result
   +
tool B result
   +
tool C result
   |
   v
execution result bundle
```

The Brain receives meaningful status, data references and errors instead of raw process details.

## 36. Streaming results

Long-running operations should be able to stream progress.

```text
started
 -> 20%
 -> 50%
 -> partial result
 -> completed
```

The Brain can decide whether to communicate progress to the user.

## 37. Progress versus chatter

Internal execution telemetry should not automatically become user-facing speech.

The Brain decides when progress is useful, while critical status can be surfaced automatically by policy.

## 38. Execution observability

Each execution should emit telemetry such as:

```text
queued_at
started_at
completed_at
latency
resource usage
result status
retry count
failure reason
child executions
```

This is essential for debugging and optimization.

## 39. Action provenance

The system should know:

```text
why was this action executed?
which goal caused it?
which Brain decision proposed it?
which policy allowed it?
which capability executed it?
```

This creates an auditable chain.

## 40. Action provenance is not hidden reasoning

The system should store structured decision metadata and justification summaries, not require storing private chain-of-thought.

Useful provenance is:

```text
goal_id
plan_id
capability
policy decision
execution result
```

## 41. Failure isolation

A failing tool should not crash the Brain.

Recommended boundary:

```text
Brain process
     |
Execution service
     |
Tool sandbox/process
```

The exact isolation mechanism depends on the capability's risk.

## 42. Sandboxing

Generated or third-party skills should receive restricted environments.

Possible restrictions include:

- filesystem scope;
- network scope;
- process scope;
- CPU limit;
- memory limit;
- execution time;
- secret access.

## 43. Dynamic skill hot-loading

When a new skill is generated or installed:

```text
candidate skill
 -> validate
 -> sandbox test
 -> compatibility check
 -> register
 -> canary
 -> activate
```

The entire Cognitive OS should not need to restart.

## 44. Hot unloading

A skill should also be removable from active scheduling without restarting the OS.

Running executions receive an appropriate drain/cancel policy.

## 45. Execution leases

Long-running actions can receive leases:

```text
lease granted
   |
   v
execution active
   |
   v
renew / complete / expire
```

Expired leases prevent abandoned work from running indefinitely.

## 46. Deadman protection

Certain high-risk operations can require continuous authorization state.

If the authorization context disappears, execution stops or enters a safe state.

## 47. Real-time event coordination

The coordinator listens to the Event Bus.

A new event can:

- wake the Brain;
- cancel an obsolete action;
- reprioritize a queue;
- interrupt speech;
- pause a background task;
- trigger a safety response.

## 48. Event/action race handling

Events can arrive while an action is executing.

The coordinator must resolve races deterministically.

Example:

```text
send message requested
critical user cancellation arrives
```

The system checks the action's current state and cancellation semantics before proceeding.

## 49. Exactly-once is not assumed

External systems may not guarantee exactly-once effects.

The architecture should instead use:

- idempotency keys where supported;
- action state tracking;
- confirmation of external result;
- reconciliation after uncertain failures.

## 50. Uncertain execution result

If a network call times out after potentially completing an action:

```text
unknown outcome
```

must be a valid state.

The assistant should reconcile before retrying a potentially destructive action.

## 51. Human confirmation boundary

The Policy layer can require confirmation before execution.

```text
Brain proposes
  |
Policy says confirmation required
  |
Execution waits
  |
User confirms
  |
Execution continues
```

## 52. No confirmation deadlock

If confirmation is unavailable, the execution should move into a waiting state rather than repeatedly asking.

The Goal Manager can decide what to do with the blocked goal.

## 53. Background execution

The coordinator supports work that continues after the immediate conversation ends.

Examples:

- indexing;
- local maintenance;
- document processing;
- scheduled checks;
- long-running analysis.

## 54. Background work budget

Background tasks must have explicit budgets so they cannot consume all system resources.

This is particularly important on the user's 32 GB RAM / RTX 4070 Ti-class desktop.

## 55. Thermal and power awareness

The Resource Manager may reduce background execution during:

- thermal pressure;
- high GPU utilization;
- power-saving mode;
- user-requested performance mode.

## 56. User-interactive priority

When the user begins interacting, background work should normally yield resources when possible.

```text
background workload
       |
user interaction
       |
       v
resource priority shifts
```

## 57. TTS latency path

The speech path should be optimized separately from long reasoning.

```text
user input
  |
Brain begins reasoning
  |
first usable response segment
  |
Moshi begins speaking
  |
Brain continues deeper work
```

This creates a responsive conversational feel.

## 58. Speech correction

If later reasoning discovers that a queued statement is wrong, obsolete speech should be cancellable before playback.

Already spoken content cannot be retracted, so the system should minimize speculative speech.

## 59. Output arbitration

Multiple subsystems may request output:

```text
Brain response
background notification
critical alert
system message
```

An Output Arbiter determines which output owns the user-facing channel.

## 60. Output channels

The assistant should conceptually have separate channels:

```text
VOICE
TEXT
UI
SYSTEM_NOTIFICATION
DEVICE_ACTION
```

The Brain can select the appropriate channel through policy-aware execution.

## 61. Voice and text synchronization

If both text and voice are generated, they should share a response identity.

This allows:

- synchronized cancellation;
- consistent wording;
- transcript tracking;
- accessibility features.

## 62. Action batching

Repeated low-level operations should be batched when safe.

Example:

```text
write 100 small records
```

can become one controlled batch rather than 100 separate scheduling operations.

## 63. Debouncing

Repeated events should not create repeated actions unnecessarily.

Example:

```text
notification changed 10 times in 1 second
```

may result in one consolidated execution trigger.

## 64. Rate limiting

The Execution Coordinator should enforce local execution limits even when external services have no limits.

This prevents runaway agent loops.

## 65. Loop detection

Agentic systems can accidentally repeat:

```text
observe -> act -> observe -> act -> ...
```

The coordinator should detect excessive repetition and pause the execution graph for reassessment.

## 66. Goal-aware termination

Every autonomous execution should have a stopping condition.

Possible termination conditions:

- goal achieved;
- goal impossible;
- deadline reached;
- resource budget exhausted;
- user cancelled;
- policy revoked;
- repeated failure threshold reached.

## 67. Execution budgets

A goal can receive:

```text
max time
max tool calls
max network calls
max GPU time
max cost
max retries
```

This protects against runaway autonomy.

## 68. Autonomous initiative boundary

The Brain may identify something useful to do proactively, but execution still passes through:

```text
Goal Manager
 -> Policy
 -> Capability
 -> Resource Manager
 -> Execution Coordinator
```

Autonomy does not bypass governance.

## 69. Scheduler architecture

The scheduler should combine:

```text
priority
resource availability
dependencies
deadlines
interactivity
policy constraints
```

It should not be based on FIFO alone.

## 70. Deadline scheduling

Actions with deadlines can receive increasing priority as their deadlines approach, subject to safety and resource limits.

## 71. Fairness

Background tasks should not starve forever because interactive work is continuous.

The scheduler can reserve small maintenance windows when safe.

## 72. Starvation prevention

Low-priority work can receive bounded opportunities to execute unless blocked by stronger constraints.

## 73. Shutdown handling

The OS must distinguish:

```text
immediate shutdown
safe shutdown
sleep/suspend
restart subsystem
```

Long-running actions should receive appropriate shutdown signals.

## 74. Recovery after crash

Persistent execution state should allow the OS to determine which jobs were:

```text
completed
failed
possibly completed
interrupted
unknown
```

Unknown side effects require reconciliation rather than blind retry.

## 75. Startup recovery

On restart:

```text
recover execution journal
 -> reconcile external effects where needed
 -> resume safe jobs
 -> abandon expired jobs
```

## 76. Execution journal

A lightweight durable journal should record critical state transitions.

It need not store raw LLM reasoning.

## 77. Action receipts

Completed actions should produce receipts containing:

```text
execution_id
status
result summary
side-effect summary
time
provenance
```

Receipts can be stored for audit and debugging.

## 78. Tool result verification

The coordinator should distinguish:

```text
command accepted
operation completed
result verified
```

These are not necessarily the same.

## 79. Postcondition checks

Where possible, actions should have postconditions.

Example:

```text
write file
 -> verify file exists and expected content/state is present
```

## 80. Execution feedback to Brain

The Brain receives structured feedback:

```text
status
result
confidence / verification
errors
remaining work
```

The Brain can then replan.

## 81. Replanning loop

```text
Brain plan
  -> execute
  -> observe result
  -> Brain reassesses
  -> continue / modify / stop
```

This is the foundation for agentic behavior.

## 82. Brain does not poll execution manually

The Execution Coordinator emits completion/failure events.

This avoids wasteful polling and lets the Brain sleep until useful work arrives.

## 83. Cerebellar principle

The Brain should express a high-level intent such as:

> Prepare and present the result.

The Execution System handles the detailed coordination:

```text
retrieve
wait
parse
format
stream
speak
monitor interruption
cancel if necessary
```

## 84. What the coordinator must never do

It must not:

- invent user intent;
- bypass policy;
- grant itself permissions;
- fabricate tool results;
- silently convert failures into success;
- retry irreversible actions blindly;
- let background jobs starve interactive work indefinitely;
- allow one failed plugin to crash the entire OS.

## 85. Acceptance criteria

The subsystem is ready when it can:

- represent every action explicitly;
- validate and authorize before execution;
- execute dependency graphs;
- run safe independent actions concurrently;
- enforce resource budgets;
- prioritize interactive work;
- support cancellation;
- support timeouts;
- support bounded retries;
- distinguish unknown outcomes;
- support compensation where possible;
- stream progress;
- aggregate tool results;
- isolate failures;
- hot-load and unload skills;
- coordinate Moshi voice output;
- interrupt speech for high-priority events;
- prevent output collisions;
- support offline operation;
- recover execution state after restart;
- provide action provenance;
- detect runaway loops;
- enforce termination conditions;
- return grounded execution results to the Brain.

## 86. Binding architectural decisions

1. **The Brain plans; the Execution Coordinator executes and coordinates.**
2. **Every action has an explicit lifecycle and identity.**
3. **Policy and authorization are checked before execution.**
4. **Resource scheduling is separate from reasoning.**
5. **Independent actions may run concurrently when safe.**
6. **Interactive work receives latency-sensitive priority.**
7. **Moshi is the local mouth/real-time voice path, not the decision-making Brain.**
8. **Voice output is interruptible and queue-managed.**
9. **Tool failures are isolated from the Brain.**
10. **Cancellation, timeout and unknown outcomes are first-class states.**
11. **Irreversible actions are not blindly retried.**
12. **Execution state is observable and recoverable.**
13. **Background autonomy is bounded by time, resource and action budgets.**
14. **Autonomous execution never bypasses Policy, Capability or Resource controls.**
15. **The coordinator emits structured results so the Brain can replan.**

## 87. Final execution loop

```text
                   +--------------------+
                   |       BRAIN        |
                   | reason / plan      |
                   +---------+----------+
                             |
                             v
                   +--------------------+
                   | POLICY + CAPABILITY|
                   +---------+----------+
                             |
                             v
                   +--------------------+
                   | EXECUTION COORD.   |
                   | schedule / cancel  |
                   | retry / coordinate |
                   +----+----+----+------+
                        |    |    |
                 +------+  +---+  +---------+
                 |         |                |
                 v         v                v
              TOOLS      MOSHI         DEVICE/UI
                 |         |                |
                 +---------+----------------+
                           |
                           v
                    RESULTS / EVENTS
                           |
                           v
                         BRAIN
```

The intended result is a Cognitive OS where the Brain can behave like a human planner while the underlying operating system handles the timing, concurrency, cancellation, resource management and real-time coordination required to make that intelligence reliable.