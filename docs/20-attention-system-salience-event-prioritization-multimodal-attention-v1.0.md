# Cognitive OS — Attention System, Salience, Event Prioritization & Multimodal Attention v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Attention System determines **what deserves cognitive processing now**, without assuming that everything must pass through the main LLM.

Its design goal is not to imitate a single human spotlight. It is to provide a layered, fault-tolerant attention fabric across the assistant's Eyes, Ear, applications, messages, memory, timers, tools, and operating-system events.

## 2. Core principle

```text
Perception observes many streams.
Attention decides what deserves more processing.
Salience estimates importance.
Event storage prevents information from disappearing.
The Brain interprets selected material.
Goal/Action systems decide what to do.
```

## 3. The central problem

A single attention spotlight creates a dangerous failure mode:

> Important information arrives while the assistant is focused elsewhere.

Therefore the system must distinguish:

- **processing attention** — what receives expensive computation now;
- **monitoring attention** — what is watched cheaply in the background;
- **memory attention** — what is retained for later retrieval;
- **event attention** — what can trigger a future wake-up.

## 4. Attention is not deletion

Not receiving expensive attention must never mean that an event disappears.

```text
detected event
   ↓
recorded event
   ↓
cheap triage
   ↓
maybe deferred
   ↓
possibly escalated later
```

This is one of the most important architectural rules of the Cognitive OS.

## 5. Multimodal attention fabric

The system should maintain parallel attention channels:

```text
VISUAL
AUDITORY
TEXT/MESSAGES
APPLICATION/OS
TEMPORAL
MEMORY
GOAL/PROJECT
TOOL/EXECUTION
NETWORK EVENTS
DEVICE EVENTS
```

These channels converge into a common Event Bus rather than forcing all sensors into one model.

## 6. Attention hierarchy

A practical hierarchy is:

```text
L0 — raw sensing
L1 — cheap feature extraction
L2 — event detection
L3 — salience estimation
L4 — semantic interpretation
L5 — Brain reasoning
L6 — action selection
```

Only a small fraction of events should reach L5.

## 7. Why not send everything to an LLM?

Because continuous multimodal LLM processing would:

- consume CPU/GPU;
- increase latency;
- increase memory pressure;
- generate unnecessary context;
- increase hallucination opportunities;
- make offline operation harder.

## 8. Attention versus perception

Perception answers:

> "What is present?"

Attention answers:

> "What deserves more processing?"

Neither should be forced to perform the other's complete job.

## 9. Attention versus action selection

Attention answers:

> "What deserves cognitive resources?"

Action Selection answers:

> "What should the assistant do about it?"

An event can be highly salient without requiring an external action.

## 10. Event object

Every meaningful detected event should be normalized into a common structure:

```text
Event
  id
  timestamp
  source
  modality
  type
  raw_reference
  summary
  confidence
  salience
  urgency
  importance
  novelty
  relevance
  persistence
  privacy_class
  expiry
  related_goal_ids
```

## 11. Event Bus

All modalities publish normalized events to an internal Event Bus.

```text
Eyes ───────┐
Ear ────────┤
Mail ───────┤
OS ─────────┤→ Event Bus → Attention
Tools ──────┤
Timers ──────┤
Memory ─────┘
```

## 12. Event persistence

Important events should be persisted independently from the attention decision.

This guarantees that an event can later be:

- searched;
- reclassified;
- correlated;
- escalated;
- reconciled against goals.

## 13. Ephemeral versus persistent events

Not every raw sensor frame should be permanently stored.

Use:

```text
raw transient data → short-lived buffer
meaningful event → event store
important evidence → memory/archive according to policy
```

## 14. Salience

Salience estimates how much an event deserves attention.

A conceptual model can combine:

```text
relevance
importance
urgency
novelty
anomaly
emotional/interaction signal
goal relation
user-defined importance
persistence
```

## 15. Salience is not one number internally

Keep component scores separately so the system can explain why an event became important.

For example:

```text
urgency = high
novelty = low
goal relevance = high
confidence = medium
```

## 16. Hard triggers

Some events should bypass ordinary salience ranking.

Examples may include:

- configured emergency conditions;
- critical system failures;
- explicit user wake words/attention requests;
- security events;
- deadlines crossing a configured threshold.

These are trigger policies, not model opinions.

## 17. Soft triggers

Other events should accumulate evidence before escalating.

Example:

```text
one unusual sound → low salience
repeated unusual sound → increased salience
unusual sound + known goal context → higher salience
```

## 18. Salience accumulation

Repeated or correlated weak signals can become one strong event.

This prevents isolated detector noise from constantly interrupting the user.

## 19. Temporal accumulation

The system should support:

```text
signal now
signal again
signal persists
signal worsens
```

Persistence can increase salience depending on event class.

## 20. Temporal decay

Some signals should become less important with time.

For example, a low-priority notification may naturally decay.

Critical events should not decay merely because the system ignored them.

## 21. Deadline escalation

An event associated with a deadline can increase in urgency as time passes.

```text
2 days remaining → normal
2 hours remaining → high
10 minutes remaining → critical
```

Exact thresholds are policy/configuration, not hard-coded assumptions.

## 22. Goal relevance

Attention should understand the assistant's active goals at a lightweight level.

A project-related event can therefore receive more attention than an unrelated event.

## 23. The assistant should not need the full goal context

The Attention system can use indexed goal metadata:

```text
goal tags
entities
keywords
project IDs
deadline
priority
```

Only when needed does the Brain retrieve deeper goal information.

## 24. Semantic relevance

Keyword matching alone is insufficient.

The system can use increasingly expensive layers:

```text
keyword/entity match
   ↓
embedding similarity
   ↓
small semantic classifier
   ↓
Brain interpretation
```

## 25. Cheap-first architecture

Every attention decision should follow:

```text
cheapest reliable method first
        ↓
more expensive method only if uncertainty matters
```

## 26. Confidence-aware escalation

If a cheap detector is highly confident that an event is irrelevant, do not invoke a larger model.

If it is uncertain and the event could matter, escalate.

## 27. Risk-aware attention

Attention should not optimize only for average accuracy.

A rare but severe event may deserve a high-sensitivity detector.

Conceptually:

```text
expected cost of missing event
vs
cost of processing event
```

## 28. Attention budget

The system should maintain resource budgets for expensive processing.

For example:

```text
GPU budget
CPU budget
latency budget
memory budget
LLM-call budget
```

These are engineering controls, not token limits imposed by a cloud service.

## 29. Budget exhaustion

When expensive attention budget is exhausted:

- cheap monitoring continues;
- events continue to be recorded;
- high-risk triggers remain active;
- low-priority semantic analysis is deferred.

## 30. Offline operation

When internet disappears:

```text
cloud attention → unavailable
local detectors → continue
local OCR → continue
local audio analysis → continue
local Brain → continue
local event store → continue
```

The assistant should degrade gracefully rather than become completely blind/deaf.

## 31. Multimodal correlation

A single modality can be ambiguous.

Combining modalities can increase confidence.

Example:

```text
visual: person near door
+ audio: door sound
+ OS: door sensor event
= high-confidence door event
```

## 32. Correlation window

Events occurring close together in time can be correlated using a configurable temporal window.

## 33. Cross-modal identity

Events can be associated through shared attributes:

```text
time
location
entity
application
user
object
project
```

## 34. Visual attention

The Eyes subsystem should not continuously send full camera frames to the Brain.

Instead:

```text
camera
 ↓
frame sampler
 ↓
motion/change detection
 ↓
object/text/event detection
 ↓
visual event
 ↓
attention
```

## 35. Visual change detection

If a scene has not materially changed, expensive analysis can be skipped.

## 36. Visual regions of interest

Attention can request deeper analysis of specific regions:

```text
full frame
   ↓
interesting region
   ↓
OCR/object/face/context analysis
```

This reduces compute.

## 37. OCR attention

OCR should not continuously OCR every frame.

Use:

```text
scene change
→ candidate text region
→ OCR
→ text event
```

## 38. Screen awareness

If the desktop is available as a visual source, the same pipeline can analyze:

- active application;
- dialog boxes;
- notifications;
- error messages;
- relevant documents.

## 39. Camera source separation

Because the user's desktop may not have a camera, the laptop can act as a remote visual sensor.

The architecture should treat the laptop camera as a **sensor node**, not as a special case inside the Brain.

```text
Laptop Camera Node
       ↓
local visual processing
       ↓
compressed visual events
       ↓
secure event transport
       ↓
Desktop Cognitive OS
```

## 40. Remote sensor principle

The sensor node should ideally transmit semantic events or selectively requested frames rather than a permanent high-bandwidth video stream.

## 41. Network loss for camera node

If the laptop connection disappears:

- desktop visual events stop;
- local laptop processing can optionally buffer events;
- events can synchronize after reconnection;
- desktop continues operating through other modalities.

## 42. Audio attention

The Ear subsystem should separate:

```text
voice activity
speech
speaker/context cues
non-speech events
environmental anomalies
```

## 43. Multiple audio sources

Multiple microphones or streams should be represented as independent sensor sources.

The attention layer can combine them without requiring the Brain to process raw audio from all sources.

## 44. Voice activity detection

VAD is a cheap first-stage filter.

It can reduce expensive speech decoding when nobody is speaking.

## 45. Speech versus non-speech

A sound event classifier can distinguish broad classes:

```text
speech
music
impact
alarm
machine noise
unknown
```

The exact taxonomy can expand as needed.

## 46. Speech transcription

Speech should be transcribed when:

- the user appears to be speaking;
- the system is in an interaction state;
- a configured wake condition occurs;
- the audio event otherwise appears important.

## 47. Continuous speech recognition

For conversational responsiveness, lightweight local speech detection can remain active while full transcription is triggered selectively.

## 48. Moshi interaction

Moshi remains the Mouth/voice-generation component in the proposed architecture.

Attention does not need to understand Moshi's internal generation process.

It only decides:

```text
should speak?
what content should be spoken?
when should speaking be interrupted?
```

## 49. Listening while speaking

The Ear should remain capable of detecting interruption signals while the Mouth is speaking.

This enables barge-in behavior.

## 50. Audio priority

A user attempting to interrupt the assistant should generally receive high interaction priority.

Background sounds should not automatically do the same.

## 51. Environmental anomaly detection

The Ear can detect unusual sounds without understanding them semantically at first.

```text
normal acoustic baseline
       ↓
new pattern
       ↓
anomaly event
       ↓
salience analysis
```

## 52. Personal baseline

The system can learn a local acoustic baseline, such as ordinary desktop fan noise, keyboard sounds or other recurring environmental patterns.

This reduces false alarms.

## 53. Baseline drift

Environmental changes should update the baseline gradually rather than instantly.

## 54. Important unknowns

An unknown event should not automatically be ignored.

It can be retained as:

```text
unknown + low confidence
```

and escalated if it persists, correlates with other signals or becomes anomalous.

## 55. Attention queues

Maintain separate queues for:

```text
CRITICAL
INTERACTIVE
HIGH SALIENCE
NORMAL
BACKGROUND
DEFERRED
ARCHIVED
```

## 56. Queue admission

An event enters a queue based on salience and policy.

## 57. Queue promotion

Events can move upward when new evidence arrives.

```text
BACKGROUND
   ↓
NORMAL
   ↓
HIGH
   ↓
CRITICAL
```

## 58. Queue demotion

Events can be demoted when analysis establishes that they are less relevant, provided doing so does not violate retention requirements.

## 59. Event coalescing

Repeated identical events should be grouped.

Example:

```text
100 mouse movement events
        ↓
one interaction episode
```

## 60. Event deduplication

Duplicate notifications from multiple sensors should not create duplicate cognitive work.

## 61. Event causality

Where possible, related events should form an event graph:

```text
email received
    ↓
notification shown
    ↓
user opens email
    ↓
user responds
```

This helps the Brain understand what happened without processing every raw signal independently.

## 62. Attention snapshots

At any moment the Attention Manager should be able to expose a compact state:

```text
current focus
important background events
pending interruptions
recent anomalies
active modality alerts
```

This becomes part of the Brain's structured input rather than raw sensor data.

## 63. Attention handoff

The Brain can explicitly request more attention:

```text
"Monitor this email thread."
"Watch for this object."
"Listen for this sound."
```

The request becomes an attention subscription.

## 64. Attention subscriptions

A subscription can define:

```text
source
condition
importance
expiry
sensitivity
related goal
```

## 65. Example: important email

```text
mail arrives
 ↓
cheap metadata classifier
 ↓
possible importance
 ↓
semantic classification
 ↓
goal relevance
 ↓
salience high
 ↓
interrupt policy evaluation
 ↓
user notified / queued
```

## 66. Example: strange noise

```text
microphone
 ↓
anomaly detector
 ↓
unknown sound
 ↓
persistence check
 ↓
correlate with other sensors
 ↓
attention escalation
 ↓
Brain interpretation if needed
```

## 67. Attention failure recovery

The architecture explicitly assumes attention can fail.

Therefore:

```text
event persistence
+
periodic reconciliation
+
goal-driven subscriptions
+
background sentinels
+
user-visible history
```

provide multiple recovery paths.

## 68. Periodic reconciliation

At configurable intervals, the system checks important external state independently of event notifications.

Examples:

- inbox for missed messages;
- calendar for changed appointments;
- filesystem for missing files;
- tool jobs for completed results.

## 69. Reconciliation priority

Reconciliation should focus on states where missed information is costly.

## 70. Event expiry

Every event type can define an expiry policy.

Some events expire quickly; others remain until resolved.

## 71. Unresolved critical events

Critical unresolved events should remain visible until:

- handled;
- explicitly dismissed;
- superseded;
- expired according to a strict policy.

## 72. User dismissal

Dismissal should record:

```text
what was dismissed
when
by whom
```

The system can use this for future relevance calibration.

## 73. Do not overlearn dismissal

One dismissal should not necessarily make the entire category irrelevant.

## 74. Attention feedback

User behavior can provide feedback:

```text
immediate response → likely important
repeated dismissal → possibly lower relevance
manual monitoring request → high relevance
```

This is evidence, not certainty.

## 75. Attention learning

The assistant can personalize salience models using local data while keeping user controls and privacy boundaries.

## 76. Privacy

Raw sensor data should have stricter retention rules than semantic events.

Where possible:

```text
raw frame/audio
   ↓
local processing
   ↓
semantic event
   ↓
raw data discarded
```

unless retention is explicitly required/authorized.

## 77. Data minimization

Do not store or transmit more sensory information than the current task requires.

## 78. Sensor permissions

Camera/microphone access is capability-controlled.

The Attention system cannot bypass permissions simply because an event seems interesting.

## 79. Permission-aware attention

If a sensor is unavailable:

```text
sensor unavailable
   ↓
attention records limitation
   ↓
Brain can reason using remaining modalities
```

## 80. Sensor health

Attention should know whether a sensor is:

```text
healthy
degraded
offline
permission denied
stale
unknown
```

## 81. Stale data

Old sensor events must carry timestamps and freshness information.

The Brain must not treat stale observations as current reality.

## 82. Contradictory modalities

If Eyes say one thing and Ear says another:

```text
keep both observations
 ↓
confidence comparison
 ↓
request deeper analysis if consequential
```

Do not silently overwrite contradictory evidence.

## 83. Sensor confidence

Each event should carry source confidence and processing confidence separately where useful.

## 84. Attention uncertainty

The Attention Manager should be able to say:

```text
"Potentially important, confidence 0.61."
```

rather than forcing a binary decision too early.

## 85. Escalation threshold

Escalation can depend on both confidence and consequence.

A low-confidence event with severe potential consequences can still be escalated.

## 86. Brain admission control

Before sending information to the Brain, Attention should package a compact evidence bundle:

```text
event summary
source
confidence
relevant history
related goal
why it is salient
```

## 87. Avoid raw-context flooding

The Brain should not receive:

- every video frame;
- every microphone sample;
- every notification;
- every OCR result.

It receives selected evidence.

## 88. Evidence bundles

An evidence bundle can include references to deeper data rather than embedding everything.

Example:

```text
"A new email appears urgent."
reference → email body
```

The Brain can retrieve the body only if needed.

## 89. Attention and memory

Important events can be promoted to Memory according to retention policy.

Attention does not itself decide permanent memory storage.

## 90. Attention and context management

The Brain receives a compact current-attention state plus retrieved historical evidence.

This prevents context windows from being flooded by raw sensory history.

## 91. Attention and hallucination prevention

Attention should preserve provenance:

```text
observation
source
timestamp
confidence
```

The Brain can therefore distinguish observation from inference.

## 92. Observation versus interpretation

Example:

```text
OBSERVATION:
"A loud sound occurred at 22:14:08."

INTERPRETATION:
"It may have been a door closing."
```

These should not be stored as equivalent facts.

## 93. Fact promotion

An interpretation can become more trusted when corroborated by additional evidence.

## 94. Attention and autonomous initiative

Attention can wake the Goal/Action system when an event becomes sufficiently valuable.

```text
sensor
 ↓
event
 ↓
salience
 ↓
Goal/Action Manager
 ↓
new/updated goal
```

## 95. Attention should not create unlimited goals

The Goal Manager's admission rules remain the gatekeeper for durable autonomous goals.

## 96. Attention storms

A noisy environment can produce thousands of events.

The system must support:

- rate limiting of cognitive escalation;
- event coalescing;
- source suppression;
- adaptive thresholds;
- background sampling.

This is internal compute protection, not a user-facing restriction on the assistant's capabilities.

## 97. Adaptive thresholds

If a sensor becomes noisy, thresholds can increase temporarily for low-risk event classes.

Critical triggers retain their required sensitivity.

## 98. Attention starvation

One constantly active modality must not consume all attention resources.

Use per-source budgets and fair scheduling.

## 99. Critical-event bypass

Resource budgets must preserve a path for critical events even under heavy load.

## 100. Graceful degradation

When compute is constrained:

```text
full multimodal reasoning
      ↓
small-model interpretation
      ↓
cheap detectors
      ↓
raw event logging
```

The system should lose sophistication before losing basic awareness.

## 101. Power-loss behavior

For a sudden power interruption, volatile attention state should be checkpointed periodically where practical.

Persistent event logs should allow recovery after restart.

## 102. Restart recovery

After startup:

```text
load unresolved events
load active goal subscriptions
load scheduled tasks
reconcile external state
restore attention subscriptions
```

## 103. No assumption of perfect continuity

The architecture must assume:

- processes crash;
- sensors disconnect;
- machines reboot;
- network disappears;
- events are missed.

Recovery is a first-class feature.

## 104. Attention architecture

```text
                 SENSOR LAYER
       ┌─────────────┬─────────────┐
       │             │             │
     EYES           EAR       OS/APP/TIME
       │             │             │
       └───────┬─────┴───────┬─────┘
               │             │
        CHEAP DETECTORS   EVENT SOURCES
               │             │
               └──────┬──────┘
                      v
                 EVENT BUS
                      |
             +--------v--------+
             | EVENT STORE     |
             +--------+--------+
                      |
             +--------v--------+
             | ATTENTION       |
             | MANAGER         |
             +--------+--------+
                      |
       +--------------+---------------+
       |              |               |
       v              v               v
   DEFERRED       ESCALATED       CRITICAL
       |              |               |
       +--------------+---------------+
                      |
                      v
               EVIDENCE BUNDLE
                      |
                      v
                    BRAIN
                      |
                      v
              GOAL / ACTION SYSTEM
```

## 105. Laptop camera architecture

```text
Laptop
  └─ Camera
      └─ local visual preprocessing
          └─ event extraction
              └─ encrypted/controlled transport
                  └─ Desktop Event Bus
                      └─ Attention Manager
```

The laptop should remain a replaceable sensor node, allowing future cameras, phones or other devices to join the same architecture.

## 106. Sensor-node principle

A sensor node should know as little as necessary about the overall assistant.

Its job is to:

```text
capture
preprocess
classify when cheap
publish events
respond to attention requests
```

## 107. Attention subscriptions across devices

The desktop can request:

```text
Laptop: monitor camera for object X
```

The laptop node returns relevant events without requiring the desktop to continuously pull video.

## 108. Device loss

If the laptop disappears, the assistant should mark visual capability degraded and continue using all other available channels.

## 109. Security boundary

Remote sensor nodes require authentication and authorization.

A compromised sensor must not gain arbitrary control over the Cognitive OS.

## 110. Event authenticity

Where practical, events should identify their source and transport integrity.

## 111. Anti-spoofing

High-impact actions should not rely solely on a single untrusted sensor event.

Corroboration or stronger verification may be required.

## 112. User-controlled attention

The user should be able to say things equivalent to:

```text
"Watch this."
"Ignore that."
"Tell me if this happens."
"Only interrupt me if it is important."
```

The Brain converts these into structured attention subscriptions or policy changes.

## 113. Attention preferences

Preferences should be stored as structured state, for example:

```text
source
condition
priority
quiet-period behavior
retention
notification mode
```

## 114. No hard-coded infinite command list

Natural-language instructions are translated into semantic attention policies.

The system does not need a separate hard-coded rule for every possible phrase.

## 115. Attention policy examples

```text
Mail from selected sender → high salience
Project-related build failure → high salience
Repeated harmless fan noise → low salience
Critical security event → immediate escalation
```

## 116. Dynamic policy creation

The Brain can propose a new attention rule when it identifies a repeated useful pattern.

Policy/permission controls determine whether it can become persistent automatically.

## 117. Policy validation

Before activating a learned attention policy, check:

- scope;
- resource cost;
- privacy impact;
- interruption behavior;
- reversibility.

## 118. Attention explanation

The assistant should be able to explain decisions structurally:

> "I noticed this because it matched an active project and contained a deadline."

This does not require exposing private model reasoning.

## 119. Attention debugging

Developer mode should expose:

```text
event timeline
salience components
queue movements
threshold decisions
sensor health
Brain escalations
```

## 120. Attention metrics

Measure:

- important-event recall;
- false interruption rate;
- missed-event recovery rate;
- average escalation latency;
- CPU/GPU cost per event;
- event coalescing ratio;
- Brain calls avoided;
- sensor uptime;
- user dismissal rate.

## 121. Critical metric

The most important metric is not simply classification accuracy.

It is:

> **How often does the assistant fail to notice something that materially mattered?**

## 122. Secondary metric

Also measure:

> **How often does the assistant unnecessarily interrupt the user?**

A good attention system must balance both.

## 123. Attention benchmark scenarios

Test:

- urgent email during conversation;
- unusual environmental sound;
- multiple simultaneous notifications;
- camera scene change;
- speech while assistant is speaking;
- network loss;
- laptop sensor loss;
- sensor disagreement;
- event storm;
- missed notification recovered by reconciliation;
- deadline escalation;
- quiet period;
- explicit user monitoring request.

## 124. Acceptance criteria

The subsystem is ready when it can:

- monitor multiple modalities concurrently;
- record meaningful events even when they are not cognitively processed;
- escalate important events after initial low attention;
- correlate multimodal evidence;
- prioritize by consequence as well as confidence;
- support event persistence and reconciliation;
- reduce expensive LLM calls through cheap-first processing;
- operate offline with local detectors;
- support remote laptop camera sensing;
- preserve event provenance and timestamps;
- distinguish observation from interpretation;
- avoid attention storms;
- prevent one modality from starving others;
- recover after restart;
- support user-defined monitoring subscriptions;
- interact with Goal/Action Manager without directly becoming the action executor;
- preserve privacy through local processing and data minimization.

## 125. Binding architectural decisions

1. **Attention is layered, not a single spotlight.**
2. **Failure to receive expensive attention must not erase an event.**
3. **Event persistence and periodic reconciliation provide recovery from missed attention.**
4. **Cheap detectors precede expensive models.**
5. **Critical events have policy-controlled bypass paths.**
6. **Salience remains multidimensional and explainable.**
7. **Multimodal evidence is correlated before expensive reasoning when possible.**
8. **Raw sensory streams are not automatically fed to the Brain.**
9. **The Brain receives compact evidence bundles with provenance.**
10. **The laptop camera is treated as a replaceable remote sensor node.**
11. **Offline local perception remains available when cloud resources disappear.**
12. **Attention can trigger the Goal/Action system but does not itself authorize external actions.**
13. **User attention is a scarce resource; unnecessary interruption is a system failure.**
14. **Sensor health, freshness and confidence are first-class state.**
15. **The architecture assumes missed events, crashes, disconnects and restarts and is designed to recover.**

## 126. Final principle

The assistant should not have to **look at everything** to remain aware of everything important.

It should maintain a low-cost background awareness of many streams, preserve meaningful events, escalate uncertain/high-consequence situations, correlate evidence across Eyes and Ear, and invoke the expensive Brain only when deeper cognition is justified.

That is how the Cognitive OS can remain both **resource-efficient and difficult to surprise**.