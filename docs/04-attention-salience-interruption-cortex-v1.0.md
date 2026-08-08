# Cognitive OS — Attention, Salience & Interruption Cortex v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Event Bus v1.0, Cognitive Kernel v1.0, Architecture Invariants v1.0

---

## 1. Purpose

The Attention, Salience & Interruption Cortex determines which events deserve computational resources, which should be monitored in the background, which should be surfaced to the user, and which may interrupt an active task.

Its central design problem is:

> The assistant must not need to continuously give every event full AI attention in order to notice something important later.

Attention is therefore a **dynamic resource-allocation system**, not a permanent filter.

An event that is ignored by the current attention state is not necessarily discarded. It can remain in the Event Bus, be aggregated, be re-evaluated when circumstances change, or trigger a later escalation.

---

## 2. Design objectives

The Attention Cortex must:

1. Handle many simultaneous events.
2. Protect the user from irrelevant interruption.
3. Avoid missing important events.
4. Distinguish importance from urgency.
5. Distinguish relevance from confidence.
6. Support dynamic escalation.
7. Work offline.
8. Use cheap deterministic processing before expensive models.
9. Allow small specialist models where they materially help.
10. Preserve event history independently of attention.
11. Support user-specific preferences without hard-coding every scenario.
12. Detect when an event becomes more important over time.
13. interrupt safely.
14. Avoid infinite background cognition.
15. explain why an interruption occurred.

---

## 3. Core principle: attention is not deletion

The most important invariant is:

```text
LOW ATTENTION
      !=
EVENT DELETED
```

For example, if the assistant is talking and a new email arrives, the email event can be retained even if the Scheduler decides not to interrupt the conversation.

Later, if the email becomes more significant because:

- it is from an important sender;
- it contains a deadline;
- a related task becomes active;
- multiple related emails arrive;
- the deadline approaches;
- the user asks about that project;

then the Attention Cortex can re-score it.

---

## 4. Architecture

```text
                    EVENT BUS
                        |
                        v
              +--------------------+
              | Attention Intake   |
              | normalize / dedupe |
              +---------+----------+
                        |
                        v
              +--------------------+
              | Cheap Salience      |
              | Filters             |
              | rules / metadata    |
              +---------+----------+
                        |
                        v
              +--------------------+
              | Salience Estimator  |
              | importance           |
              | urgency              |
              | relevance            |
              | novelty              |
              | confidence           |
              +---------+----------+
                        |
             +----------+----------+
             |                     |
             v                     v
    +------------------+   +------------------+
    | Background       |   | Escalation       |
    | Monitor          |   | Evaluator        |
    +---------+--------+   +---------+--------+
              |                      |
              +----------+-----------+
                         |
                         v
               +---------------------+
               | Attention Scheduler |
               +----------+----------+
                          |
            +-------------+-------------+
            |             |             |
            v             v             v
          IGNORE        QUEUE        SURFACE
                                      |
                                      v
                                   INTERRUPT
                                      |
                                      v
                                  EMERGENCY
```

The actual implementation can use more layers, but the conceptual separation must remain.

---

## 5. Attention is a budget

The assistant has finite:

- CPU;
- GPU memory;
- model inference throughput;
- audio-processing capacity;
- vision-processing capacity;
- memory retrieval bandwidth;
- user attention.

The Attention Cortex allocates these resources according to expected value.

A useful conceptual objective is:

```text
attention_value
    = expected_benefit
    - computational_cost
    - interruption_cost
    - uncertainty_penalty
```

This is not required to be a literal equation in implementation. It defines the design principle.

---

## 6. Salience dimensions

Every potentially attention-worthy event should be evaluated along multiple dimensions.

### Importance

How much could this matter to the user, active goals, or system integrity?

### Urgency

How quickly could action become necessary?

### Relevance

How strongly is the event connected to current goals, tasks, or known interests?

### Novelty

Is this new or a repetition of an already-known state?

### Confidence

How trustworthy is the observation?

### Consequence

What happens if the event is missed?

### Persistence

Does the condition continue or disappear immediately?

### Escalation potential

Could repeated low-level observations become important?

### User interruption cost

How disruptive would surfacing this event be right now?

---

## 7. Why one score is insufficient

A single scalar score can hide important distinctions.

For example:

```text
Event A:
importance = high
urgency = low

Event B:
importance = moderate
urgency = very high
```

A single “salience score” might incorrectly rank them without considering the user's current situation.

The internal representation should therefore preserve the dimensions and derive a decision from them.

---

## 8. Two-stage attention architecture

The assistant should not run an expensive LLM over every incoming event.

### Stage A — Fast attention

Use deterministic algorithms and tiny specialist models where useful.

Examples:

- timestamps;
- sender identity;
- known application;
- keyword/category detectors;
- acoustic thresholds;
- voice activity detection;
- change detection;
- OCR confidence;
- object tracking;
- deadline extraction;
- event repetition;
- current task relationship.

### Stage B — Deep attention

Only ambiguous, high-impact, or escalating events receive deeper semantic analysis.

Possible resources:

- lightweight LLM;
- medium LLM;
- large LLM;
- specialist classifier;
- online resource when permitted.

This provides high coverage without continuously spending large-model resources.

---

## 9. Attention states

Each event may have an attention lifecycle:

```text
UNSEEN
  |
  v
SCREENED
  |
  +----> BACKGROUND
  |
  +----> QUEUED
  |
  +----> SURFACE_CANDIDATE
  |
  +----> ESCALATE
              |
              v
          INTERRUPT_CANDIDATE
              |
              v
          INTERRUPT
              |
              v
          ACKNOWLEDGED
```

An event can return to background monitoring after being acknowledged.

---

## 10. Dynamic re-evaluation

Attention is continuously re-evaluated by events, not by constantly running a large model.

Triggers include:

- time elapsed;
- repeated occurrence;
- related event arrival;
- task change;
- goal change;
- user request;
- confidence improvement;
- deadline approaching;
- system state change;
- resource availability change.

Example:

```text
10:00  strange noise -> low confidence -> background
10:03  second occurrence -> persistence increases
10:05  third occurrence -> pattern detected
10:06  volume increases -> urgency increases
10:06  attention escalation -> user interruption
```

The assistant therefore does not need to have paid full attention at 10:00 to react at 10:06.

---

## 11. Attention leases

Active tasks can temporarily reserve attention for a defined purpose.

Example:

```text
Task: user explaining a technical problem
Attention lease: conversational audio + user speech
Duration: until task ends or lease expires
```

The lease does not block higher-priority interruptions.

This prevents background events from constantly stealing attention while preserving emergency override.

---

## 12. Interrupt hierarchy

Conceptual levels:

```text
L0 — ignore/archive
L1 — background monitor
L2 — queue for later
L3 — surface when convenient
L4 — interrupt current interaction
L5 — emergency interruption
```

An event's classification can move upward or downward over time.

---

## 13. Emergency override

Emergency conditions bypass ordinary conversational attention.

However, “emergency” must not be generated solely by an arbitrary LLM claim.

Emergency-capable detection should require one or more of:

- deterministic safety signal;
- trusted system signal;
- validated high-confidence detector;
- explicit user emergency command;
- policy-defined combination of evidence.

A model can provide semantic evidence but cannot grant itself emergency authority.

---

## 14. Email attention example

Suppose an email arrives while the assistant is busy.

The email should first generate:

```text
email.received
```

The Attention Cortex can cheaply inspect:

- sender relationship;
- known importance;
- subject metadata;
- deadlines;
- thread relevance;
- attachment presence;
- existing project relationship.

It may classify:

```text
low importance -> queue
high importance / low urgency -> queue/surface
high importance / high urgency -> interrupt candidate
```

If deeper analysis is needed, the event can trigger a semantic analyzer.

Crucially, the system does not need a hard-coded rule for every possible email. The decision is based on event features, user-defined standing preferences, task/goal relationships, learned patterns, and policy.

---

## 15. Strange-noise example

A sound detector observes a strange noise.

Initial observation:

```text
sound_event.detected
confidence = 0.45
novelty = high
urgency = unknown
```

The system does not immediately interrupt.

It opens a background monitor:

```text
monitor condition:
  detect repetition / escalation / related evidence
```

If subsequent observations increase confidence or consequence, the attention level rises.

This solves the “assistant wasn't paying attention when it first happened” problem.

---

## 16. Persistent monitoring windows

A low-attention event can create a lightweight monitoring obligation.

Example:

```text
Observation:
unknown mechanical noise

Monitoring obligation:
watch for repetition for 60 seconds

Escalate if:
- repeated >= threshold
- amplitude rises
- related sensor event occurs
- user becomes involved
```

The monitor itself should be cheap and bounded.

---

## 17. Multi-source corroboration

Attention confidence should increase when independent sensors or sources agree.

Example:

```text
Audio: loud impact detected
Vision: object fell
Motion: movement detected
```

Together these can be more meaningful than any one observation.

The Event Bus supplies the evidence; the Attention Cortex combines it.

This is particularly important for the laptop-camera + desktop-audio architecture.

---

## 18. Contradictory evidence

The Attention Cortex must also handle disagreement.

Example:

```text
Audio detector: possible alarm
Vision: no visible alarm indicator
Second audio classifier: ordinary appliance noise
```

Confidence should not simply increase because more events exist.

Correlated duplicate detectors are not independent evidence.

The system should track source independence where practical.

---

## 19. User attention modeling

The assistant may infer coarse interaction state such as:

```text
user actively speaking
user waiting for response
user reading
user typing
user away
user unavailable
```

This should influence interruption cost, not become a hidden psychological profile.

The model should prefer observable state and explicit user preferences over speculative emotional inference.

---

## 20. Conversational interruption

When interruption is permitted, the system should preserve the interrupted task.

```text
Task A — active
       |
       v
Interrupt event B
       |
       v
Task A -> PAUSED
       |
       v
Handle B
       |
       v
Task B complete
       |
       v
Task A -> RESUMED
```

The user should not need to repeat the original context.

---

## 21. Interruptibility classes

Tasks declare how they may be interrupted.

### Hard interruptible

May be paused immediately.

### Soft interruptible

Pause at a safe point.

### Non-interruptible

Finish a critical local operation before surfacing normal events.

### Emergency-overridable

Only emergency events may interrupt immediately.

The Runtime must enforce execution safety where cancellation could corrupt state.

---

## 22. Attention hysteresis

Without hysteresis, an event can oscillate:

```text
INTERRUPT
BACKGROUND
INTERRUPT
BACKGROUND
...
```

The system should use separate thresholds for escalation and de-escalation.

Example concept:

```text
escalate when salience > 0.80
stay active until salience < 0.55
```

Actual thresholds must be learned/tuned empirically.

---

## 23. Cooldowns

After an event is handled, repeated identical events should not constantly interrupt the user.

A cooldown can suppress repeated notifications while retaining the underlying events.

Example:

```text
Repeated low-value notification
  -> notify once
  -> cooldown
  -> aggregate additional instances
```

Critical events can bypass cooldown.

---

## 24. Attention debt

If the system repeatedly defers an event, it can accumulate an “attention debt.”

Example:

```text
Event repeatedly deferred
       |
       v
importance remains high
       |
       v
attention debt increases
       |
       v
forced re-evaluation
```

This prevents important background events from remaining permanently ignored.

Attention debt should be bounded and policy-controlled.

---

## 25. Background investigation budgets

A low-priority event must not start unlimited reasoning.

Each background investigation receives:

- time budget;
- CPU/GPU budget;
- maximum model escalation;
- maximum number of tool calls;
- expiration time;
- stop conditions.

If the budget is exhausted, the system stores the result and stops unless a new event justifies escalation.

---

## 26. Attention and resource pressure

When GPU memory or CPU resources become constrained:

```text
Critical attention -> preserved
Active user task -> preserved
High-value monitoring -> degraded if safe
Speculative cognition -> suspended
Ephemeral perception -> reduced
```

This ensures the assistant remains responsive instead of exhausting the machine trying to notice everything perfectly.

---

## 27. Attention and offline mode

Offline operation must preserve local attention.

Internet-dependent enrichment disappears, but local events continue:

- microphone;
- local sound detection;
- local vision;
- OCR;
- local applications;
- timers;
- local files;
- local memory;
- local models.

The system should explicitly mark missing online evidence rather than behaving as though the Internet still exists.

---

## 28. Attention and model routing

The Attention Cortex does not itself become the model router.

It may request:

```text
semantic escalation required
```

The Cognitive Router then chooses the appropriate model.

Example:

```text
cheap classifier
     |
     v
ambiguous event
     |
     v
request semantic analysis
     |
     v
medium LLM
     |
     +---- sufficient -> decision
     |
     +---- insufficient -> large LLM
```

This keeps attention and model selection separate but coordinated.

---

## 29. User-configurable attention

Users should be able to express natural preferences such as:

- “Don't interrupt me for ordinary notifications.”
- “Tell me immediately if something from this project is urgent.”
- “Always alert me about security events.”
- “Don't notify me about routine email while I'm presenting.”

These become policy/Preference objects.

The system should not need a hard-coded branch for every sentence.

The preference engine converts natural-language preferences into structured constraints that the Attention Cortex can apply.

---

## 30. Learned attention

The system can learn from feedback:

```text
Assistant interrupted
User: "That wasn't important."
       |
       v
negative feedback
       |
       v
learning candidate
```

Or:

```text
Assistant did not interrupt
User: "You should have told me immediately."
       |
       v
positive escalation evidence
```

Learning should update a candidate preference/model rather than silently rewriting core policy after one interaction.

---

## 31. Attention explanation

For meaningful interruptions, the system should retain a compact explanation.

Example:

```text
Why interrupted:
- sender classified as high importance
- deadline detected
- related to active project
- urgency increased
- current task was interruptible
```

This explanation is generated from structured evidence, not reconstructed from an LLM's unreliable memory.

---

## 32. False-positive control

Attention must explicitly measure false positives.

Too many interruptions cause:

- user annoyance;
- habituation;
- reduced trust;
- unnecessary compute.

The system should track:

- interruption rate;
- user dismissal rate;
- correction rate;
- missed-event reports;
- average time to escalation;
- repeated-event suppression.

These metrics can guide tuning.

---

## 33. False-negative control

False negatives are more dangerous for certain event classes.

Therefore event categories may have different risk tolerances.

Example:

```text
Routine notification:
  tolerate false negatives

Security event:
  tolerate fewer false negatives

System emergency:
  tolerate very few false negatives
```

The risk profile belongs to the policy layer.

---

## 34. Attention as a graph

Attention can be modeled as relationships:

```text
Event
 |
 +--> Goal relevance
 |
 +--> Task relevance
 |
 +--> User preference
 |
 +--> Time/deadline
 |
 +--> Other events
 |
 +--> Source trust
 |
 +--> Potential consequence
```

This graph-like structure is more expressive than a single static priority number.

---

## 35. Attention candidate generation

The system should generate candidate events from:

- direct user input;
- sensor observations;
- external integrations;
- task state changes;
- goal deadlines;
- memory retrieval results;
- health events;
- resource events;
- scheduled monitors;
- capability changes.

The Scheduler then decides which candidates deserve computation or user attention.

---

## 36. Self-triggering cognition

The assistant can initiate its own internal processing without an external user message through **event-driven triggers**.

Examples:

```text
Timer expired
Deadline approaching
Monitoring obligation fired
New email received
Task dependency completed
Model failure detected
Resource recovered
Memory obligation unresolved
```

This is not an LLM spontaneously “waking up.”

The OS runtime generates an event, and deterministic scheduling starts a bounded cognitive cycle.

This is the correct mechanism for autonomous behavior.

---

## 37. Preventing self-trigger loops

Every autonomous trigger must have:

- source event;
- trigger policy;
- maximum recursion/depth;
- cooldown where appropriate;
- resource budget;
- expiration;
- stop condition.

A cognitive result that generates another cognitive result indefinitely must eventually be stopped.

---

## 38. Attention state persistence

Attention state should survive short interruptions and system restarts where necessary.

Persistent state may include:

- active monitoring obligations;
- queued important events;
- acknowledged events;
- cooldowns;
- deferred high-value events;
- active task attention leases.

Ephemeral state may be safely discarded according to policy.

---

## 39. Testing strategy

The Attention Cortex requires scenario-based testing rather than only unit tests.

### Scenario A — important email while busy

Expected: email is retained, evaluated, and surfaced according to urgency/relevance.

### Scenario B — strange noise initially ignored

Expected: later repetition can escalate the event.

### Scenario C — camera detects something while user is speaking

Expected: vision event is processed independently and may interrupt only if justified.

### Scenario D — event storm

Expected: backpressure/aggregation protects critical events and user interaction.

### Scenario E — false alarm

Expected: repeated false positives can be suppressed without permanently disabling the detector.

### Scenario F — offline

Expected: local attention continues without cloud enrichment.

### Scenario G — GPU pressure

Expected: speculative cognition decreases while essential interaction continues.

---

## 40. Acceptance criteria

The Attention Cortex is implementation-ready when tests demonstrate:

- important events are not lost because they lacked initial attention;
- low-value events do not constantly interrupt active work;
- event salience is multidimensional;
- attention can escalate over time;
- background monitoring is bounded;
- repeated events can be aggregated;
- multiple independent sources can corroborate observations;
- contradictory evidence can reduce confidence;
- interruption preserves the interrupted task;
- emergency events can bypass ordinary attention safely;
- attention decisions are explainable;
- user preferences modify policy without bespoke hard-coded branches;
- learned feedback does not instantly rewrite core policy;
- autonomous triggers are bounded and traceable;
- offline attention remains functional;
- resource pressure causes graceful degradation;
- the Attention Cortex does not require a large LLM for every event.

---

## 41. Binding architectural decisions

1. **Attention is dynamic, not a one-time filter.**
2. **Low attention never implies deletion of important event history.**
3. **Importance, urgency, relevance, confidence, and interruption cost remain distinct.**
4. **Cheap processing precedes expensive reasoning.**
5. **Background monitoring is bounded.**
6. **Events can escalate after initially being ignored.**
7. **Emergency authority is not granted by an LLM alone.**
8. **Attention does not own model selection.**
9. **Attention does not own memory retention.**
10. **User preferences are represented as policy data, not endless hard-coded cases.**
11. **Autonomous cognition begins from explicit event-driven triggers.**
12. **Every autonomous loop has a bounded termination policy.**

---

## 42. Summary

The Attention Cortex gives the Cognitive OS something closer to a human-like attentional system without pretending that a single neural network must constantly process everything.

The key mechanism is **continuous lightweight awareness with selective deep attention**.

The assistant can therefore be occupied with one task while still maintaining low-cost awareness of other channels. An event that initially looks unimportant can remain alive, accumulate evidence, become connected to a goal, cross an escalation threshold, and interrupt the user later.

This architecture solves a fundamental problem in autonomous assistants:

> The assistant does not have to watch everything deeply all the time; it only has to make sure that potentially important things remain observable and capable of escalating.
