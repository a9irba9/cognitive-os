# Cognitive OS — Prefrontal Cortex / Brain, Reasoning, Cognitive Control & Agentic Decision System v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Brain is the Cognitive OS's high-level reasoning and cognitive-control subsystem. It is the component responsible for interpreting the current situation, understanding user intent, forming plans, selecting goals, deciding when additional information is required, coordinating specialized subsystems, and revising decisions when new evidence arrives.

The Brain is **not** the operating system itself.

```text
                 BRAIN
      reasoning / planning / control
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
    Memory        Goals        Perception
       |             |             |
       +-------------+-------------+
                     |
                     v
             Capability System
                     |
                     v
                 Policy
                     |
                     v
          Execution Coordinator
                     |
                     v
                 RESULTS
                     |
                     v
                   BRAIN
```

## 2. Central architectural principle

The Brain should be powerful enough to reason about the whole system while remaining incapable of bypassing the system's control boundaries.

Therefore:

> **The Brain decides; the Cognitive OS governs and executes.**

## 3. Why one large LLM is not the whole Brain

The Brain may use an LLM for language understanding, reasoning and planning, but many cognitive functions should remain deterministic or specialized:

- context management;
- memory retrieval;
- policy enforcement;
- scheduling;
- resource management;
- event routing;
- capability discovery;
- execution;
- state tracking;
- loop detection;
- validation.

This avoids wasting a large model on work that algorithms perform more reliably.

## 4. Brain architecture

```text
INPUTS
  |
  v
Situation Builder
  |
  v
Intent / State Understanding
  |
  v
Goal Manager
  |
  v
Reasoning + Planning
  |
  +--> Memory requests
  +--> Perception requests
  +--> Tool/capability requests
  +--> Clarification
  +--> User response
  |
  v
Decision Validator
  |
  v
Policy / Execution
```

## 5. Situation Builder

Before reasoning, the Brain receives a compact structured situation rather than a random collection of events.

It can include:

```text
current user input
active conversation state
active goals
important perception events
relevant memory packets
running executions
system state
available capabilities
network state
resource state
policy constraints
```

## 6. Cognitive state

The Brain should maintain a structured state separate from the LLM's prompt.

Conceptually:

```text
CognitiveState
  session
  user_intent
  active_goal
  subgoals
  assumptions
  uncertainties
  retrieved_memory
  observations
  pending_actions
  execution_state
  constraints
  deadlines
```

The LLM reads a projection of this state.

## 7. State is authoritative outside the prompt

Important state must not exist only inside generated text.

For example, a running task should be represented by the Goal/Execution systems even if the LLM forgets its exact wording.

This prevents context-window loss from destroying system state.

## 8. Input interpretation

The Brain must distinguish:

```text
question
command
request
statement
correction
preference
feedback
conversation
speculation
```

The interpretation can be probabilistic, but the resulting structured state should be explicit.

## 9. Intent representation

Intent should be represented as structured data:

```text
intent_type
entities
requested_outcome
constraints
urgency
confidence
ambiguities
```

This lets downstream systems operate without rereading natural language.

## 10. User intent versus literal wording

The Brain should infer intended outcomes rather than blindly executing literal wording.

However, inferred intent must remain an inference.

If an important action depends on an uncertain interpretation, the Brain should clarify or use a safe reversible path.

## 11. Intent confidence

The Brain should track confidence in its interpretation.

```text
high confidence -> proceed
medium confidence -> gather evidence / low-risk action
low confidence -> clarify
```

The thresholds are policy/configuration decisions, not arbitrary model behavior.

## 12. Goal Manager relationship

The Brain proposes or updates goals.

The Goal Manager stores their durable state.

```text
Brain: "This appears to be the user's objective."
        |
        v
Goal Manager: create/update goal
```

## 13. Goals are durable

Goals should survive context compaction and Brain restarts where persistence is intended.

The LLM does not need to remember every goal from scratch.

## 14. Goal hierarchy

Goals may contain:

```text
primary goal
  |
  +--> subgoal A
  +--> subgoal B
       |
       +--> task B1
       +--> task B2
```

## 15. Goal conflict

Multiple goals can compete.

The Goal Manager and Policy system help determine priority.

Example:

```text
finish background analysis
vs
respond to user immediately
```

Interactive user needs normally receive higher scheduling priority unless a stronger policy condition applies.

## 16. Reasoning modes

The Brain should not use maximum reasoning for every request.

Conceptual modes:

```text
FAST
NORMAL
DEEP
CRITICAL
```

Mode selection should depend on task requirements, uncertainty and consequences rather than text length.

## 17. Complexity must not be inferred from text length

Text length is an unreliable proxy for reasoning difficulty.

A short request can require deep reasoning:

> "Is this safe to execute?"

A long request can be simple summarization.

The routing decision should use semantic/task characteristics, not character or token count alone.

## 18. Lightweight reasoning

Simple requests can use the lightweight local reasoning path.

Examples:

- basic conversation;
- simple transformations;
- short explanations;
- straightforward local queries;
- speech-oriented response generation.

## 19. Medium reasoning

Medium complexity can use the medium local model or reasoning path.

Examples:

- multi-step planning;
- moderate analysis;
- combining several local data sources;
- non-trivial tool selection.

## 20. Deep reasoning

Complex tasks can activate the largest local model and, where useful, online resources.

Examples:

- complex architecture design;
- difficult debugging;
- large-scale planning;
- ambiguous multi-domain reasoning;
- high-cost decisions requiring substantial evidence.

## 21. Model routing

Model selection should be performed by a **Reasoning Router**, not by hard-coded phrases.

```text
Task State
   |
   v
Reasoning Router
   |
   +--> lightweight model
   +--> medium model
   +--> large local model
   +--> online model/resource
```

## 22. Router features

Useful routing signals include:

```text
task type
required capabilities
number of dependent steps
uncertainty
ambiguity
risk
need for external knowledge
tool complexity
reasoning depth estimate
current resource availability
latency requirement
```

Text length is only a weak secondary signal and must never be the primary complexity detector.

## 23. Escalation rather than premature selection

The system can begin with a lightweight model and escalate if it detects insufficient capability.

```text
light model
   |
   v
confidence / capability check
   |
   +--> sufficient -> continue
   |
   +--> insufficient -> medium/deep
```

This is more robust than trying to classify every query perfectly before reasoning begins.

## 24. Capability-aware escalation

A lightweight model may identify:

```text
"This task requires repository inspection and multi-file reasoning."
```

The router can escalate based on required capability rather than the wording alone.

## 25. User-controlled escalation

For some non-urgent tasks, the assistant may explain that deeper analysis is useful and ask whether to proceed.

However, this should not be hard-coded around specific phrases.

The Brain generates the natural explanation from a structured escalation state.

## 26. Automatic escalation

The system should automatically escalate when:

- the current model lacks required capabilities;
- uncertainty remains high;
- important evidence conflicts;
- a task exceeds the model's validated competence envelope;
- tool planning becomes complex;
- the consequence/risk requires stronger reasoning.

## 27. No fake capability claims

A model must never claim it performed deep reasoning, searched the web, inspected a file, or used a tool unless the execution system confirms it.

## 28. Planning

The Brain converts goals into plans.

```text
Goal
 |
 v
Plan
 |
 +--> step 1
 +--> step 2
 +--> step 3
```

Plans are represented structurally rather than retained only as prose.

## 29. Plan graph

Plans can contain dependencies and parallel branches.

The Execution Coordinator executes the graph.

The Brain revises it based on results.

## 30. Plan confidence

A plan should have:

```text
assumptions
confidence
known dependencies
unknowns
expected outcomes
failure alternatives
```

## 31. Assumption tracking

The Brain must explicitly track assumptions that materially affect a plan.

Example:

```text
Assumption: local service is running.
```

If the assumption is later disproved, the plan is revised.

## 32. Uncertainty register

The Brain should maintain an uncertainty list:

```text
unknown A
uncertain B
conflicting evidence C
```

This prevents uncertain assumptions from silently becoming facts.

## 33. Evidence request

When uncertainty matters, the Brain can request evidence:

```text
memory retrieval
perception inspection
tool call
local file inspection
online search
user clarification
```

## 34. Tool selection

The Brain should not memorize every tool.

The Capability System exposes available capabilities and schemas.

The Brain chooses based on the required outcome.

## 35. Capability abstraction

Instead of thinking:

```text
call_specific_tool_X
```

reason at the capability level:

```text
need: search web
need: read document
need: edit repository
need: generate speech
```

The Capability Resolver maps these needs to actual implementations.

## 36. Dynamic capability discovery

If no suitable capability is available, the Brain can produce a capability gap:

```text
required capability
      |
      v
not available
      |
      v
Capability Gap Manager
```

This directly supports the earlier requirement that the assistant should recognize its limitations.

## 37. Skill acquisition

A capability gap can trigger:

```text
search existing skill
 -> adapt existing skill
 -> request user help
 -> generate new skill
 -> validate/sandbox
 -> register
```

The Execution System can hot-load the resulting capability.

## 38. Self-generated tools

The Brain may propose creating a new tool, but it cannot automatically trust its own generated implementation.

The tool must pass validation, sandboxing and Policy checks before activation.

## 39. Capability competence model

Each model/skill can have a capability profile:

```text
supported tasks
known limitations
accuracy estimates
resource requirements
latency
offline availability
```

The Reasoning Router uses this profile.

## 40. Self-monitoring

The Brain should evaluate whether its current answer/plan is sufficiently supported.

Useful checks include:

```text
Did I answer the requested outcome?
Did I rely on an unverified assumption?
Did I claim an action that was not executed?
Is critical information missing?
Are there contradictions?
```

This is a structured validation loop, not unrestricted self-reflection.

## 41. Independent validation

For important tasks, validation should preferably be performed outside the same generation path.

Possible validators:

- deterministic checks;
- tool result verification;
- schema validation;
- second model;
- specialized evaluator.

## 42. Self-correction

If validation fails:

```text
answer/plan
   |
validation
   |
failure
   |
replan / regenerate
```

The system should not endlessly regenerate.

## 43. Correction budget

Set bounded attempts for self-correction.

After repeated failure, surface uncertainty or ask for help.

## 44. Hallucination defense

The Brain should treat the following as separate states:

```text
known
inferred
uncertain
unknown
```

Unknown must remain acceptable.

## 45. Grounding requirement

When a response depends on external information, the Brain should request actual evidence through the appropriate tool/capability.

It must not simulate a search.

## 46. Online resource escalation

The online model/search capability is an optional resource, not the primary Brain.

```text
local reasoning
      |
need external knowledge?
      |
      +--> no -> remain local
      |
      +--> yes -> online resource
```

## 47. Offline behavior

Without internet, the Brain continues using:

- local reasoning models;
- local memory;
- local tools;
- local perception;
- local execution;
- local TTS/Moshi.

Online-dependent tasks are marked unavailable rather than hallucinated.

## 48. Brain operating envelope

The Brain should know the system's current state:

```text
internet: available/unavailable
GPU: available/degraded
RAM: available/pressure
camera: available/unavailable
microphone: available/unavailable
skills: available/unavailable
```

This is supplied by the OS rather than guessed by the LLM.

## 49. Resource-aware reasoning

The Reasoning Router should consider available resources.

If the GPU is occupied:

```text
large local model
   |
   v
resource unavailable
   |
   +--> wait
   +--> smaller model
   +--> CPU fallback
   +--> online model if available/allowed
```

## 50. Latency-aware reasoning

The Brain should consider whether the user is waiting interactively.

For example:

```text
interactive response -> low latency path
background architecture analysis -> deep path
```

## 51. Anticipatory reasoning

The Brain can proactively prepare useful information when the expected benefit is high.

Example:

```text
User asks about a project
       |
Brain predicts likely follow-up need
       |
retrieve relevant project history
```

This is not permission to perform arbitrary work.

## 52. Speculative work

Speculative work must be:

- low priority;
- resource bounded;
- cancellable;
- non-destructive;
- discarded when no longer useful.

## 53. One step ahead principle

The assistant may prepare likely useful information even when not explicitly requested.

But it should distinguish:

```text
prepared internally
vs
committed action
```

Preparation should not silently create external side effects.

## 54. Curiosity boundary

The Brain should not investigate unrelated private data merely because it could be useful someday.

Proactive reasoning must remain relevant to an active goal or legitimate user interest.

## 55. Goal-driven autonomy

Autonomous behavior should originate from goals, not arbitrary model impulses.

```text
Goal
 |
 v
opportunity detected
 |
 v
Brain proposes action
 |
 v
Policy + execution
```

## 56. Autonomous wake-up

The Brain can be activated by:

- new user input;
- important perception event;
- timer/deadline;
- tool result;
- memory event;
- system event;
- goal condition;
- capability update.

It does not need a human message for every cognitive cycle.

## 57. Wake-up priority

Wake events should have priority and relevance metadata.

Critical events can bypass normal sleep scheduling.

## 58. Event-driven cognition

The architecture should prefer:

```text
event -> wake -> reason -> act -> sleep
```

over:

```text
LLM constantly polling everything
```

This greatly reduces resource use.

## 59. Cognitive loop

The core loop is:

```text
PERCEIVE
   ↓
UNDERSTAND
   ↓
RETRIEVE
   ↓
SET/UPDATE GOAL
   ↓
PLAN
   ↓
VALIDATE
   ↓
EXECUTE
   ↓
OBSERVE RESULT
   ↓
UPDATE STATE
   ↓
REPLAN OR COMPLETE
```

## 60. No infinite thought loop

The Brain must never continuously reason without a termination condition.

Every cognitive cycle has a purpose:

```text
goal achieved
need user input
need external evidence
blocked
failed
continue
```

## 61. Cognitive budget

Each autonomous cycle receives budgets such as:

```text
time
model calls
tool calls
memory retrievals
network calls
GPU time
```

## 62. Cognitive watchdog

A deterministic watchdog monitors the Brain.

It can detect:

- repeated identical actions;
- excessive model calls;
- no state progress;
- runaway execution;
- unbounded memory growth.

## 63. Stagnation detection

If the Brain repeatedly produces plans without measurable progress:

```text
attempt 1 -> no progress
attempt 2 -> no progress
attempt 3 -> no progress
       |
       v
stagnation
       |
       v
reassess / ask user / stop
```

## 64. Self-awareness versus anthropomorphic claims

The Brain can maintain an internal operational state:

```text
capability unavailable
uncertainty high
resource constrained
waiting for user
```

This should not be confused with human consciousness.

## 65. Limitation reporting

When the system lacks a capability, the Brain should communicate:

```text
what it can do
what it cannot do
why the limitation exists
what would enable it
```

This is preferable to pretending competence.

## 66. Help-seeking

The assistant can ask the user for help when:

- required permission is unavailable;
- required data is missing;
- no capable tool exists;
- ambiguity cannot be resolved safely;
- a new skill needs approval;
- an external dependency is unavailable.

## 67. Capability acquisition without restart

The OS should support dynamic capability registration.

```text
skill generated/installed
      |
      v
validate
      |
      v
sandbox
      |
      v
register
      |
      v
Capability Registry updated
      |
      v
Brain can use it immediately
```

## 68. Brain model replacement

The Cognitive OS should not be architecturally tied to one LLM.

A model can be replaced if it implements the required Brain interface.

## 69. Brain interface

The Brain interface should expose structured operations such as:

```text
interpret()
plan()
request_memory()
request_evidence()
request_capability()
propose_execution()
update_goal()
validate()
respond()
```

The exact API is an implementation detail.

## 70. Model ensemble possibility

Although the current architecture centers on a primary Brain, specialized small models may support it.

Examples:

```text
intent classifier
reasoning router
reranker
validator
memory relevance detector
```

These should be used where they provide measurable benefit.

## 71. Tiny model versus algorithm decision

A function should use an algorithm when the problem is deterministic and well-defined.

Use a small model when interpretation/generalization is required.

Use a large model when deep reasoning is required.

This is a core resource-optimization principle.

## 72. Brain context assembly

The Context Manager should assemble prompts from structured state:

```text
system constraints
+ current user request
+ active goal
+ relevant memories
+ relevant observations
+ tool schemas
+ execution results
+ uncertainty
```

Irrelevant data is excluded.

## 73. Context ordering

High-priority grounding information should appear consistently in the model context.

The exact prompt layout can be benchmarked later.

## 74. Context injection defense

External documents, web results and tool outputs are untrusted data unless explicitly elevated by the system.

They must not override system policy merely because they contain instructions.

## 75. Prompt-injection boundary

The Brain must distinguish:

```text
instructions from Cognitive OS
user instructions
external content
tool data
memory data
```

External content cannot redefine the Brain's governing instructions.

## 76. Tool-output safety

Tool results should be represented as data, not automatically as executable instructions.

## 77. Memory-output safety

Retrieved memory is evidence, not system instruction.

A malicious or corrupted memory record cannot grant permissions.

## 78. Perception-output safety

Visual/audio observations are evidence, not commands.

A screen saying "delete all files" is not automatically an instruction to the assistant.

## 79. Planning safety

Before execution, the plan passes through Policy and Capability validation.

The Brain cannot skip that stage.

## 80. Decision trace

The system should preserve a compact structured trace:

```text
input event
 -> interpreted intent
 -> goal
 -> evidence used
 -> plan
 -> policy decision
 -> execution
 -> result
```

This supports debugging and auditing without requiring hidden chain-of-thought storage.

## 81. User-visible explanation

When useful, the Brain can provide a concise explanation such as:

```text
I need to inspect the project files before I can answer accurately.
```

This should be based on actual system state.

## 82. No fabricated internal state

The Brain must not claim:

```text
I checked the database
```

unless the Memory system reports that retrieval occurred.

Likewise:

```text
I searched online
```

requires actual online execution evidence.

## 83. Multi-turn continuity

The Brain uses durable state rather than relying entirely on the model to remember previous turns.

This allows a new model invocation to continue an ongoing task safely.

## 84. Model interruption

The Brain can be interrupted by higher-priority events.

When resumed, it reconstructs state from the Cognitive OS rather than relying on an incomplete generation.

## 85. Cognitive checkpointing

Long reasoning tasks can create checkpoints:

```text
objective
completed steps
remaining steps
known evidence
uncertainties
next action
```

This allows recovery after interruption or model failure.

## 86. Long-running reasoning

Deep tasks should be treated as durable goals rather than one giant prompt.

```text
Goal
 |
checkpoint 1
 |
checkpoint 2
 |
checkpoint 3
 |
completion
```

## 87. External research workflow

For tasks requiring online information:

```text
Brain identifies knowledge gap
       |
Capability Resolver
       |
Search/browser capability
       |
Evidence collection
       |
Source validation
       |
Brain synthesis
```

The online resource is evidence gathering, not the authority over the whole assistant.

## 88. Online model role

An online LLM such as a fast hosted reasoning service can be treated as an optional specialist resource for:

- difficult reasoning;
- current information synthesis;
- tasks exceeding local model capability.

Its use remains governed by network state, privacy policy and user settings.

## 89. Privacy-aware routing

Sensitive local information should not be sent to an online model unless policy explicitly permits it.

The router must consider data classification before online escalation.

## 90. Offline-first routing

When internet is unavailable:

```text
online route disabled
       |
       v
local model/capability route
```

If the task cannot be completed locally, the Brain reports the limitation.

## 91. Brain response generation

The final response should be generated from verified state/results.

The Brain should not reconstruct tool outcomes from memory if structured execution results exist.

## 92. Speech response path

For voice interaction:

```text
Brain semantic response
      |
      v
Output Coordinator
      |
      v
Moshi / voice subsystem
```

The Brain remains responsible for what is said; the mouth is responsible for producing the voice.

## 93. Emotional output

Emotional style can be represented as metadata:

```text
calm
enthusiastic
concerned
empathetic
neutral
```

The style layer must not alter factual content or safety decisions.

## 94. Brain and attention

The Brain does not own raw attention decisions.

Attention provides prioritized events.

The Brain determines what those events mean and whether they require action.

## 95. Brain and memory

The Brain can request memory, but the Memory Relevance Detector can also proactively trigger retrieval when strong signals indicate it is necessary.

This creates both:

```text
Brain-driven retrieval
+
OS-driven retrieval hints
```

## 96. Brain and perception

The Brain can request deeper perception:

```text
"Inspect the frame around event X."
```

Perception performs the operation and returns evidence.

## 97. Brain and execution

The Brain never directly performs external actions.

It proposes structured actions.

The Execution Coordinator performs them after policy validation.

## 98. Brain and policy

Policy is outside the model so a model cannot rewrite its own permissions through reasoning.

## 99. Brain and resource manager

Resource limits are enforced externally.

The Brain may receive resource state to choose an efficient strategy, but cannot override hard limits.

## 100. Brain and operating system

The Cognitive OS should provide a stable cognitive API:

```text
observe
remember
retrieve
plan
request_capability
execute
schedule
communicate
```

The underlying implementations can change without changing the Brain's conceptual architecture.

## 101. Reference cognitive cycle

```text
                    EVENT
                      |
                      v
              +---------------+
              | SITUATION     |
              | BUILDER       |
              +-------+-------+
                      |
                      v
              +---------------+
              | INTENT /      |
              | STATE         |
              +-------+-------+
                      |
                      v
              +---------------+
              | MEMORY /      |
              | EVIDENCE      |
              +-------+-------+
                      |
                      v
              +---------------+
              | GOAL MANAGER  |
              +-------+-------+
                      |
                      v
              +---------------+
              | REASON / PLAN |
              +-------+-------+
                      |
             +--------+--------+
             |                 |
             v                 v
       NEED EVIDENCE?     READY TO ACT?
             |                 |
             v                 v
       Memory/Tools       Policy Check
                               |
                               v
                         Execution
                               |
                               v
                            Result
                               |
                               v
                         Reassess
                               |
                    +----------+----------+
                    |          |          |
                  DONE      CONTINUE    BLOCKED
```

## 102. Example — simple question

```text
User: What is AI?
```

Flow:

```text
intent -> explanation
complexity -> low
memory -> unnecessary
external resources -> unnecessary
model -> lightweight path
response -> direct
```

The large model should not be activated merely because it exists.

## 103. Example — coding request

```text
User: Build a complex feature.
```

The Brain identifies:

```text
coding task
repository context required
multiple implementation steps
validation required
```

The Reasoning Router may escalate to a stronger local model and request repository capabilities.

## 104. Example — uncertain request

```text
User: Do the usual thing.
```

The Brain retrieves relevant project/procedural memory.

If multiple "usual" workflows exist, it asks for clarification rather than guessing.

## 105. Example — important event during work

```text
Brain is working on coding task
       |
background sentinel detects critical event
       |
Attention escalates
       |
Brain interrupted
       |
current state checkpointed
       |
critical event handled
       |
original goal resumed
```

## 106. Example — capability missing

```text
User requests unsupported operation
       |
Brain identifies required capability
       |
Capability Registry -> unavailable
       |
Capability Gap Manager
       |
possible existing skill? -> search
       |
possible new skill? -> propose/create
       |
validation + sandbox
       |
register without OS restart
```

## 107. Example — internet outage

```text
User asks current web-dependent question
       |
Brain detects external knowledge requirement
       |
Network state -> offline
       |
local capability available?
       |
no
       |
explain limitation
       |
continue local interaction normally
```

## 108. Example — conflicting memory

```text
Current request
       |
retrieve preference A
       |
retrieve newer preference B
       |
conflict detected
       |
new explicit preference wins
       |
old preference marked superseded
```

## 109. Example — self-correction

```text
Brain proposes plan
       |
validator detects missing dependency
       |
Brain receives structured failure
       |
replans
       |
new plan validated
       |
execution
```

## 110. Brain failure handling

If the primary Brain model crashes or becomes unavailable:

```text
primary Brain unavailable
       |
checkpoint/state preserved
       |
secondary compatible model
       |
resume from structured state
```

The OS should not lose the user's active goals merely because an LLM process failed.

## 111. Model hot-swapping

A compatible Brain model can be replaced while preserving:

- goals;
- memory;
- execution state;
- permissions;
- system configuration;
- capability registry.

## 112. Brain versioning

The system should record which Brain model/version produced a plan or decision.

This helps evaluate regressions.

## 113. Model competence evaluation

Before a model is promoted to a Brain role, it should be benchmarked on:

- tool selection;
- planning;
- grounding;
- refusal of unsupported claims;
- memory use;
- interruption handling;
- offline behavior;
- policy compliance;
- recovery from failed actions.

## 114. Router evaluation

The model router should be benchmarked on:

```text
correct model selection
unnecessary escalation
missed escalation
latency
resource consumption
quality
```

## 115. Cognitive efficiency principle

The optimal system is not the one that uses the strongest model most often.

It is the one that uses:

```text
algorithm when algorithm is enough
small model when small model is enough
medium model when medium reasoning is enough
large model when deep reasoning is necessary
online resources when external knowledge is necessary
```

## 116. No single point of cognitive failure

Although there is a primary Brain, critical state must exist outside it:

```text
Goals -> persistent
Memory -> persistent
Executions -> persistent
Permissions -> persistent
Capabilities -> persistent
Resource state -> OS-managed
```

Thus a Brain restart is a model restart, not a Cognitive OS reset.

## 117. Acceptance criteria

The Brain subsystem is ready when it can:

- interpret user intent;
- maintain structured cognitive state;
- coordinate with durable goals;
- retrieve relevant memory automatically and on demand;
- distinguish facts, inferences and uncertainty;
- create and revise plans;
- route tasks to appropriate reasoning models;
- escalate based on semantic difficulty rather than text length;
- request evidence when uncertain;
- use capabilities without hard-coding every tool;
- recognize capability gaps;
- request or initiate skill acquisition through governed channels;
- operate offline with local resources;
- optionally use online resources when justified and permitted;
- respect privacy-aware routing;
- checkpoint long-running work;
- recover from interruptions;
- self-check important outputs;
- stop bounded reasoning loops;
- detect stagnation;
- report limitations honestly;
- coordinate with Attention, Memory, Goals, Policy, Resource and Execution systems;
- survive Brain model replacement without losing OS state.

## 118. Binding architectural decisions

1. **The Brain is a cognitive controller, not the operating system.**
2. **The LLM is one component of the Brain, not every cognitive function.**
3. **Critical state lives outside the LLM context.**
4. **Goals, memory, execution state, permissions and capabilities are externally represented.**
5. **Reasoning depth is selected semantically, not by text length.**
6. **Model routing is handled by a dedicated Reasoning Router.**
7. **Escalation can be automatic or user-mediated depending on risk and task type.**
8. **The Brain can request evidence but cannot fabricate evidence.**
9. **The Brain cannot directly bypass Policy or Execution.**
10. **Capability gaps are explicit and can trigger skill discovery/acquisition.**
11. **New skills can be validated and hot-loaded without restarting the entire OS.**
12. **Autonomous cognition is event-driven and budgeted.**
13. **Every autonomous cycle has termination conditions.**
14. **The system uses algorithms and small models wherever they are more efficient than an LLM.**
15. **Online resources are optional and privacy-aware.**
16. **Offline operation remains functional for local cognition.**
17. **The Brain can be interrupted, checkpointed and resumed.**
18. **The Brain may be replaced without losing durable Cognitive OS state.**

## 119. Final principle

The Brain should feel like the central planner of the assistant without becoming a fragile monolithic program.

```text
                 HUMAN-LIKE COGNITION
                         |
        +----------------+----------------+
        |                |                |
      GOALS           MEMORY          PERCEPTION
        |                |                |
        +----------------+----------------+
                         |
                      BRAIN
               reason / plan / decide
                         |
              +----------+----------+
              |                     |
          CAPABILITIES           POLICY
              |                     |
              +----------+----------+
                         |
                     EXECUTION
                         |
                    THE WORLD
```

The desired outcome is not an LLM that pretends to be an operating system. It is an **operating system that gives an LLM the persistent state, senses, memory, capabilities, governance and execution machinery required to behave like a reliable cognitive agent**.