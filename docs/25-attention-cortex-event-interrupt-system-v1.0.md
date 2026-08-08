# Cognitive OS — Attention Cortex & Event/Interrupt System v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Attention Cortex is the Cognitive OS subsystem responsible for continuously deciding **what deserves awareness, what can remain in the background, and what must interrupt the current activity**.

It solves a fundamental problem in an autonomous assistant:

> The assistant cannot wait for the user or a large LLM to explicitly notice every event.

The system therefore separates **sensing**, **event detection**, **salience evaluation**, **attention allocation**, **interruption**, and **deep cognition**.

## 2. Core principle

Attention is not a single LLM prompt.

It is a low-cost, continuously running control system that can use:

- deterministic rules;
- signal processing;
- small classifiers;
- tiny local models;
- timers;
- state comparisons;
- user-defined policies;
- the Main Brain only when semantic interpretation is actually required.

## 3. The problem

The assistant may simultaneously encounter:

```text
email
notifications
speech
music
background conversation
machine noise
camera observations
application changes
calendar events
system alerts
network events
file changes
sensor events
```

It cannot send every raw event to the Main Brain.

That would waste CPU/RAM and overwhelm cognition.

## 4. Attention architecture

```text
Sensors
  │
  ▼
Perception/Event Detectors
  │
  ▼
Event Normalizer
  │
  ▼
Salience Engine
  │
  ├── background
  ├── monitor
  ├── candidate attention
  ├── notify
  └── emergency interrupt
  │
  ▼
Attention Manager
  │
  ▼
Main Brain when needed
```

## 5. Attention is a scarce resource

The system treats high-quality cognitive processing as a limited resource.

The objective is not to notice everything equally.

The objective is:

> **Notice enough of everything to avoid missing important events, while spending deep cognition only where it has value.**

## 6. Three layers of attention

### Layer 1 — Peripheral awareness

Very cheap continuous monitoring.

### Layer 2 — Focused interpretation

More expensive local models or algorithms examine suspicious events.

### Layer 3 — Conscious/Brain attention

The Main Brain receives events requiring reasoning, planning, communication, or action.

## 7. Peripheral monitoring

Examples:

- email arrival count;
- sender metadata;
- notification metadata;
- audio energy changes;
- speech activity;
- application state;
- camera motion;
- object presence;
- device health;
- timers.

Raw streams remain outside the Brain unless needed.

## 8. Event abstraction

Sensors should emit normalized events rather than raw data whenever possible.

Example:

```text
RAW:
12 seconds of microphone audio

EVENT:
possible_speech_detected
confidence=0.91
source=desktop_mic
```

## 9. Event envelope

Conceptually:

```text
event_id
timestamp
source
sensor
category
payload
confidence
urgency_candidate
privacy_class
correlation_id
```

## 10. Event categories

Recommended categories:

```text
communication
person
speech
sound
visual
system
file
application
calendar
network
security
health
user_action
goal
memory
external_service
```

## 11. Event normalization

Different sources should be converted into a common event representation.

This allows the Attention Cortex to reason over:

```text
email
voice
camera
OS notification
```

using the same high-level machinery.

## 12. Salience

Salience answers:

> How much does this event matter right now?

Salience is different from importance.

An event may be globally important but not urgent right now.

## 13. Urgency

Urgency answers:

> How quickly must the system respond?

## 14. Importance

Importance answers:

> How much would missing this event matter?

## 15. Relevance

Relevance answers:

> Does this event relate to the user's current activity, goals, preferences, or known responsibilities?

## 16. Novelty

Novelty answers:

> Is this different from the normal background state?

## 17. Confidence

The system should consider how certain it is that an event actually occurred or was correctly classified.

## 18. Attention score

A conceptual score can combine:

```text
salience
+ urgency
+ importance
+ current relevance
+ novelty
+ user preference
+ goal relevance
+ confidence
- interruption cost
- repetition penalty
```

The exact formula should remain configurable rather than hard-coded forever.

## 19. Why a simple threshold is insufficient

An important email may initially look ordinary.

A strange sound may become important only after repeated occurrences.

A camera event may matter because it occurs during a particular goal.

Therefore attention must be stateful.

## 20. Stateful attention

The system maintains recent event history and context.

Example:

```text
small noise
small noise
small noise
large noise
```

The aggregate pattern may be more important than any individual event.

## 21. Event correlation

Multiple weak events can be combined.

Example:

```text
camera: person detected
microphone: speech detected
email: delivery notification
```

Together they may form a meaningful situation.

## 22. Temporal patterns

Attention should detect:

- repetition;
- escalation;
- sudden change;
- duration;
- persistence;
- scheduled coincidence.

## 23. Baseline modeling

The system should learn a local baseline of normal activity.

Examples:

- normal room noise;
- normal notification frequency;
- normal application behavior;
- normal camera movement.

## 24. Anomaly detection

Events significantly outside baseline can receive additional attention.

## 25. Important warning

Anomaly does not mean danger.

It means:

> **This deserves more evaluation than usual.**

## 26. Attention classes

Recommended classes:

```text
0 — ignore/background
1 — log
2 — monitor
3 — investigate
4 — notify when convenient
5 — interrupt current task
6 — emergency interrupt
```

## 27. Background

Examples:

- constant fan noise;
- routine system events;
- repetitive irrelevant notifications.

These should not wake the Brain continuously.

## 28. Monitor

The system keeps watching without notifying the user.

Example:

```text
unusual noise detected
→ continue monitoring
```

## 29. Investigate

A small local model or specialized detector may inspect the event further.

## 30. Notify

The assistant informs the user when convenient.

It should not necessarily interrupt active speech or a critical task.

## 31. Interrupt

The current cognitive task may be paused so the Brain can evaluate the event.

## 32. Emergency interrupt

An event classified as potentially critical bypasses ordinary attention queues.

However, the system should still use confidence and policy safeguards to avoid catastrophic false positives.

## 33. Emergency does not mean hard-coded keywords only

The architecture should support semantic evaluation.

Example:

An email could contain an unusual combination of sender, deadline, content, and consequence that makes it urgent even if it contains no fixed keyword such as "URGENT".

## 34. Dynamic urgency

Urgency can change over time.

Example:

```text
meeting reminder
→ low urgency 2 hours before
→ moderate urgency 15 minutes before
→ high urgency after start time
```

## 35. Deadline pressure

Attention should consider time-to-deadline for active goals.

## 36. User-defined attention policies

The user should be able to express preferences such as:

```text
Never interrupt me during a meeting unless critical.
Always tell me about messages from X.
Monitor package deliveries.
Ignore promotional notifications.
```

These should be represented as policies, not merely prompt text.

## 37. Policy interpretation

Because commands can be virtually unlimited, policies should use a semantic policy representation.

The Brain can translate a natural-language instruction into a structured policy.

Example:

```text
IF
source = known_person
AND message relates to project
AND deadline < 2h
THEN
attention = interrupt
```

## 38. Policy engine

The final policy decision should be enforced by a deterministic policy engine where practical.

The LLM may propose or interpret policies but should not be the only enforcement mechanism.

## 39. Attention and current task

The Attention Cortex must know what the Brain is currently doing.

Example:

```text
Current task: writing report
Interrupt cost: high
```

A medium-priority event may therefore wait.

## 40. Interruptibility state

The Brain/Goal Manager should publish:

```text
interruptible = true/false
preferred interruption class
safe interruption points
```

## 41. Safe interruption points

Long-running tasks should expose checkpoints.

Example:

```text
research step complete
→ safe interruption point
```

## 42. Preemption

Emergency events can preempt normal cognition.

Non-critical events should normally wait for a safe point.

## 43. Attention queue

Events should enter queues rather than directly calling the Brain.

```text
Emergency Queue
High Queue
Normal Queue
Background Queue
```

## 44. Queue ordering

Ordering should consider:

- urgency;
- importance;
- age;
- confidence;
- current goal relevance;
- deadline;
- interruption cost.

## 45. Aging

A normal event should not remain forgotten forever.

Queue aging can gradually increase its priority if it remains unresolved.

## 46. Starvation prevention

High-volume events must not permanently prevent lower-priority events from being processed.

## 47. Deduplication

Repeated identical events should be coalesced.

Example:

```text
20 identical notifications
→ one event with count=20
```

## 48. Rate limiting

Noisy sensors must not flood the cognitive system.

## 49. Debouncing

Short bursts of repeated detections should be combined into one meaningful event.

## 50. Hysteresis

Attention thresholds should avoid rapid oscillation.

Example:

```text
noise detected
→ attention on
→ tiny reduction
→ attention remains on
→ stable quiet period
→ attention off
```

## 51. Attention decay

After an event becomes irrelevant, its attention score should decay.

## 52. Attention persistence

Some events should remain salient until explicitly resolved.

Example:

```text
critical unanswered alert
```

## 53. Acknowledgement

The user or Brain can acknowledge an event.

Acknowledgement is different from resolution.

## 54. Resolution

An event is resolved when its underlying condition is handled or no longer relevant.

## 55. Attention state machine

```text
DETECTED
   ↓
CLASSIFIED
   ↓
RANKED
   ├── BACKGROUND
   ├── MONITORING
   ├── INVESTIGATING
   ├── NOTIFY
   ├── INTERRUPT
   └── EMERGENCY
            ↓
        ACKNOWLEDGED
            ↓
         RESOLVED
```

## 56. Email attention

The email subsystem should initially expose metadata:

```text
sender
recipient
subject
timestamp
thread
attachments
labels
```

The Attention Cortex can then request semantic analysis for suspicious or potentially important messages.

## 57. Email priority

Potential factors:

- known sender;
- relationship;
- active project;
- deadline;
- direct request;
- financial/legal/security implications;
- unusual language;
- expected response;
- historical behavior.

## 58. Important email example

```text
New email
 ↓
metadata classifier
 ↓
possibly relevant
 ↓
semantic classifier
 ↓
project/deadline detected
 ↓
high attention
 ↓
Brain evaluates interruption
```

## 59. Why this solves the user's concern

The assistant does **not** need to have the email already in its active attention to notice it.

A lightweight monitor observes the email stream continuously.

The Attention Cortex determines whether the event deserves escalation.

## 60. Audio attention

The Ear should expose low-cost events such as:

```text
speech started
speech ended
speaker changed
sudden loud sound
repeated sound
known sound detected
unknown sound detected
```

## 61. Background audio

Continuous audio should normally be processed locally and summarized into events.

The Main Brain should not receive continuous raw audio.

## 62. Strange noise example

```text
normal baseline
 ↓
unusual acoustic pattern
 ↓
anomaly detector
 ↓
monitor
 ↓
repeated/escalating
 ↓
semantic sound classifier
 ↓
Brain
```

## 63. Visual attention

The Eye can expose events such as:

```text
motion detected
person detected
known person detected
object appeared
object disappeared
scene changed
text appeared
screen changed
```

## 64. Continuous vision

The camera should not send every frame to the Brain.

Use:

```text
frame sampling
motion detection
object detection
scene-change detection
```

before semantic reasoning.

## 65. Laptop camera architecture

If the laptop provides the camera:

```text
Laptop camera
 ↓
local vision process
 ↓
event stream
 ↓
network/local link
 ↓
Desktop Attention Cortex
```

Raw video should not need to travel continuously to the desktop.

## 66. Cross-sensor attention

The Attention Cortex should correlate events from multiple machines and sensors.

## 67. Example

```text
Laptop camera:
person approaching

Desktop microphone:
speech detected

Desktop OS:
notification received
```

The combined situation may have greater salience than any individual event.

## 68. Attention fusion

The fusion layer should produce:

```text
situation hypothesis
confidence
supporting events
```

The Main Brain can then reason about it.

## 69. Avoiding false certainty

Sensor fusion should not automatically convert correlated weak signals into certainty.

Example:

```text
person detected + speech detected
≠
known person speaking to user
```

## 70. Attention and identity

Identity resolution can increase relevance but should be confidence-aware.

## 71. Attention and memory

Historical memory can affect attention.

Example:

```text
Normally irrelevant sender
but
sender previously associated with critical project
```

Memory can increase attention score.

## 72. Attention and goals

Active goals can raise the salience of related events.

Example:

```text
Goal: receive package
 ↓
visual package detection
 ↓
high relevance
```

## 73. Attention and habits

Repeated user responses can influence future attention policy.

This should be learned cautiously and remain adjustable.

## 74. Attention and current conversation

If the user is discussing a topic, related external events may become more salient.

Example:

```text
User: "I'm waiting for an email from X."
 ↓
email from X
 ↓
higher attention
```

## 75. Anticipatory attention

The Goal Manager can register expected future events.

Example:

```text
waiting for reply
waiting for timer
waiting for file
waiting for delivery
```

The Attention Cortex watches for these events.

## 76. Predictive monitoring

Rather than scanning every event equally, the system can allocate monitoring resources according to current goals and expected events.

## 77. Surprise-driven attention

Unexpected events can increase attention even without explicit goals.

## 78. Attention and user state

The system should not infer sensitive human states casually from weak signals.

Where appropriate, it should treat such interpretations as uncertain hypotheses.

## 79. Attention and privacy

Different sensors may have different privacy policies.

Example:

```text
camera = restricted
microphone = restricted
email = private
system events = normal
```

## 80. Privacy-aware attention

The Attention Cortex can process restricted data locally without sending raw information to the Brain unless policy allows it.

## 81. Offline attention

Attention must continue functioning without internet.

Local events should remain detectable.

## 82. Degraded offline attention

If a semantic classifier is unavailable:

```text
heuristics
+ signal processing
+ metadata
+ cached models
```

can continue basic monitoring.

## 83. Emergency offline operation

The assistant should retain local emergency event handling where technically possible.

## 84. No-network limitation

Events requiring online verification should be marked accordingly rather than silently treated as verified.

## 85. Attention and power management

Monitoring should adapt to hardware conditions.

When CPU load is high, expensive analysis can be deferred unless urgency is high.

## 86. Resource-aware attention

Every detector should expose approximate:

```text
CPU cost
RAM cost
latency
power cost
```

## 87. Dynamic sensor sampling

Sampling rates can change according to attention state.

Example:

```text
normal room → low vision rate
possible activity → higher rate
critical event → maximum useful rate
```

## 88. Model escalation

A hierarchy is preferred:

```text
rule
 ↓
tiny classifier
 ↓
small model
 ↓
multimodal model
 ↓
Main Brain
```

Use the cheapest layer that can answer the current question reliably.

## 89. Attention budget

The system should maintain a global budget for expensive analysis.

## 90. Brain wake-up

The Brain should be activated when an event requires:

- semantic interpretation;
- decision-making;
- planning;
- tool selection;
- communication;
- user-facing action;
- goal modification.

## 91. Brain should not wake for everything

Examples that normally should not wake it:

- routine fan noise;
- repeated unchanged camera frames;
- irrelevant system telemetry.

## 92. Brain wake reason

Every Brain activation should have a reason.

Example:

```text
wake_reason = HIGH_PRIORITY_EMAIL
```

## 93. Cognitive trace

The system should record:

```text
what triggered attention
why it was escalated
which policy applied
what the Brain decided
```

This is essential for debugging.

## 94. False positive handling

If the user repeatedly ignores a class of alerts, the system can propose reducing their priority.

It should not silently disable critical alerts.

## 95. False negative handling

If the user repeatedly says:

```text
"Why didn't you tell me?"
```

that event can become a learning signal for attention policy improvement.

## 96. Attention feedback loop

```text
Event
 ↓
Attention decision
 ↓
User/Brain outcome
 ↓
Feedback
 ↓
Policy/model adjustment candidate
```

## 97. Policy learning

Learned attention behavior should remain explainable and reversible.

## 98. Explainability

The assistant should be able to answer:

```text
Why did you interrupt me?
Why didn't you interrupt me?
Why did you prioritize this email?
Why did you ignore that sound?
```

## 99. Attention explanation example

```text
I interrupted because:
- sender was marked important;
- the message contained a deadline within 30 minutes;
- you had an active related goal.
```

## 100. Attention decision ledger

Important attention decisions should be recorded in structured form.

## 101. Attention and notification delivery

Notification delivery should be separate from attention classification.

The system first decides:

```text
this matters
```

Then decides:

```text
how/when to communicate it
```

## 102. Communication scheduling

Possible outputs:

```text
silent log
badge
text notification
Moshi whisper/brief speech
full spoken interruption
emergency alert
```

## 103. Moshi integration

Moshi is the speech interface, not the attention authority.

The Attention Cortex decides whether the user should be spoken to.

## 104. Brain integration

The Brain decides what the event means and what action should follow when semantic reasoning is needed.

## 105. Attention → Brain contract

Conceptually:

```text
ATTENTION_EVENT {
  event_id,
  priority,
  urgency,
  confidence,
  summary,
  supporting_events,
  interrupt_reason,
  deadline,
  suggested_context
}
```

## 106. Brain response

The Brain can return:

```text
ignore
monitor
acknowledge
notify
act
create_goal
escalate
request_more_information
```

## 107. Attention → Goal Manager

Some events create or modify goals.

Example:

```text
important email
 ↓
Brain interprets request
 ↓
new task/goal
```

## 108. Attention → Memory

Important events can become episodic memories.

## 109. Attention → Execution

If the Brain decides an immediate action is required, the Execution Engine receives a structured action request.

## 110. Attention → Security

Security-related events should be able to escalate independently of normal attention.

## 111. Security priority

Potential account compromise, malicious behavior, or dangerous system conditions may require higher-priority handling.

## 112. No single universal emergency threshold

Different domains have different consequences.

The policy system should support domain-specific urgency rules.

## 113. Human override

The user must be able to:

- mute categories;
- raise categories;
- define quiet hours;
- change interruption behavior;
- inspect rules;
- restore defaults.

## 114. Safety override

Certain system-critical alerts may be protected from ordinary user suppression depending on explicit safety policy.

## 115. Quiet mode

Quiet mode can suppress normal notifications while allowing emergency events.

## 116. Focus mode

Focus mode can change interruption thresholds while preserving background monitoring.

## 117. Meeting mode

Meeting mode can make the assistant highly conservative about speaking.

## 118. Sleep mode

Sleep mode can reduce monitoring cost while preserving scheduled and critical events.

## 119. Adaptive attention

The system can learn when the user is typically available for interruptions, but should not assume availability solely from time patterns.

## 120. Attention decay across sessions

Some transient attention states should expire at shutdown; persistent conditions should be stored as goals/events.

## 121. Event persistence

Important unresolved events should survive reboot.

Example:

```text
critical notification not acknowledged
```

## 122. Crash recovery

The event queue should be journaled or otherwise recoverable so important events are not lost during a power cut.

## 123. Exactly-once versus at-least-once

Critical events should prefer reliable delivery semantics, with deduplication at higher layers.

## 124. Event IDs

Every event should have a stable ID for correlation, acknowledgement, and auditing.

## 125. Event correlation IDs

Multiple sensor observations belonging to one situation should share a correlation ID.

## 126. Distributed attention

The laptop and desktop may have separate local attention agents.

```text
Laptop Attention
       │
       ├── camera
       └── local sensors
              │
              ▼
        Desktop Attention
              │
              ▼
             Brain
```

## 127. Local processing principle

Process raw data on the device where it originates whenever practical.

Send semantic events instead of raw streams.

## 128. Network failure

If the laptop loses network connectivity to the desktop, it should continue local sensing and queue important events for later synchronization where possible.

## 129. Synchronization

Events should include timestamps and sequence information to support delayed delivery.

## 130. Clock synchronization

Distributed attention requires reasonable clock synchronization or monotonic sequence handling.

## 131. Event ordering

The system should distinguish:

```text
event time
processing time
arrival time
```

These are not necessarily identical.

## 132. Late events

A delayed event should still be evaluated based on when it happened and whether it remains relevant now.

## 133. Attention replay

Historical event logs can be replayed for debugging and testing.

## 134. Deterministic replay

Where possible, the system should reproduce attention decisions from recorded inputs and policy/model versions.

## 135. Versioning

Attention decisions should record the versions of important policies/models involved.

## 136. Testing scenarios

The test suite should include:

```text
important email during conversation
strange noise during deep task
routine notification flood
camera scene change
multiple simultaneous events
network outage
power interruption
false alarm
repeated alarm
conflicting events
```

## 137. Important email test

```text
User is focused on task A.
Important email arrives.

Expected:
email detector → event → salience → semantic classification →
interrupt decision → Brain → user notification.
```

## 138. Strange noise test

```text
Normal room baseline.
Unknown sound occurs.

Expected:
noise detector → anomaly → monitoring → repeated/escalating →
semantic classification → Brain decision.
```

## 139. Notification storm test

Thousands of low-value events should not wake the Brain thousands of times.

## 140. Attention collapse protection

If an event source becomes noisy, the system should automatically throttle it while retaining aggregate awareness.

## 141. Brain overload protection

The Attention Cortex should impose a maximum Brain wake frequency except for genuinely critical events.

## 142. Cognitive batching

Related low-priority events can be summarized into one Brain request.

Example:

```text
17 notifications from one application
→ notification summary event
```

## 143. Background digest

Low-priority events can be accumulated into a later digest.

## 144. Digest timing

The Goal/Attention system can select an appropriate safe point for delivering accumulated information.

## 145. Attention memory

The system can remember which events were already shown to the user to avoid duplicate notifications.

## 146. Notification idempotency

A notification should not be delivered repeatedly merely because the system restarted.

## 147. User attention state

The assistant should track whether it is currently speaking, listening, executing, waiting, or idle.

## 148. Speech collision prevention

If Moshi is speaking and an ordinary notification arrives, the system should normally queue it rather than interrupt speech.

## 149. User speech priority

User speech generally receives higher attention than background machine audio because it is direct interaction, subject to the Ear's confidence and privacy rules.

## 150. Full-duplex awareness

The attention system should support simultaneous listening and speaking without treating the assistant's own voice as user speech.

## 151. Echo awareness

Audio attention must identify and suppress known assistant-generated audio where possible.

## 152. Self-event filtering

The assistant should distinguish:

```text
my own output
from
external input
```

## 153. Feedback loop protection

Without self-event filtering, Moshi's speech could be transcribed by the Ear and trigger the Brain repeatedly.

## 154. Attention and Moshi turn-taking

Attention should coordinate with speech state:

```text
Moshi speaking
 ↓
user interruption detected
 ↓
stop/duck speech
 ↓
process user input
```

## 155. Attention and emergency speech

Emergency messages may interrupt normal Moshi output according to policy.

## 156. Attention and visual screen monitoring

If desktop applications expose events directly, those structured events should be preferred over expensive OCR whenever possible.

## 157. OCR escalation

OCR should run when:

- text changed;
- text is relevant;
- an application has no structured API;
- the Brain requests visual text extraction.

## 158. Attention should choose the cheapest path

Example:

```text
email API available → use email metadata
email UI only → OCR if needed
screen unchanged → do nothing
```

## 159. Attention as resource allocator

The Attention Cortex therefore allocates not only cognitive attention but also computational resources.

## 160. Final architecture

```text
                         ┌─────────────────────┐
                         │     SENSOR LAYER    │
                         │ mic / camera / mail │
                         │ OS / files / timers │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ EVENT DETECTORS     │
                         │ rules / DSP / tiny  │
                         │ models / metadata   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ EVENT NORMALIZER    │
                         └──────────┬──────────┘
                                    │
                                    ▼
                    ┌────────────────────────────────┐
                    │      ATTENTION CORTEX           │
                    │                                  │
                    │ salience / urgency / relevance  │
                    │ novelty / goals / memory        │
                    │ policy / baseline / correlation │
                    └───────────────┬──────────────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             │                      │                      │
             ▼                      ▼                      ▼
        Background             Attention Queue       Emergency
             │                      │                      │
             │                      ▼                      │
             │               ┌──────────────┐             │
             │               │ Main Brain   │◄────────────┘
             │               └──────┬───────┘
             │                      │
             │          ┌───────────┼───────────┐
             │          ▼           ▼           ▼
             │       Memory       Goals      Execution
             │
             └──────────────► Logging / Learning
```

## 161. Final design principles

1. Attention is continuous, not request-only.
2. Raw sensors should not continuously wake the Brain.
3. Cheap detectors should handle cheap questions.
4. Small models should handle intermediate semantic classification.
5. The Main Brain should handle decisions and complex interpretation.
6. Attention must be stateful.
7. Importance, urgency, relevance, novelty and confidence are different dimensions.
8. Multiple weak events can form a stronger situation.
9. Important events must be able to interrupt normal work.
10. Ordinary events should wait for safe interruption points.
11. Emergency handling must not depend on the Main Brain being awake already.
12. Event queues prevent cognitive overload.
13. Deduplication and batching prevent notification storms.
14. User policies should be semantic and configurable, not a giant hard-coded keyword list.
15. Policy enforcement should not depend entirely on an LLM.
16. Attention decisions must be explainable.
17. User feedback should improve attention cautiously and reversibly.
18. Laptop and desktop sensors should process locally where possible.
19. Distributed attention should transmit semantic events rather than continuous raw streams.
20. Offline attention must continue working with local capabilities.
21. Important unresolved events must survive crashes and power loss.
22. Attention must coordinate with Moshi to prevent speech collisions and self-triggering.
23. Attention should allocate compute as well as cognitive focus.
24. The system should always prefer the cheapest reliable detection path.
25. Attention is the bridge between the continuously changing world and the episodic cognition of the Brain.

## 162. Final mental model

```text
THE WORLD NEVER STOPS
        │
        ▼
      SENSORS
        │
        ▼
  CHEAP AWARENESS
        │
        ▼
   WHAT CHANGED?
        │
        ▼
  DOES IT MATTER?
        │
        ├── No → background
        │
        ├── Maybe → monitor/investigate
        │
        ├── Yes → queue/notify
        │
        └── Critical → interrupt
                         │
                         ▼
                       BRAIN
                         │
                         ▼
                UNDERSTAND → DECIDE → ACT
```

The Attention Cortex is therefore the assistant's **continuous awareness and interrupt-control layer**. It prevents the Main Brain from being blind to the world while also preventing the Brain from being overwhelmed by every sound, frame, email, notification, and sensor event.