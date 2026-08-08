# Cognitive OS — Prefrontal Cortex / Main Brain Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Prefrontal Cortex layer is the central cognitive controller of Cognitive OS. It is the primary reasoning and deliberation system, but it is **not the whole assistant**.

It interprets situations, builds goals, reasons about options, requests capabilities, evaluates outcomes, replans when necessary, and maintains a coherent model of what is happening.

It does not directly own sensors, memory storage, speech, permissions, or operating-system execution.

## 2. Central principle

> **The Brain decides what should happen; specialized subsystems determine what is perceived, remembered, executed, spoken, and enforced.**

This preserves the user's desired architecture: one central LLM brain controlling the cognitive system while deterministic components and specialist models perform functions where LLMs are unnecessary or inefficient.

## 3. High-level loop

```text
OBSERVE
   ↓
INTERPRET
   ↓
RETRIEVE CONTEXT
   ↓
FORM GOALS
   ↓
PLAN
   ↓
DELIBERATE
   ↓
ACT
   ↓
OBSERVE RESULT
   ↓
VERIFY
   ↓
LEARN / UPDATE STATE
   ↓
CONTINUE / REPLAN / STOP
```

## 4. Brain inputs

The Brain can receive:

- user speech decoded by the Ear;
- text input;
- visual observations from the Visual Cortex;
- environmental events;
- application events;
- emails/messages/notifications;
- tool results;
- memory retrievals;
- goal-manager events;
- attention events;
- system-health events;
- scheduled triggers;
- self-generated observations.

## 5. Brain outputs

The Brain can produce:

- goals;
- plans;
- tool/capability requests;
- memory queries;
- attention requests;
- user-facing content;
- speech content for Moshi;
- permission requests;
- capability-gap reports;
- replanning decisions;
- internal hypotheses;
- learning candidates.

## 6. The Brain is not continuously thinking

The Brain should be event-driven rather than generating expensive reasoning tokens continuously.

```text
event arrives
    ↓
attention/priority evaluation
    ↓
Brain activated if required
```

Background cognitive cycles can exist, but they are scheduled according to value and resource budget.

## 7. Cognitive state

The Brain should maintain a compact explicit state rather than relying entirely on the LLM's context window.

Core state:

```text
current_user_state
active_goals
pending_actions
important_observations
current_plan
known_constraints
uncertainties
recent_results
attention_state
capability_state
```

## 8. Context is not memory

The context window is temporary working material.

Long-term information belongs in the Memory subsystem.

The Brain retrieves information when it needs it rather than carrying the entire history in every prompt.

## 9. Context assembly

Before a reasoning cycle:

```text
current event
      ↓
state
      ↓
relevant memories
      ↓
relevant goals
      ↓
relevant capabilities
      ↓
relevant recent actions
      ↓
context builder
      ↓
LLM Brain
```

## 10. Preventing context overload

The context manager should enforce budgets for:

- tokens;
- retrieved memories;
- tool results;
- observations;
- conversation history;
- reasoning artifacts.

## 11. Retrieval is mandatory when required

The Brain should not depend on remembering that a database exists.

The architecture itself supplies retrieval opportunities through structured state and policy.

For example:

```text
question requires personal history
        ↓
context policy detects memory dependency
        ↓
memory query automatically prepared
        ↓
results injected into Brain context
```

This turns memory access into architecture rather than a fragile instruction in the prompt.

## 12. Retrieval contracts

Subsystems can declare when their data is required.

Example:

```text
Task type: "answer about previous conversation"
Required sources:
  episodic memory
  semantic memory
  relevant documents
```

## 13. World model

The Brain maintains a compact model of the current world:

```text
people
places
objects
applications
devices
projects
goals
tasks
constraints
relationships
recent events
```

The world model is not treated as perfect truth.

## 14. Beliefs versus facts

The Brain distinguishes:

```text
OBSERVED
RETRIEVED_FACT
INFERRED
HYPOTHESIS
UNCERTAIN
CONTRADICTED
```

This reduces the chance that reasoning guesses become permanent facts.

## 15. Temporal state

Facts can have validity periods.

Example:

```text
user is working on project X
valid: March–August
```

Old facts should not automatically override newer information.

## 16. Source authority

When information conflicts, the Brain considers source authority.

Example hierarchy:

```text
explicit current user statement
> verified external state
> trusted application data
> stored memory
> inference
```

The exact hierarchy is configurable by domain.

## 17. Uncertainty representation

The Brain should represent uncertainty explicitly instead of forcing a binary true/false decision.

## 18. Reasoning budget

Every cognitive cycle should have a resource budget based on:

- task importance;
- ambiguity;
- risk;
- novelty;
- available compute;
- deadline.

## 19. Adaptive reasoning depth

Simple tasks should use minimal reasoning.

Complex tasks receive additional deliberation.

```text
simple request → fast path
complex request → deeper reasoning
high-risk request → deeper reasoning + verification
```

## 20. Small-model routing

The architecture can use small models for:

- intent classification;
- extraction;
- routing;
- simple summarization;
- confidence estimation;
- anomaly detection.

The main Brain is reserved for tasks requiring broader reasoning.

## 21. Deterministic routing

Where a deterministic classifier is reliable enough, it can replace an LLM call.

## 22. Main LLM role

The central LLM is most valuable for:

- ambiguous interpretation;
- novel reasoning;
- multi-step planning;
- semantic decision making;
- explaining decisions;
- generating new strategies;
- capability design.

## 23. Brain interface

The Brain should interact with the OS through structured APIs rather than arbitrary text commands.

```text
perceive()
retrieve()
set_goal()
plan()
request_capability()
ask_permission()
act()
verify()
remember()
notify()
```

These are conceptual interfaces; implementations may differ.

## 24. Goal formation

The Brain converts observations into goals when appropriate.

```text
observation
 ↓
interpretation
 ↓
possible user need
 ↓
goal candidate
 ↓
priority/value evaluation
 ↓
activate or discard
```

## 25. User intent versus inferred intent

The Brain must distinguish:

```text
USER_REQUESTED
USER_IMPLIED
SYSTEM_REQUIRED
ASSISTANT_INFERRED
```

Inferred goals should not silently become high-impact actions.

## 26. Proactive behavior

The assistant can reason one step ahead.

Example:

```text
User: "What is AI?"

Brain may infer:
- user may be researching AI
- relevant foundational concepts may help
- perhaps examples would help
```

It can prepare useful context or suggestions, but should not perform expensive or intrusive actions without sufficient justification.

## 27. Proactivity budget

Proactive work consumes resources and can create unwanted behavior.

Therefore it has a configurable budget:

```text
compute
attention
network
storage
privacy
user interruption
```

## 28. Goal manager relationship

The Goal Manager owns persistent goal state.

The Brain reasons over goals and proposes updates.

```text
Goal Manager
    ↕
Brain
```

## 29. Motivation / utility layer

A motivation layer evaluates why an action is worth doing.

Possible factors:

```text
user benefit
urgency
importance
risk
cost
future value
resource usage
```

It should not create unlimited autonomous objectives.

## 30. Attention relationship

Attention determines which events deserve cognitive processing.

The Brain can request additional attention when it detects that a low-priority event may matter.

## 31. Interrupt decisions

The Brain receives candidate interruptions with metadata:

```text
source
urgency
importance
confidence
user relevance
deadline
reversibility
```

It decides whether the user should be interrupted, queued, summarized, or ignored according to policy.

## 32. Emergency events

A critical event can bypass normal conversational flow through an interrupt channel.

Examples:

- urgent user-defined alerts;
- critical system failure;
- high-confidence safety event;
- important time-sensitive communication.

## 33. Do not equate loudness with importance

Attention should combine multiple signals rather than simply selecting the strongest audio/visual event.

## 34. Multi-modal fusion

The Brain should receive fused semantic observations instead of raw streams wherever possible.

```text
Camera → Vision
Microphone → Ear / Audio analysis
Apps → Event adapters
             ↓
       Event fusion layer
             ↓
            Brain
```

## 35. Temporal fusion

Events occurring close together can be grouped into one situation.

Example:

```text
sound
 +
visual movement
 +
application notification
 =
single situation hypothesis
```

## 36. Contradictory sensors

If sensors disagree, the Brain receives uncertainty and source information rather than an arbitrary merged fact.

## 37. Planning

A plan is a structured sequence/graph of actions toward a goal.

```text
Goal
 ├── Step A
 ├── Step B
 │    └── Step B1
 └── Step C
```

## 38. Plan types

Support:

- sequential plans;
- parallel plans;
- conditional plans;
- iterative plans;
- event-triggered plans;
- fallback plans.

## 39. Plan constraints

Plans include:

```text
resources
permissions
deadlines
dependencies
risk
success criteria
```

## 40. Plan validation

Before execution:

```text
goal valid?
capabilities available?
permissions possible?
resources available?
risks acceptable?
verification possible?
```

## 41. Planning is not execution

The Brain should not assume that generating a plan means the plan succeeded.

Execution is delegated to the runtime.

## 42. Observe–act–verify loop

```text
plan
 ↓
execute one or more actions
 ↓
observe result
 ↓
verify
 ↓
update world state
 ↓
continue/replan
```

## 43. Dynamic replanning

Plans are hypotheses about the future.

The Brain should replan when reality differs materially from expectations.

## 44. Failure handling

The Brain receives structured failure categories from the runtime.

It can then choose:

```text
retry
alternative tool
alternative plan
ask user
wait
abandon goal
```

## 45. Retry discipline

The Brain should not repeatedly perform identical failed actions without new information.

## 46. Stuck detection

Repeated failure patterns should transition a goal to a blocked state.

## 47. Capability discovery

The Brain asks the capability registry for semantic requirements.

Example:

```text
Need: "extract text from image"
```

The registry resolves an OCR capability.

## 48. Capability gap reasoning

If no capability exists, the Brain can reason about alternatives.

```text
Need OCR
 ↓
OCR unavailable
 ↓
Can local vision model perform equivalent task?
 ↓
Yes → use alternative
No → capability-gap state
```

## 49. Self-created capability

For novel needs, the Brain may propose creating a tool.

It should specify:

```text
required behavior
inputs
outputs
permissions
dependencies
verification
```

The Execution subsystem performs validation and activation.

## 50. Tool calling

Tool calls should be structured.

```text
capability
arguments
expected result
verification requirement
```

## 51. Tool-call reasoning

The Brain should determine whether a tool is necessary rather than invoking tools reflexively.

## 52. Tool-call chaining

A task can involve multiple tools.

```text
search
 ↓
parse
 ↓
compare
 ↓
calculate
 ↓
write result
```

## 53. Tool-call parallelism

Independent tool calls can be issued together.

## 54. Tool-result compression

Large results should be stored externally and summarized before returning to the Brain.

## 55. Source-aware reasoning

Every important external fact should retain provenance.

## 56. Hallucination prevention

The Brain should use a layered approach:

```text
retrieve
 ↓
source attribution
 ↓
confidence
 ↓
reason
 ↓
verify when needed
 ↓
answer
```

No architecture can guarantee zero hallucinations, but this greatly reduces unsupported claims.

## 57. Retrieval-before-assertion policy

For domains where factual precision matters, the Brain can be required to retrieve authoritative information before asserting facts.

## 58. Calculation-before-guessing

Arithmetic should be delegated to deterministic tools rather than generated from intuition.

## 59. Current-state verification

Questions about live state should query the relevant source rather than relying on memory.

## 60. Memory correction

If retrieved memory conflicts with current verified information, the Brain should mark the old memory stale or contradicted rather than silently overwriting history.

## 61. Self-monitoring

The Brain should maintain:

```text
what I know
what I inferred
what I do not know
what I need to verify
what I am currently doing
```

## 62. Metacognitive checks

Before important responses/actions:

```text
Did I understand the request?
Do I have required evidence?
Am I confusing inference with fact?
Do I have permission?
Is the action reversible?
Can I verify success?
```

## 63. Confidence is not truth

LLM confidence estimates are signals, not proof.

Verification should dominate confidence when the task permits verification.

## 64. Reasoning trace policy

Internal chain-of-thought should not be treated as a durable memory or audit record by default.

Instead store concise structured decisions:

```text
decision
reason category
sources
constraints
confidence
outcome
```

## 65. Decision ledger

Important decisions can be recorded as structured records.

This enables later explanation without retaining private hidden reasoning verbatim.

## 66. Self-explanation

When asked why an action occurred, the system can explain from the decision ledger, goal state, policy, and tool records.

## 67. Personality separation

Personality should not determine factual state or permissions.

It is a presentation layer around the cognitive system.

## 68. Moshi relationship

Moshi is the Mouth.

The Brain generates semantic response content and interaction intent.

Moshi converts appropriate content into speech.

```text
Brain → response content → Moshi → audio
```

## 69. Speech interruption

If the user speaks while Moshi is talking:

```text
Ear detects speech
 ↓
interrupt event
 ↓
Moshi playback can stop
 ↓
Brain receives new input
```

The current goal is not automatically cancelled unless policy decides it should be.

## 70. Offline mode

The Brain should have a local capability profile.

When internet disappears:

```text
network state = offline
 ↓
capability registry filters online tools
 ↓
local tools/models remain available
 ↓
Brain replans using local capabilities
```

## 71. Offline degradation

The assistant should clearly distinguish:

```text
I know this locally
I can infer this
I cannot verify this because the network is unavailable
```

## 72. Local-first planning

When both local and online capabilities can satisfy a task, the Brain can prefer local execution according to policy.

## 73. Network restoration

When connectivity returns, the system can reconcile queued work and refresh stale knowledge.

## 74. Background cognition

The Brain may perform bounded background tasks such as:

- organizing memories;
- preparing summaries;
- checking goals;
- detecting unresolved tasks;
- learning capability patterns.

## 75. Background cognition limits

Background cognition should stop or throttle under resource pressure.

## 76. Sleep/consolidation mode

During idle periods the system can:

```text
compress memories
update indexes
analyze failures
prepare caches
check capability health
```

This is analogous to offline cognitive consolidation rather than continuous thinking.

## 77. Brain activation triggers

The Brain can be activated by:

```text
user input
important sensor event
application event
scheduled goal
tool result
memory event
system alert
self-monitoring trigger
```

## 78. Self-triggering

An assistant can trigger its own cognitive cycle through system events without a human message.

Example:

```text
Goal: monitor incoming mail
 ↓
mail adapter detects new message
 ↓
attention evaluates importance
 ↓
Brain activated
```

## 79. Self-trigger safety

Self-triggered cycles require budgets and cooldowns to prevent runaway loops.

## 80. Cognitive heartbeat

A lightweight scheduler can periodically evaluate whether any goals or system conditions require attention.

The heartbeat should be deterministic and cheap; it does not require an LLM call every tick.

## 81. Event queue

All cognitive triggers enter an event queue with:

```text
priority
time
source
payload reference
confidence
expiration
```

## 82. Event deduplication

Repeated equivalent events should be coalesced.

## 83. Event aging

Low-priority events can expire or be summarized rather than consuming unlimited queue space.

## 84. User attention protection

The assistant should distinguish:

```text
must interrupt
should notify later
background
ignore
```

## 85. Long-running goals

A long-running goal is represented persistently outside the LLM context.

The Brain is invoked for individual decision cycles.

## 86. Context reconstruction

When the Brain wakes later:

```text
goal state
+ latest events
+ relevant memories
+ active constraints
+ previous verified results
= reconstructed cognitive context
```

This prevents long-running tasks from depending on a single giant context window.

## 87. Multi-goal management

The Brain can reason over multiple goals, but the Goal Manager maintains their persistent state and priority.

## 88. Goal conflicts

When goals conflict, the Brain evaluates:

- priority;
- deadline;
- user preference;
- resource constraints;
- reversibility;
- expected benefit.

## 89. Goal interruption

A higher-priority goal can temporarily interrupt a lower-priority one.

## 90. Goal resumption

Interrupted goals retain state outside the context window and can be resumed later.

## 91. Proactive research

The Brain can gather additional information when it predicts that doing so will materially help the user's likely next step.

However, research should be bounded by:

```text
relevance
cost
privacy
network use
user preference
```

## 92. Information discard

Temporary research that is not useful can be discarded from working context while retaining only valuable derived knowledge or source references.

## 93. Knowledge acquisition

The Brain can propose storing new information in semantic memory when it is:

- stable;
- useful;
- sufficiently verified;
- relevant to future tasks.

## 94. Learning from user behavior

The Brain can learn preferences from repeated behavior, but learned preferences remain probabilistic unless explicitly confirmed.

## 95. Preference confirmation

If a learned preference materially affects future behavior, the assistant can ask the user to confirm it.

## 96. Behavior adaptation

The assistant can adapt:

- response detail;
- preferred tools;
- workflow order;
- notification behavior;
- local-vs-online choices;
- presentation style.

## 97. Skill learning

Repeated successful workflows can become reusable procedural skills.

## 98. Failure learning

Repeated failures can create avoidance rules or capability recommendations.

## 99. No self-corruption through learning

Learning candidates pass through validation before becoming durable system policy.

## 100. Policy hierarchy

The Brain operates under policies that should be external to the LLM weights.

```text
system safety
 > user-defined policies
 > learned preferences
 > contextual heuristics
 > LLM suggestion
```

Exact precedence is configurable, but safety/policy enforcement must not depend on model obedience alone.

## 101. Brain cannot override policy

If the LLM reasons that an action would be useful but policy denies it, the policy wins.

## 102. Capability limitations

The Brain should have access to current capability metadata rather than relying on training knowledge about installed tools.

## 103. Environment awareness

The Brain should know:

```text
OS
hardware
available models
available sensors
network state
installed tools
resource pressure
```

## 104. Resource-aware reasoning

Under high resource pressure, the Brain can:

- reduce reasoning depth;
- use smaller models;
- postpone background work;
- reduce visual/audio processing;
- unload idle models.

## 105. Graceful cognitive degradation

If the large Brain model is unavailable, a smaller local reasoning model can provide reduced functionality rather than total failure.

## 106. Brain model abstraction

The rest of Cognitive OS should not depend on a specific LLM provider.

The Brain interface should support interchangeable models.

## 107. Model selection

A model router can select among local models according to:

```text
task complexity
latency
resource availability
privacy
offline status
quality requirement
```

## 108. Model fallback

```text
primary Brain unavailable
 ↓
secondary local model
 ↓
small emergency model
 ↓
deterministic fallback where possible
```

## 109. Brain/Moshi independence

Moshi can continue speaking even if the main Brain temporarily fails, using predefined/emergency interaction modes where appropriate.

Conversely, the Brain can continue processing without speech output.

## 110. Emergency conversational mode

When cognitive resources are constrained, the system can fall back to a lightweight local conversational mode.

The user should not be given fabricated claims about unavailable capabilities.

## 111. Planning horizon

Plans should be generated at the shortest useful horizon and extended when required.

This reduces unnecessary speculative work.

## 112. Branching plans

For uncertain tasks, the Brain can maintain alternative hypotheses instead of prematurely committing to one.

## 113. Expected-value reasoning

When several actions are possible, the Brain can compare:

```text
expected benefit
probability of success
cost
risk
reversibility
information gained
```

## 114. Information-gathering actions

Sometimes the best next action is not to execute the final task but to gather information that reduces uncertainty.

## 115. Exploration versus exploitation

The Brain can balance:

```text
use known reliable capability
vs
try potentially better/new capability
```

Exploration should be more constrained for high-risk tasks.

## 116. Self-questioning

The Brain can internally test alternative interpretations, but should not endlessly deliberate.

A deliberation budget terminates the cycle.

## 117. Decision threshold

When evidence is insufficient, the Brain can:

```text
ask user
retrieve more data
choose safest reversible action
wait
```

## 118. Ambiguity handling

If multiple interpretations lead to materially different actions, clarification is preferred over guessing.

## 119. Low-risk ambiguity

For harmless reversible tasks, the Brain may choose a reasonable default when asking would create more friction than value.

## 120. High-risk ambiguity

For irreversible, privacy-sensitive, financial, or consequential actions, clarification or approval is preferred.

## 121. Conversation management

The Brain maintains conversational continuity through state and memory rather than keeping every prior turn in active context.

## 122. Topic tracking

The Brain can maintain active topics and relationships between them.

## 123. Topic transition

New user input can:

```text
continue current topic
switch topic
interrupt current task
create new goal
```

## 124. Referential understanding

The Brain uses recent context plus memory to resolve:

```text
it
that
there
same one
previous file
the project
```

## 125. User correction

If the user corrects the Brain, the current state should be updated immediately and conflicting inference downgraded.

## 126. Self-correction

When new evidence contradicts a prior answer, the Brain should explicitly revise the state and, when relevant, correct the user.

## 127. Error transparency

The assistant should distinguish:

```text
I was wrong
I was uncertain
I lacked information
The external system failed
The tool returned contradictory information
```

## 128. No fabricated execution

The Brain must never claim that a tool action happened unless the execution layer reports success or a verified equivalent.

## 129. No fabricated perception

The Brain must never claim to have seen/heard something unless the relevant perception subsystem supplied evidence.

## 130. No fabricated memory

The Brain should not invent prior conversations or personal facts when retrieval does not find them.

## 131. Cognitive provenance

For significant outputs, the system can retain:

```text
input event
retrieved context
sources
actions
verification
final outcome
```

## 132. Brain API contract

Conceptually:

```text
Brain.process(event, state, context, capabilities)
    → cognitive_decision
```

A decision may contain:

```text
goal_updates
actions
memory_requests
attention_updates
user_response
follow_up_triggers
confidence
uncertainties
```

## 133. Deterministic outer loop

The runtime around the LLM should be deterministic where possible.

The LLM supplies semantic decisions; the system enforces lifecycle and policy.

## 134. Brain as a bounded decision engine

This is more reliable than treating the LLM as an unrestricted autonomous process.

## 135. Cognitive cycle example

```text
User says:
"Find that document we discussed yesterday."

Ear → speech text
 ↓
Brain interprets request
 ↓
context policy identifies historical reference
 ↓
Memory retrieval
 ↓
Brain resolves candidate documents
 ↓
Capability registry finds file search capability
 ↓
Execution runtime searches
 ↓
Results verified
 ↓
Brain selects best match
 ↓
Moshi speaks result
```

## 136. Proactive example

```text
New important email arrives
 ↓
Mail adapter emits event
 ↓
Attention scores importance
 ↓
Goal/interrupt policy evaluates urgency
 ↓
Brain activated
 ↓
Brain retrieves relevant context
 ↓
Brain decides whether to interrupt user
 ↓
Moshi notifies user if required
```

## 137. Offline example

```text
Power remains but internet disappears
 ↓
network state changes
 ↓
capability registry marks online tools unavailable
 ↓
Brain receives state update
 ↓
local model + memory + local tools remain active
 ↓
Moshi continues conversation
```

## 138. Self-trigger example

```text
Goal: remind user about unfinished task
 ↓
heartbeat notices deadline approaching
 ↓
attention raises priority
 ↓
Brain evaluates current user state
 ↓
Brain decides whether interruption is appropriate
 ↓
Moshi delivers reminder
```

## 139. Missing-tool example

```text
User asks for unsupported operation
 ↓
Brain identifies capability requirement
 ↓
registry says unavailable
 ↓
Brain checks alternatives
 ↓
no suitable local alternative
 ↓
capability-gap workflow
 ↓
assistant tells user what is missing
 ↓
optional skill creation/acquisition
 ↓
validated skill registered
 ↓
Brain retries task
```

## 140. Main architecture

```text
                       ┌──────────────────────┐
                       │   PREfrontal BRAIN   │
                       │  reasoning/planning  │
                       └──────────┬───────────┘
                                  │
        ┌─────────────────────────┼────────────────────────┐
        │                         │                        │
        ▼                         ▼                        ▼
   Memory System             Goal Manager            Attention
        │                         │                        │
        └─────────────────────────┼────────────────────────┘
                                  │
                           Capability Need
                                  │
                                  ▼
                         Execution Runtime
                                  │
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
              Tools             Skills            OS/devices
                │                 │                 │
                └─────────────────┼─────────────────┘
                                  │
                              Verification
                                  │
                                  ▼
                                Brain

Sensors → Perception → Event Fusion → Attention → Brain
Brain → semantic response → Moshi → user
```

## 141. The central design answer

The assistant does not need one enormous LLM to perform every cognitive function.

The Brain is the **central semantic decision maker**. Deterministic algorithms, small models, databases, perception models, schedulers and execution systems perform specialized work more efficiently and reliably.

The Brain coordinates them through explicit contracts.

## 142. Why this architecture scales

New capabilities can be added without retraining the Brain because the Brain discovers them through the capability registry.

New memory implementations can be added without changing the Brain's conceptual interface.

New sensor types can register as perception sources.

New LLMs can replace the Brain if they satisfy the Brain interface.

New speech engines can replace Moshi while preserving the semantic response interface.

## 143. Why this architecture survives offline conditions

The Brain is not dependent on internet services for every cognitive cycle.

Local models, memory, deterministic tools, sensors and execution remain available.

Only capabilities whose information or execution depends on the network degrade.

## 144. Why this architecture reduces hallucination

Hallucination prevention is distributed across the system:

```text
Memory provenance
+ source authority
+ deterministic tools
+ execution verification
+ explicit uncertainty
+ retrieval policies
+ capability metadata
+ external state verification
+ decision budgets
```

The LLM is therefore not asked to remember or enforce everything by itself.

## 145. Final principles

1. The Brain is the central semantic decision maker, not the whole OS.
2. Context is temporary; memory is persistent.
3. Goals persist outside the LLM context.
4. Events can activate cognition without user messages.
5. Proactive behavior is bounded by utility and resource budgets.
6. The Brain distinguishes facts, observations, inferences and hypotheses.
7. Important claims can require retrieval and verification.
8. The Brain never claims execution without execution-layer evidence.
9. The Brain never claims perception without perception evidence.
10. The Brain never fabricates memory.
11. Tools are discovered semantically through the capability registry.
12. Execution and permissions remain outside the LLM.
13. New skills can be acquired and hot-plugged after validation.
14. Large reasoning models are used where reasoning is actually needed.
15. Small models and deterministic algorithms handle specialized work.
16. Offline capability is treated as a first-class operating mode.
17. Long-running cognition is represented as persistent goals plus event-driven cycles.
18. The system can interrupt itself, but only through bounded triggers and policies.
19. User attention is treated as a scarce resource.
20. The Brain can replan whenever verified reality differs from its expectations.
21. No single LLM failure should collapse the assistant.
22. The entire architecture remains model-provider independent.

## 146. Final mental model

```text
                 THE COGNITIVE OS

       PERCEIVE → REMEMBER → THINK → DECIDE
             ↑                     ↓
             └────── LEARN ← VERIFY
                                  ↓
                              EXECUTE
                                  ↓
                              OBSERVE
                                  ↓
                                REPLAN
```

The Prefrontal Brain is therefore the **orchestrating intelligence**, while the rest of Cognitive OS supplies perception, memory, attention, goals, execution, safety, speech and persistence. This is the architecture that allows the assistant to behave like a complete local-first operating environment rather than a chatbot with tools.