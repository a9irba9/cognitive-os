# Cognitive OS — Attention Cortex / Salience & Interruption Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Attention Cortex is the Cognitive OS layer that decides **what deserves processing now, what can wait, what should interrupt the current task, and what should remain quietly monitored**.

It is not the Brain and it is not a single LLM. It is a fast attention-management system combining deterministic algorithms, event scoring, lightweight models, memory metadata, goals, and—when necessary—the Brain's reasoning.

Its central problem is:

> The assistant may receive far more information than it can deeply process.

Therefore the system must continuously allocate limited cognitive resources to the most important information.

## 2. Why attention is necessary

The Cognitive OS may simultaneously receive:

- user speech;
- background speech;
- application notifications;
- email;
- messages;
- camera events;
- screen changes;
- sounds;
- timers;
- calendar events;
- tool results;
- memory retrieval candidates;
- autonomous task events;
- failures;
- safety events.

Sending all of this to the Brain would waste compute and destroy context quality.

## 3. Core principle

```text
Sensors / events
      ↓
cheap filtering
      ↓
salience estimation
      ↓
attention policy
      ↓
local handling OR Brain wake
```

## 4. Attention is not deletion

A low-attention event should normally be **deprioritized**, not necessarily destroyed.

The system should preserve enough information to retrieve it later when needed.

## 5. Attention versus memory

These are different functions.

```text
Attention = should I process this now?
Memory    = should I retain this for later?
```

An event can be:

```text
low attention + high memory value
```

Example:

A non-urgent email from an important client may not interrupt the current task, but should remain indexed in memory.

## 6. Attention versus priority

Priority is one input to attention, not the entire mechanism.

Attention combines:

- urgency;
- relevance;
- user goals;
- current task;
- novelty;
- importance;
- confidence;
- emotional/contextual significance where appropriate;
- source reliability;
- safety impact;
- deadlines;
- persistence;
- interruption cost.

## 7. The attention budget

The assistant has limited compute, memory bandwidth, model context, GPU time, and user attention.

Attention should therefore be treated as a resource budget.

## 8. Multi-level attention

Recommended levels:

```text
L0 — ignored/noise
L1 — background monitoring
L2 — indexed/remembered
L3 — active processing
L4 — Brain review
L5 — immediate interruption
L6 — emergency
```

These levels are dynamic, not hard-coded labels for every event.

## 9. Continuous attention is required

The system must not make the mistake of saying:

```text
"I am currently busy, therefore I stop watching everything."
```

Instead:

```text
busy Brain
+ lightweight peripheral monitoring
```

continues.

## 10. The problem of missed important events

Suppose the user is deeply engaged in a task and an important email arrives.

If the assistant has no attention mechanism, it may miss it entirely.

The solution is **continuous low-cost surveillance plus escalation**.

## 11. Peripheral monitoring

Each sensor should perform cheap local detection.

Examples:

```text
Ear → speech/noise/change detector
Eye → scene/UI/change detector
Email watcher → metadata classifier
Calendar watcher → deadline detector
Tools → failure detector
```

The expensive Brain is not required for every event.

## 12. Salience score

Every event can receive a dynamic salience estimate.

Conceptually:

```text
Salience =
  urgency
+ goal relevance
+ user importance
+ novelty
+ consequence
+ safety
+ deadline pressure
+ confidence
- interruption cost
```

The exact formula should be configurable and learned over time.

## 13. Do not rely on one score

A single scalar can hide important distinctions.

The system should preserve the underlying factors.

Example:

```text
urgency = high
relevance = medium
confidence = high
safety = low
```

## 14. Event envelope

Every event should enter the attention system with structured metadata.

```text
Event {
  event_id,
  source,
  timestamp,
  payload_reference,
  confidence,
  urgency,
  novelty,
  relevance_candidates,
  safety_class,
  expiration,
  provenance
}
```

## 15. Source types

Examples:

```text
USER
EAR
EYE
EMAIL
CALENDAR
FILE_SYSTEM
NETWORK
TOOL
TIMER
SYSTEM
SECURITY
```

## 16. Source trust

Not every source deserves equal confidence.

A verified system event may be more trustworthy than an uncertain acoustic classification.

## 17. Confidence-aware attention

Low-confidence events should generally avoid expensive escalation unless their potential consequence is high.

Example:

```text
possible smoke alarm
confidence = 0.35
potential consequence = extreme
```

should still receive attention.

## 18. Expected-loss principle

Attention should consider:

```text
expected harm of ignoring
```

rather than merely probability.

## 19. Important but uncertain events

A low-confidence event with severe possible consequences should enter a verification path.

```text
possible emergency
 ↓
secondary sensor check
 ↓
if confirmed → immediate escalation
```

## 20. Sensor fusion

Eye and Ear should be able to reinforce each other.

Example:

```text
Ear: unusual crash sound
Eye: object appears fallen
```

Combined salience is greater than either observation alone.

## 21. Contradictory sensors

If sensors disagree, the event should retain uncertainty rather than forcing a false conclusion.

## 22. Attention state

Each event should have an attention state:

```text
UNSEEN
OBSERVED
QUEUED
MONITORING
PROCESSING
ESCALATED
RESOLVED
EXPIRED
DISMISSED
```

## 23. Attention queue

The Attention Cortex maintains prioritized queues rather than one giant event stream.

Recommended queues:

```text
emergency
interrupt
interactive
background
memory
maintenance
```

## 24. Priority aging

A low-priority event that remains unresolved may gradually gain attention.

This prevents starvation.

## 25. Example

A background system problem appears repeatedly.

Instead of remaining forever low priority:

```text
repeated failure
 ↓
novelty decreases
but persistence increases
 ↓
salience rises
```

## 26. Deadline escalation

An event approaching a deadline should automatically gain attention.

## 27. Example

```text
Meeting in 2 hours → low urgency
Meeting in 10 minutes → high urgency
Meeting starting now → interrupt
```

## 28. User-specific importance

The assistant should learn that certain people, systems, projects, or event types matter more to the user.

## 29. Important sender model

Email attention can use signals such as:

- sender identity;
- relationship/history;
- subject;
- deadline;
- project association;
- previous user behavior;
- explicit user preferences.

## 30. Important email while busy

The assistant should not simply say:

```text
busy → ignore email
```

Instead:

```text
email arrives
 ↓
cheap classification
 ↓
importance estimate
 ↓
if urgent/high consequence → interrupt policy
otherwise → queue/index
```

## 31. Emergency classification

Emergency handling should be based on **potential consequence**, not only confidence.

## 32. Emergency verification

Where possible, verify with another source before interrupting the user.

## 33. Emergency override

Certain classes of events may override ordinary task priorities.

Examples can include:

- explicit emergency signals;
- security alerts;
- critical system failures;
- user-defined urgent contacts;
- safety-related sensor events.

Exact categories should be configurable by the user.

## 34. No arbitrary emergency claims

The Brain must not invent that something is an emergency simply because it sounds important.

The Attention layer should expose evidence and confidence.

## 35. User attention is itself scarce

The assistant must avoid becoming annoying.

A system that interrupts constantly is not intelligent.

## 36. Interruption cost

Every interruption has a cost.

The cost depends on:

- current task;
- current conversation state;
- cognitive effort;
- timing;
- user preferences;
- whether the interruption can wait.

## 37. Interruption threshold

An event should interrupt only when:

```text
value of immediate attention
>
value lost by interruption
```

subject to safety overrides.

## 38. Soft interruption

Some events should not fully interrupt.

Examples:

- subtle UI indicator;
- queued spoken notice;
- notification after the current sentence;
- summary when the task finishes.

## 39. Hard interruption

A hard interruption stops the current interactive behavior when policy allows.

Example:

```text
Moshi speaking
 ↓
critical event
 ↓
stop speech
 ↓
notify user
```

## 40. Deferred interruption

Some events should wait for a natural boundary.

Example:

```text
assistant explaining a complex answer
 ↓
normal notification arrives
 ↓
wait until answer completes
 ↓
notify
```

## 41. Interruption windows

The Cerebellum can expose natural boundaries such as:

- end of speech sentence;
- end of tool operation;
- end of paragraph;
- user idle period.

## 42. Attention arbitration

Multiple important events may arrive simultaneously.

The Attention Cortex must arbitrate them.

## 43. Example

At the same moment:

```text
email arrives
calendar reminder
Eye detects movement
tool fails
```

The system ranks them rather than forwarding all four to the Brain.

## 44. Attention compression

Several related events should be combined.

Example:

```text
10 notifications from the same application
```

becomes:

```text
"10 new notifications from X"
```

## 45. Event deduplication

Repeated identical observations should not repeatedly wake the Brain.

## 46. Debouncing

Rapid sensor changes should be stabilized before escalation.

Example:

```text
UI changed 15 times in 200 ms
```

may become one meaningful UI-change event.

## 47. Persistence

Attention should track whether an event is still present.

## 48. Example

A loud noise lasting 100 ms is different from continuous abnormal noise lasting 20 seconds.

## 49. Novelty decay

A persistent known event should generally become less novel over time.

But repeated recurrence may increase importance.

## 50. Relevance decay

An event unrelated to the current task can be deprioritized unless it has independent importance.

## 51. Goal relevance

Every active goal can contribute relevance to incoming events.

```text
Goal: prepare presentation
Event: new presentation file
→ high relevance
```

## 52. Multi-goal attention

The assistant may have multiple concurrent goals.

Attention must score events against all active goals.

## 53. Goal conflict

An event may be relevant to multiple goals.

The Goal Manager resolves the strategic conflict; Attention provides the evidence.

## 54. User-specific priority

The user can define preferences such as:

```text
family → interrupt
work email → queue unless urgent
security → interrupt
social notifications → batch
```

But the system should also learn patterns rather than requiring every rule to be manually hard-coded.

## 55. Learned attention policy

A learned model can predict whether the user historically:

- opens;
- responds;
- dismisses;
- postpones;
- interrupts work for;
- ignores

certain event types.

## 56. Learning boundary

Learning should influence ranking, not silently override explicit user rules or safety policies.

## 57. Explicit rule precedence

Recommended order:

```text
safety constraints
 ↓
explicit user rules
 ↓
active goal constraints
 ↓
learned preference
 ↓
default attention policy
```

## 58. Attention feedback

After an event is surfaced, observe the user's response.

Example:

```text
assistant interrupts
 ↓
user immediately dismisses
```

This is evidence that similar future events may deserve less attention.

## 59. Negative learning

Repeated false interruptions should lower future salience for similar events.

## 60. Positive learning

Repeated user engagement can increase future salience.

## 61. Exploration versus exploitation

The assistant should occasionally test uncertain attention assumptions rather than becoming permanently biased by early observations.

## 62. Avoiding attention collapse

The system must not learn:

```text
user ignored 3 notifications
→ user never wants notifications
```

It should retain context and uncertainty.

## 63. Attention model architecture

A practical architecture can combine:

```text
Deterministic filters
+
small classifiers
+
embeddings
+
metadata rules
+
lightweight ranking model
+
Brain reasoning for ambiguous/high-value cases
```

## 64. Why not use the Brain for everything?

Because attention decisions occur continuously and frequently.

A large model for every event would be expensive and slow.

## 65. Why use an LLM sometimes?

Certain events require semantic interpretation.

Example:

```text
"This email sounds like it might require action before Friday."
```

A lightweight semantic model or Brain may be useful.

## 66. Hierarchical attention

Use progressively expensive processing:

```text
Stage 0: deterministic
Stage 1: tiny model
Stage 2: multimodal/light semantic model
Stage 3: Brain
```

## 67. Stage 0 examples

- timestamp checks;
- sender allowlists;
- file extension checks;
- sound energy;
- motion detection;
- known application events;
- deadlines.

## 68. Stage 1 examples

- speech/non-speech;
- object category;
- notification type;
- basic email classification;
- anomaly detection.

## 69. Stage 2 examples

- semantic email importance;
- scene interpretation;
- cross-modal event matching;
- intent clues.

## 70. Stage 3 examples

The Brain handles:

- ambiguous significance;
- conflicting evidence;
- strategic action;
- user-specific reasoning;
- deciding what to do next.

## 71. Attention packets

The Brain should receive compact **Attention Packets**, not raw sensor streams.

Example:

```text
AttentionPacket {
  event_summary,
  evidence_refs,
  salience_factors,
  confidence,
  recommended_urgency,
  active_goal_matches,
  possible_actions
}
```

## 72. Evidence references

Large raw media should remain outside the Brain context.

The Brain can request the original evidence when needed.

## 73. Example

Instead of sending 30 seconds of audio:

```text
"Repeated sharp impact sound detected at 09:14:21; confidence 0.81."
```

The Brain can request the audio segment if necessary.

## 74. Attention-driven retrieval

Attention can request memory retrieval when an event appears related to past context.

## 75. Example

```text
Email from client X
 ↓
Attention finds project association
 ↓
Memory retrieval
 ↓
previous relevant project context
```

## 76. Important old memory

An old conversation may have low immediate attention but high retrieval value.

It should remain searchable.

## 77. Vector memory relationship

The user's historical conversation data can be compressed into embeddings plus structured metadata.

This supports retrieval without keeping every historical message in the active context.

## 78. Memory trigger

The Attention/Memory layer should identify when an event may benefit from historical context.

## 79. Brain does not need to remember to search

This addresses a key failure mode.

The architecture should not depend solely on the LLM remembering the instruction:

```text
"search memory"
```

The runtime should automatically supply relevant memory candidates when configured triggers match.

## 80. Mandatory retrieval hooks

Certain domains can have automatic retrieval hooks.

Examples:

```text
person mentioned → people memory
project mentioned → project memory
file mentioned → file index
past decision referenced → decision memory
```

## 81. Retrieval guardrails

Automatic retrieval should be bounded by:

- relevance;
- privacy;
- permissions;
- freshness;
- confidence;
- context budget.

## 82. Attention and hallucination prevention

Attention should not manufacture facts.

Every escalated event should carry provenance.

## 83. Unknown state

If evidence is insufficient:

```text
unknown
```

should remain a valid state.

## 84. No forced interpretation

The system should not turn:

```text
possible person
```

into:

```text
Anirban is standing there
```

without identity evidence.

## 85. Visual attention

The Eye should continuously maintain a lightweight scene-change representation.

## 86. Foveated processing

Only visually important regions receive expensive analysis.

```text
whole screen
 ↓
change regions
 ↓
interesting region
 ↓
OCR/object/semantic model
```

## 87. Auditory attention

The Ear should similarly separate:

```text
speech
assistant speech
background sound
anomalous sound
environmental sound
```

## 88. Voice-source separation

Multiple voices may exist simultaneously.

The Ear should preserve speaker/source hypotheses rather than assuming every detected speech segment belongs to the user.

## 89. User voice priority

The user's voice should receive elevated attention when confidently detected.

## 90. Assistant echo suppression

Moshi's output should be marked as assistant-generated audio so the Ear can suppress or discount it.

## 91. Unknown speaker

Unknown speech can remain background unless its content or acoustic properties make it salient.

## 92. Multiple simultaneous events

The system must support parallel observation.

Attention is a routing mechanism, not a single-threaded sensory queue.

## 93. Event grouping

Related events should be grouped into episodes.

Example:

```text
crash sound
+ visual object falling
+ application notification
```

becomes one episode with multiple evidence sources.

## 94. Episode model

```text
Episode {
  episode_id,
  events[],
  time_window,
  sources[],
  confidence,
  salience,
  status
}
```

## 95. Why episodes matter

Human-like interpretation often depends on a sequence, not one isolated event.

## 96. Temporal reasoning

Attention should consider:

```text
what happened just before?
what is happening now?
is it continuing?
what happened afterward?
```

## 97. Attention hysteresis

Avoid rapidly switching between competing attention targets.

Example:

```text
A high-priority task
↕
slightly higher-priority notification
```

should not cause constant oscillation.

## 98. Hysteresis rule

Require a meaningful score advantage or explicit override before switching focus.

## 99. Focus lock

The Brain may declare a temporary focus lock.

Example:

```text
complex reasoning task
```

During the lock, only high-salience events interrupt.

## 100. Focus lock is not blind mode

Peripheral monitoring continues.

## 101. Attention windows

The user may configure times when certain classes of events are allowed or forbidden to interrupt.

## 102. Quiet mode

The assistant can batch low-priority events.

## 103. Critical exceptions

Quiet mode should still permit configured critical classes.

## 104. Attention budget allocation

The system can allocate compute budgets such as:

```text
interactive: 50%
background: 20%
vision: 10%
audio: 10%
maintenance: 10%
```

These are examples, not fixed values.

## 105. Dynamic budgets

When the user becomes active:

```text
interactive budget ↑
background budget ↓
```

## 106. Idle-time opportunism

When the user is idle, the system can process deferred memory indexing, model preparation, or low-priority analysis.

## 107. Resource-aware attention

Attention should consider current CPU/GPU/RAM conditions.

## 108. Degraded mode

If resources become constrained:

```text
Brain reasoning frequency ↓
vision depth ↓
background processing ↓
```

while critical monitoring remains active.

## 109. Safety floor

Some monitoring must remain active regardless of resource pressure, subject to hardware capability.

## 110. Failure mode

If the Brain crashes, the Attention Cortex should continue basic event collection and queue critical events.

## 111. Brain recovery

When the Brain returns, it receives a compact backlog of significant events.

## 112. Attention backlog

The backlog should not contain unlimited raw history.

It should contain:

```text
critical events
unresolved events
high-value summaries
memory references
```

## 113. Event expiration

Events can expire when they are no longer useful.

Example:

```text
"new notification count: 2"
```

may become obsolete once notifications are read.

## 114. Durable event retention

Events with long-term significance can be handed to Memory for durable storage.

## 115. Attention-to-memory handoff

```text
Event
 ↓
Attention
 ↓
important enough to remember?
 ↓ yes
Memory
```

## 116. Attention-to-goal handoff

If an event suggests a new task:

```text
Event
 ↓
Attention
 ↓
Goal candidate
 ↓
Goal Manager / Brain
```

## 117. Example

Email says:

```text
"Please send the revised proposal by tomorrow."
```

Attention detects a likely actionable request.

Brain/Goal Manager decides whether it should become a goal.

## 118. No automatic commitment

Detecting an action request does not automatically authorize executing it.

## 119. Attention-to-tool handoff

Attention should not directly select arbitrary tools for side effects.

It can provide:

```text
candidate capability
```

The Brain/Tool Router makes the final strategic choice.

## 120. Attention-triggered autonomous behavior

This solves the question:

> How can the assistant trigger itself if it needs to?

The runtime does not require an external user message.

```text
sensor/event
 ↓
Attention
 ↓
threshold crossed
 ↓
Brain wake request
 ↓
Brain reasons
 ↓
action
```

## 121. Wake reasons

Every autonomous wake should have an explicit reason.

Examples:

```text
URGENT_EVENT
GOAL_DEADLINE
TASK_FAILURE
USER_ACTIVITY
NEW_RELEVANT_INFORMATION
SCHEDULED_EVENT
SAFETY_EVENT
```

## 122. Wake suppression

Repeated equivalent wake requests should be merged.

## 123. Wake budget

The system should limit unnecessary autonomous Brain activations.

## 124. Brain wake contract

```text
WakeRequest {
  reason,
  evidence_refs,
  priority,
  deadline,
  related_goal_ids,
  recommended_context
}
```

## 125. Brain response

The Brain can return:

```text
ACT
MONITOR
DEFER
DISMISS
ASK_USER
CREATE_GOAL
ESCALATE
```

## 126. Attention remains active after Brain response

The system continues monitoring whether the decision achieved the intended outcome.

## 127. Closed-loop attention

```text
observe
 ↓
prioritize
 ↓
reason
 ↓
act
 ↓
observe result
 ↓
re-evaluate
```

## 128. Preventing runaway autonomy

The loop must have bounded conditions.

Every autonomous loop should specify:

```text
trigger
scope
maximum duration
resource budget
permission scope
termination condition
```

## 129. Loop termination

An autonomous task stops when:

- goal completed;
- deadline expired;
- user cancelled;
- resource budget exhausted;
- safety condition triggered;
- required capability unavailable;
- repeated failure threshold reached.

## 130. Attention and skill discovery

If an event requires a capability that does not exist, Attention can flag:

```text
capability gap
```

The Brain can then tell the user:

```text
"I can understand what needs to happen, but I don't currently have a tool that can perform it."
```

## 131. Skill creation

The Skill Manager can propose or create a new tool through the development pipeline.

Attention should not directly install arbitrary executable code.

## 132. Safe skill acquisition

A new skill should pass:

```text
specification
validation
sandbox test
permission review
installation
health check
```

## 133. Hot-plug capability

The OS should support registering a new skill without restarting the entire Cognitive OS where technically safe.

## 134. Capability registry update

After installation:

```text
new capability
 ↓
registry update
 ↓
Tool Router sees capability
 ↓
Brain can use it
```

## 135. Attention should detect capability mismatch

Example:

```text
user asks to control unavailable device
 ↓
Brain/tool registry
 ↓
capability missing
 ↓
Skill Manager
 ↓
user notified or skill acquisition proposed
```

## 136. Attention observability

The developer should be able to inspect:

```text
what was observed
what was ignored
why it was ignored
why it was escalated
what interrupted what
```

## 137. Explainability

The system should provide structured explanations, not expose private chain-of-thought.

Example:

```text
Event was escalated because:
- sender marked important
- deadline within 30 minutes
- active project matched
```

## 138. False-positive analysis

Every interruption can be logged for later tuning.

## 139. False-negative analysis

Missed events are harder to discover, so the system should periodically evaluate monitoring coverage.

## 140. Attention audits

The system can report:

```text
high-value events detected
high-value events missed
false interruptions
average interruption latency
Brain wake rate
sensor processing cost
```

## 141. Benchmarking

Attention should be tested against scenarios such as:

- important email during deep work;
- irrelevant notification burst;
- background conversation;
- emergency-like sound;
- repeated UI changes;
- multiple simultaneous alerts;
- user interruption during speech;
- network failure during autonomous task.

## 142. Evaluation metrics

Key metrics:

```text
precision of interruptions
recall of important events
false interruption rate
missed-critical-event rate
Brain wake efficiency
average escalation latency
resource cost
```

## 143. Human preference metric

Ultimately measure:

```text
Did the assistant interrupt at the right time?
```

## 144. Attention tuning

The system should expose thresholds and policies for advanced users while keeping sane defaults.

## 145. Policy versioning

Attention policies should be versioned so behavior changes can be traced.

## 146. Policy rollback

If a new policy causes excessive interruptions, the previous version can be restored.

## 147. Privacy boundary

Attention should minimize exposure of sensitive content.

Cheap metadata analysis should happen locally whenever possible.

## 148. Local-first principle

The architecture should prefer local processing for:

- sensor filtering;
- basic OCR;
- speech detection;
- notification metadata;
- event classification;
- salience calculation;
- attention queueing.

## 149. Online escalation

Cloud/online processing should be used only when necessary and authorized.

## 150. Final architecture

```text
                    ┌──────────────────────────┐
                    │      SENSOR / EVENT       │
                    │ Eye • Ear • Email • OS   │
                    │ Calendar • Tools • Timer  │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │   CHEAP PERCEPTION       │
                    │ filters / detectors      │
                    │ tiny models / metadata   │
                    └────────────┬─────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │    ATTENTION CORTEX      │
                    │                          │
                    │ salience                 │
                    │ urgency                  │
                    │ relevance                │
                    │ novelty                  │
                    │ confidence               │
                    │ user importance          │
                    │ goal relevance           │
                    │ interruption cost        │
                    │ deadline pressure        │
                    └───────┬────────┬─────────┘
                            │        │
             low/medium    │        │ high/critical
                            │        │
                            ▼        ▼
                     ┌──────────┐  ┌──────────────┐
                     │ memory / │  │ wake request │
                     │ monitor  │  │ to Brain     │
                     └──────────┘  └──────┬───────┘
                                          │
                                          ▼
                               ┌──────────────────┐
                               │   MAIN BRAIN     │
                               │ reasoning        │
                               │ planning         │
                               │ decision         │
                               └────────┬─────────┘
                                        │
                                        ▼
                               Goal / Tool / Action
                                        │
                                        ▼
                               ┌──────────────────┐
                               │   CEREBELLUM     │
                               │ execution        │
                               │ timing           │
                               │ interruption     │
                               └────────┬─────────┘
                                        │
                                        ▼
                                world / Moshi / UI
                                        │
                                        ▼
                                  new observations
                                        │
                                        └──────────────► Attention
```

## 151. Design principles

1. Attention is continuous, even when the Brain is busy.
2. Low attention does not automatically mean deletion.
3. Memory and attention are separate systems.
4. The assistant should detect important events without requiring the Brain to inspect everything.
5. Cheap processing comes before expensive processing.
6. High-consequence uncertainty deserves verification.
7. Important email and similar events can interrupt according to salience and policy.
8. User-defined rules outrank learned preferences.
9. Safety constraints outrank ordinary preferences.
10. Attention should minimize unnecessary interruptions.
11. Multiple sensors should be fused into episodes when useful.
12. Raw sensor streams should remain outside the Brain context unless requested.
13. The Brain receives compact, provenance-rich Attention Packets.
14. Autonomous Brain activation must have an explicit wake reason.
15. Autonomous loops must be bounded.
16. The runtime should automatically trigger relevant memory retrieval rather than relying on the LLM to remember that retrieval exists.
17. Capability gaps should be detectable and reportable.
18. New skills should be added through controlled capability registration, not arbitrary self-installation.
19. Attention must remain functional during Brain failure where possible.
20. Resource pressure should reduce depth before eliminating critical monitoring.
21. Attention behavior should be measurable and tunable.
22. False positives and false negatives should both be evaluated.
23. Privacy-sensitive perception should remain local whenever practical.
24. The Attention Cortex is the bridge between **everything happening around the assistant** and **what the Cognitive OS actually chooses to care about right now**.
