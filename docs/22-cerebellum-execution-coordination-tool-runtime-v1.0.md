# Cognitive OS — Cerebellum / Execution Coordination, Tool Runtime & Hot-Pluggable Skills v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Cerebellum layer is the execution-coordination system of Cognitive OS.

It does not decide the user's ultimate goals or perform the main reasoning. Instead, it turns approved decisions into reliable, observable, recoverable execution.

```text
Brain decides
    ↓
Goal / Action Plan
    ↓
Execution Coordinator
    ↓
Tool / Skill Runtime
    ↓
OS / device / external service
    ↓
Result
    ↓
Verification
    ↓
Brain + Memory + Goal Manager
```

## 2. Core principle

> **Reasoning proposes; execution enforces.**

The LLM must never receive unrestricted ability to execute arbitrary machine operations merely because it generated text describing them.

## 3. Responsibilities

The execution subsystem manages:

- action validation;
- permissions;
- tool discovery;
- skill loading;
- dependency management;
- process isolation;
- scheduling;
- parallel execution;
- cancellation;
- timeouts;
- retries;
- checkpoints;
- rollback where possible;
- result validation;
- capability health;
- hot loading;
- offline operation;
- resource limits;
- auditability.

## 4. Separation from Brain

The Brain should produce structured intentions rather than directly manipulate the operating system.

Example:

```text
Brain:
  send_email(to, subject, body)

Execution layer:
  resolve capability
  validate parameters
  check permission
  execute
  verify outcome
  report
```

## 5. Action object

An action should contain machine-readable information such as:

```text
action_id
goal_id
capability
parameters
priority
risk_class
permission_class
deadline
dependencies
expected_result
verification_policy
retry_policy
checkpoint_policy
```

## 6. Action lifecycle

```text
PROPOSED
  ↓
VALIDATING
  ↓
AUTHORIZED
  ↓
QUEUED
  ↓
RUNNING
  ↓
VERIFYING
  ↓
COMPLETED
```

Failure paths:

```text
VALIDATING → REJECTED
RUNNING → FAILED
RUNNING → CANCELLED
VERIFYING → UNCERTAIN
```

## 7. Capability registry

Every executable capability is registered with metadata:

```text
capability_id
name
version
provider
input_schema
output_schema
permission_class
risk_level
offline_available
dependencies
resource_estimate
health
verification_method
```

## 8. Tool versus skill

A **tool** is an executable capability.

A **skill** is a higher-level package/workflow that may combine several tools.

Example:

```text
Skill: manage_email
  ├── read_mail
  ├── search_mail
  ├── compose_mail
  └── send_mail
```

## 9. Tool calling

The Brain can request tools through a constrained tool interface.

The runtime validates the request independently.

## 10. Why runtime validation is required

An LLM can misunderstand, hallucinate, or produce malformed parameters.

Therefore:

```text
LLM output
   ↓
schema validation
   ↓
policy validation
   ↓
permission validation
   ↓
execution
```

## 11. Semantic permissions

Permissions must not be hard-coded around every possible natural-language command.

Instead, the runtime classifies operations into semantic capabilities and risk classes.

Example:

```text
READ_LOCAL_FILE
MODIFY_LOCAL_FILE
DELETE_LOCAL_FILE
SEND_MESSAGE
EXECUTE_PROGRAM
CONTROL_DEVICE
ACCESS_PRIVATE_DATA
NETWORK_REQUEST
```

## 12. Parameter-aware permissions

A capability can require different authorization depending on parameters.

For example:

```text
send message to trusted contact
vs
send message to unknown recipient
```

The permission engine evaluates the actual operation.

## 13. Risk engine

Each action can be evaluated using:

```text
impact
reversibility
privacy
external side effects
financial consequences
security sensitivity
user expectations
```

## 14. Permission decision

```text
action
 ↓
risk analysis
 ↓
policy
 ↓
current user permissions
 ↓
context
 ↓
ALLOW / ASK / DENY
```

## 15. User approval

When approval is required, execution pauses at a durable checkpoint.

The user can approve without forcing the entire Brain to restart its reasoning.

## 16. Permission learning

Repeated user approvals can inform preferences, but permission learning must not silently escalate high-risk authority.

Explicit policy changes remain authoritative.

## 17. Tool discovery

When the Brain needs a capability, it queries the capability registry.

```text
Need capability
   ↓
registry search
   ↓
available?
 ├─ yes → execute
 └─ no → capability-gap workflow
```

## 18. Capability-gap workflow

If a capability is missing:

```text
identify missing capability
        ↓
check known alternatives
        ↓
check installed but disabled tools
        ↓
check local skill repository
        ↓
check approved external sources if online
        ↓
request user help when required
```

## 19. Self-identifying limitations

The assistant should explicitly represent:

```text
CAPABLE
UNAVAILABLE
UNKNOWN
UNVERIFIED
FAILED
BLOCKED
```

This is stronger than asking the LLM to "remember its limitations."

## 20. Missing capability report

The user can receive:

```text
I cannot currently perform X.
Reason: capability Y is missing.
Available alternatives: A, B.
I can attempt to install/build Y if you authorize it.
```

## 21. Skill acquisition

A skill may be acquired from:

- a local package;
- a trusted repository;
- generated code;
- an existing tool adapter;
- a user-provided implementation.

## 22. Generated skill safety

Generated code must not become executable merely because the Brain generated it.

It should pass:

```text
static inspection
schema validation
dependency check
permission analysis
sandbox test
functional tests
health check
```

## 23. Hot-pluggable skills

A validated skill should be loadable at runtime without restarting the whole Cognitive OS.

Conceptually:

```text
new skill
  ↓
validate
  ↓
install into isolated package area
  ↓
register capability
  ↓
health check
  ↓
activate
```

## 24. Runtime registry refresh

The capability registry should support dynamic registration/unregistration.

The Brain sees the updated capability set on the next capability query.

## 25. Versioning

Every skill/tool should be versioned.

Compatibility rules prevent a newly installed version from silently breaking existing workflows.

## 26. Dependency management

A skill declares dependencies:

```text
runtime
libraries
other skills
OS capabilities
hardware
network
credentials
```

## 27. Dependency failure

A missing dependency should produce a structured failure, not an opaque exception.

## 28. Sandboxing

Untrusted or newly generated skills should run in the narrowest practical sandbox.

Possible isolation levels:

```text
restricted process
container
VM
separate user account
network-isolated sandbox
```

The exact mechanism depends on the host OS.

## 29. Least privilege

A skill should receive only the permissions it needs.

## 30. Credential isolation

Tools should not receive the user's complete credential store.

Credential access should be scoped to the specific capability.

## 31. Secret handling

Secrets should not normally be inserted into LLM prompts.

The runtime can inject credentials directly into approved tool execution.

## 32. Tool schemas

Every tool should expose strict input/output schemas.

This improves:

- reliability;
- model tool calling;
- validation;
- debugging;
- compatibility.

## 33. Tool result envelope

Results should contain:

```text
status
result
error
source
execution_time
warnings
verification
```

## 34. Tool errors

Errors should be categorized:

```text
INVALID_INPUT
NOT_FOUND
PERMISSION_DENIED
TIMEOUT
NETWORK_UNAVAILABLE
DEPENDENCY_FAILURE
RESOURCE_LIMIT
EXECUTION_FAILURE
VERIFICATION_FAILURE
UNKNOWN
```

## 35. Retry policy

Retries should be defined per capability.

Do not blindly retry destructive operations.

## 36. Idempotency

Where possible, actions should have idempotency keys.

This prevents duplicate side effects after retries or power recovery.

## 37. Checkpoints

Long-running actions should periodically save state.

Example:

```text
download
 ↓ checkpoint
process batch 1
 ↓ checkpoint
process batch 2
 ↓ checkpoint
finalize
```

## 38. Power-loss recovery

After a restart:

```text
load incomplete actions
   ↓
inspect checkpoint
   ↓
verify external state
   ↓
resume / retry / abort
```

## 39. Never blindly resume side effects

Before resuming a side-effecting operation, verify whether it already completed.

## 40. Transaction-like execution

Where possible:

```text
prepare
 ↓
execute
 ↓
verify
 ↓
commit logical state
```

True atomicity is only possible where the underlying tool supports it.

## 41. Rollback

Rollback is capability-specific.

For example:

```text
file rename → reversible
email send → generally not reversible
```

The runtime must know the difference.

## 42. Compensation

When rollback is impossible, a compensating action may reduce the impact.

## 43. Parallel execution

Independent actions can run concurrently.

```text
Goal
 ├── search files
 ├── inspect local state
 └── prepare draft
```

## 44. Dependency graph

Parallel execution should respect dependencies.

```text
A ──→ C
B ──→ C
```

A and B can run concurrently; C waits for both.

## 45. Resource-aware scheduling

The scheduler considers:

- CPU;
- GPU;
- RAM;
- disk;
- network;
- device access;
- user attention.

## 46. User attention as a resource

The assistant should not launch many actions requiring user confirmation simultaneously.

## 47. Priority classes

Actions can have priorities such as:

```text
critical
urgent
normal
background
maintenance
```

## 48. Preemption

A low-priority background action may be paused when a critical task needs resources.

## 49. Cancellation

Actions should support cancellation where technically possible.

## 50. Cooperative cancellation

Long-running tools should periodically check cancellation state.

## 51. Action ownership

Each action belongs to a goal/task so that the system knows why it is running.

## 52. Orphan prevention

If a goal is cancelled, associated actions should be identified and cancelled, paused, or allowed to finish according to policy.

## 53. Deadlines

Actions can carry deadlines.

The scheduler can prioritize actions approaching their deadlines.

## 54. Timeouts

Every external call should have an appropriate timeout unless it is intentionally long-running.

## 55. Watchdogs

The runtime can monitor long-running tools for:

- no progress;
- abnormal resource usage;
- repeated failures;
- deadlock.

## 56. Progress reporting

Tools should expose progress where possible.

```text
queued
starting
35%
70%
verifying
complete
```

## 57. Verification

Execution success is not the same as process exit code 0.

The runtime should verify the expected result.

## 58. Example verification

For a file-writing tool:

```text
write file
 ↓
check exists
 ↓
check expected content/hash
 ↓
report success
```

## 59. External-state verification

For actions involving external systems, query the authoritative state after execution when practical.

## 60. Uncertain outcome

If verification cannot determine whether an action succeeded:

```text
UNCERTAIN
```

The Brain should not assume success.

## 61. Execution memory

Completed actions can be recorded in episodic/procedural memory.

## 62. Capability health

The runtime tracks:

```text
success rate
failure rate
latency
last success
last failure
version
resource usage
```

## 63. Circuit breaker

A repeatedly failing capability can be temporarily disabled to prevent waste.

## 64. Recovery

The system can retry after cooldown or ask the Brain for an alternative.

## 65. Alternative capability selection

If tool A fails:

```text
A failed
 ↓
registry search
 ↓
compatible capability B?
 ↓
Brain decides whether substitution is acceptable
```

The runtime should not silently substitute a materially different tool for high-risk actions.

## 66. Skill composition

A skill can call other capabilities through the same runtime.

```text
skill
 ├── tool A
 ├── tool B
 └── tool C
```

## 67. Nested permissions

A skill cannot automatically gain more authority than the underlying tools allow.

## 68. Skill manifests

A skill package should declare:

```text
identity
version
entry points
schemas
permissions
dependencies
resource limits
offline support
health checks
```

## 69. Skill lifecycle

```text
DISCOVERED
 ↓
DOWNLOADED/CREATED
 ↓
VALIDATED
 ↓
SANDBOXED
 ↓
TESTED
 ↓
REGISTERED
 ↓
ACTIVE
 ↓
DISABLED/UPGRADED/REMOVED
```

## 70. Skill updates

Updates should be staged rather than replacing an active version blindly.

## 71. Rollback of skill updates

If a new version fails health checks, the previous known-good version can be restored where possible.

## 72. Offline skill installation

The user can provide local packages or source code while offline.

The validation pipeline remains available without internet.

## 73. Online skill acquisition

When online, the assistant can search approved sources for capabilities, subject to user policy and trust rules.

## 74. Trust levels

Skills can have trust levels:

```text
built-in
user-authored
validated-local
trusted-source
untrusted
```

## 75. Trust does not equal permission

A trusted skill may still require explicit permission for a particular operation.

## 76. Tool discovery language

The Brain should query capabilities semantically:

```text
need: "read spreadsheet"
```

The registry maps that requirement to installed tools.

This prevents the Brain from needing to memorize exact tool names.

## 77. Capability ontology

A lightweight ontology can connect:

```text
intent
capability
tool
skill
permission
resource
```

## 78. Capability matching

Matching can combine:

- semantic similarity;
- explicit capability tags;
- schema compatibility;
- constraints;
- trust;
- availability;
- resource cost.

## 79. Capability selection score

Conceptually:

```text
utility = capability_fit
        + reliability
        + trust
        + offline suitability
        - resource cost
        - latency
        - risk
```

The exact formula is configurable.

## 80. Local-first selection

When equivalent tools exist, prefer local/offline tools when the task does not require external information.

## 81. Network-aware selection

If internet is unavailable:

```text
online tool unavailable
      ↓
local alternative
      ↓
degraded mode
      ↓
inform user if necessary
```

## 82. Degraded operation

The assistant should continue operating with whatever capabilities remain available.

## 83. Tool availability changes

The registry should continuously or periodically detect:

- device availability;
- network status;
- process health;
- external service availability.

## 84. Hot hardware

Devices can register/unregister dynamically.

Example:

```text
laptop camera connected
      ↓
vision sensor registered
```

## 85. Laptop camera architecture

The laptop can act as a sensor node for the desktop.

```text
Laptop
  ├── camera
  ├── local capture
  └── sensor agent
          ↓
   local network / direct link
          ↓
Desktop Cognitive OS
  └── Vision input
```

If the network path disappears, the desktop continues with other sensors.

## 86. Sensor execution

Sensor nodes should expose controlled streams rather than arbitrary machine access.

## 87. Streaming backpressure

If the Brain cannot process every frame/event, the sensor layer should reduce or sample data instead of flooding the system.

## 88. Event-driven execution

Not every tool needs continuous polling.

Prefer:

```text
event
 ↓
trigger
 ↓
action
```

## 89. Scheduled execution

The scheduler supports:

- one-time jobs;
- recurring jobs;
- deadlines;
- delayed execution;
- maintenance windows.

## 90. Autonomous execution

The Goal Manager creates a goal; the Execution layer executes its approved action plan.

The system does not need a user message for every action.

## 91. Autonomous safety boundary

Autonomy is bounded by:

```text
goal policy
permission policy
risk policy
resource policy
user preferences
```

## 92. Tool result to Brain

Results should be concise and structured.

Do not inject huge raw tool outputs into the Brain when a smaller summary plus source reference is sufficient.

## 93. Raw result retention

Large outputs can be stored separately and referenced by ID.

## 94. Result summarization

A small local model or deterministic parser can summarize large outputs before Brain ingestion.

## 95. Tool output trust

The Brain should know whether output is:

```text
verified
unverified
estimated
partial
stale
```

## 96. Tool provenance

Results should record the tool/version/source used.

## 97. Execution logs

The runtime maintains structured logs for:

- action ID;
- capability;
- timestamps;
- permission decision;
- status;
- resource use;
- outcome.

## 98. Privacy of logs

Execution logs may contain sensitive parameters.

Logging should minimize secrets and support redaction.

## 99. Debug mode

A developer mode can expose detailed traces without requiring those traces in ordinary user interactions.

## 100. Human-readable explanation

For significant actions, the assistant can explain:

```text
what it is doing
why
which capability it is using
whether approval was required
result
```

## 101. Execution planner boundary

The Brain can generate a high-level plan; the runtime can decompose it into executable actions where deterministic decomposition is appropriate.

## 102. Dynamic replanning

If an action fails, the Brain can receive the structured failure and generate a revised plan.

## 103. Replanning loop

```text
plan
 ↓
execute
 ↓
observe result
 ↓
verify
 ↓
continue / replan / stop
```

## 104. Preventing infinite loops

Each goal/action gets budgets for:

- attempts;
- time;
- compute;
- network;
- money where applicable;
- replans.

## 105. Stuck detection

If repeated plans produce equivalent failures, the system should classify the goal as blocked rather than endlessly retry.

## 106. User escalation

A blocked goal can produce:

```text
blocked reason
what was attempted
what is missing
what the user can provide
```

## 107. Self-created tool workflow

When the Brain believes it can create a missing capability:

```text
capability gap
 ↓
specification
 ↓
implementation
 ↓
static checks
 ↓
sandbox tests
 ↓
registration candidate
 ↓
health test
 ↓
permission/trust decision
 ↓
activation
```

## 108. Human checkpoint for generated capabilities

For capabilities with meaningful system impact, user approval should be required before activation.

## 109. Low-risk generated capabilities

A narrowly sandboxed local parser or transformation tool may be eligible for automatic activation if policy explicitly permits it.

## 110. Skill retirement

Unused or failing skills can be disabled while retaining their metadata for recovery.

## 111. Skill uninstall

Uninstalling should identify:

- dependents;
- configuration;
- stored credentials;
- generated data;
- scheduled jobs.

## 112. Capability dependency graph

The runtime maintains relationships such as:

```text
Skill A → Tool B → Library C
Goal X → Skill A
```

This enables safe updates and removal.

## 113. Resource governor

All tools should operate under global resource policies.

```text
CPU budget
RAM budget
GPU budget
storage budget
network budget
```

## 114. Local LLM resource coordination

If the Brain, Moshi, OCR and small specialist models share one GPU/CPU, the scheduler coordinates their execution.

## 115. Model scheduling

A useful strategy:

```text
real-time speech
   ↓ highest latency priority
active Brain reasoning
   ↓ interactive priority
vision/audio analysis
   ↓ event-dependent
memory consolidation
   ↓ background
skill indexing
   ↓ maintenance
```

Exact priorities are tunable.

## 116. Preloading

Frequently used models/tools can remain warm if resources permit.

Rare tools can be loaded on demand.

## 117. Model eviction

Under memory pressure, idle models can be unloaded.

## 118. Moshi coordination

Moshi remains the Mouth.

The Execution layer coordinates speech generation/playback but does not turn Moshi into the central decision maker.

## 119. Streaming speech

The Brain can send response chunks to the speech subsystem before the complete answer is finished when the architecture supports safe streaming.

## 120. Speech interruption

The user can interrupt speech.

The runtime should stop/cancel playback without necessarily cancelling the underlying goal unless policy says so.

## 121. Ear while speaking

Audio input can continue while Moshi is speaking, using echo cancellation or a separate microphone/sensor path where possible.

## 122. Execution and attention

A high-priority attention event can preempt or pause lower-priority actions through the scheduler.

## 123. Execution and memory

Action outcomes can create memory candidates.

## 124. Execution and goals

Goal state changes should be updated after verified action outcomes.

## 125. Execution and Brain

The Brain receives structured state rather than raw implementation details whenever possible.

## 126. Execution and security

The execution layer is one of the primary security boundaries of Cognitive OS.

## 127. No arbitrary shell by default

A generic shell should not be treated as an unrestricted universal tool.

If available, it should have explicit permissions, sandboxing and auditing.

## 128. File-system safety

File operations should support:

- allowed roots;
- path normalization;
- traversal protection;
- overwrite policy;
- deletion policy.

## 129. Network safety

Network tools can enforce:

- allowed destinations;
- protocol restrictions;
- credential scopes;
- bandwidth limits.

## 130. Process safety

Process execution can enforce:

- executable allowlists where appropriate;
- resource limits;
- environment isolation;
- timeout;
- termination policy.

## 131. Audit trail

Every meaningful external side effect should be traceable to:

```text
goal
action
Brain decision
permission decision
capability
result
```

## 132. Explainability

When asked "why did you do this?", the system can reconstruct the causal chain from the audit record.

## 133. Reproducibility

Where practical, store:

- capability version;
- parameters or parameter hash;
- relevant environment;
- result.

## 134. Deterministic tools

Prefer deterministic functions for tasks where LLM reasoning adds no value.

Examples:

- calculations;
- file hashing;
- format conversion;
- schema validation;
- scheduling arithmetic.

## 135. LLM usage boundary

Use LLMs where semantic interpretation or reasoning is needed.

Do not use an LLM to perform work a deterministic function can perform more reliably and cheaply.

## 136. Small-model execution helpers

Small local models can handle:

- classification;
- routing;
- simple extraction;
- tool-result compression;
- anomaly detection.

## 137. Large-model execution helpers

The larger Brain should handle:

- ambiguous plans;
- complex replanning;
- multi-step reasoning;
- novel capability design.

## 138. Execution architecture

```text
                    BRAIN
                      |
                Action / Plan
                      |
                +-----v------+
                | VALIDATOR  |
                +-----+------+
                      |
              +-------v--------+
              | POLICY / RISK  |
              +-------+--------+
                      |
              +-------v--------+
              |    SCHEDULER   |
              +-------+--------+
                      |
             +--------+---------+
             |                  |
             v                  v
       TOOL RUNTIME       SKILL RUNTIME
             |                  |
             +--------+---------+
                      |
              SANDBOX / OS
                      |
                   RESULT
                      |
              +-------v-------+
              |  VERIFICATION |
              +-------+-------+
                      |
             +--------+---------+
             |                  |
             v                  v
           BRAIN             MEMORY
```

## 139. Hot-plug architecture

```text
new capability
      ↓
Skill Manager
      ↓
Validator
      ↓
Sandbox
      ↓
Registry
      ↓
Health check
      ↓
ACTIVE
      ↓
Brain capability discovery
```

No complete Cognitive OS restart is required in the target architecture.

## 140. Offline architecture

```text
                LOCAL COGNITIVE OS
                       |
        +--------------+--------------+
        |              |              |
     Brain           Moshi         Memory
        |              |              |
        +--------------+--------------+
                       |
                Execution Runtime
                       |
        +--------------+--------------+
        |              |              |
      Local FS      Local Apps    Local Devices
```

Internet-dependent tools become unavailable, but local execution continues.

## 141. Failure philosophy

A single tool failure must not become a complete assistant failure.

Failures should degrade capability rather than collapse the operating system.

## 142. Graceful degradation

```text
preferred capability
      ↓ unavailable
alternative capability
      ↓ unavailable
degraded behavior
      ↓ impossible
honest user explanation
```

## 143. Final design principles

1. **The Brain decides; the runtime executes.**
2. **LLM output is never trusted as executable authority by itself.**
3. **Every capability has a schema and policy.**
4. **Permissions are semantic and parameter-aware rather than an infinite hard-coded command list.**
5. **Tools and skills are dynamically discoverable.**
6. **New capabilities can be hot-plugged after validation.**
7. **Generated code must be sandboxed and tested before activation.**
8. **Long-running actions use checkpoints.**
9. **Power-loss recovery verifies external state before resuming side effects.**
10. **Retries are bounded and capability-specific.**
11. **Execution results are verified, not assumed.**
12. **Actions belong to goals.**
13. **Resources are scheduled globally across Brain, Moshi, vision, audio and tools.**
14. **Critical actions can preempt background work.**
15. **No capability is allowed to silently bypass the permission system.**
16. **Local/offline capabilities are preferred whenever appropriate.**
17. **A missing capability becomes a structured capability-gap state.**
18. **The assistant can tell the user exactly what it lacks and what could solve it.**
19. **Tool execution remains useful even when the main LLM changes.**
20. **The execution runtime is a core safety boundary of Cognitive OS.**

## 144. Key architectural answer

The assistant does not need the Brain to know every implementation detail.

The Brain needs to know **what capability is required**. The execution system determines **which installed implementation can provide it, what permissions it requires, how much it costs, whether it is available offline, how to run it safely, and whether the result is actually correct**.

That gives us the architecture we have been aiming toward:

```text
Human intention
      ↓
Cognitive interpretation
      ↓
Goal / plan
      ↓
Capability requirement
      ↓
Capability registry
      ↓
Permission + risk
      ↓
Execution scheduler
      ↓
Tool / skill
      ↓
Verification
      ↓
Result
      ↓
Learning / memory / next action
```

This is what allows the assistant to behave like an operating system rather than simply an LLM wrapped in a collection of tools.