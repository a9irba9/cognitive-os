# Cognitive OS — Goal, Attention, Interruption & Proactive Assistance Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

This document defines how the Cognitive OS decides what matters now, what can wait, when an active task should be interrupted, and when the assistant should act proactively.

The architecture connects the Goal Manager, Attention Cortex, event system, scheduler, notification layer, user-presence signals and emergency handling.

## 2. Core principle

The assistant must not treat every event as equally important.

```text
EVENT ≠ ATTENTION ≠ INTERRUPTION
```

An event becomes an interruption only when its urgency, relevance and delivery policy justify preempting the user's current interaction.

## 3. Goal hierarchy

Goals exist at multiple levels:

```text
SYSTEM GOALS
USER GOALS
PROJECT GOALS
TASK GOALS
SUBTASKS
BACKGROUND OBJECTIVES
```

## 4. Goal representation

Conceptually:

```text
Goal {
  id,
  description,
  priority,
  urgency,
  deadline,
  status,
  dependencies,
  interruption_policy,
  notification_policy,
  resource_budget
}
```

## 5. Goal states

```text
PROPOSED
READY
RUNNING
BLOCKED
WAITING
PAUSED
COMPLETED
FAILED
CANCELLED
EXPIRED
```

## 6. Goal priority

Priority is not simply a fixed number.

It can depend on:

- urgency;
- importance;
- deadline;
- consequences;
- user preference;
- dependencies;
- current context.

## 7. Goal scheduling

The Goal Manager selects the next useful action from available goals while respecting resource and permission constraints.

## 8. Active task

At any moment, the assistant may have one or more active computational tasks, but only a subset should compete for user attention.

## 9. Background goals

Long-running goals can continue without constantly involving the user.

Examples:

- monitoring an inbox;
- indexing documents;
- maintaining memory;
- checking a build;
- researching a topic.

## 10. Attention architecture

The Attention Cortex receives events from:

- user input;
- sensors;
- applications;
- email/messages;
- timers;
- tools;
- system health;
- security subsystem;
- background goals.

## 11. Event representation

```text
Event {
  id,
  source,
  type,
  timestamp,
  payload,
  confidence,
  urgency,
  relevance,
  sensitivity,
  expiration
}
```

## 12. Event is not a message

An event is machine state. It may or may not produce a user-facing message.

## 13. Event pipeline

```text
EVENT
 ↓
VALIDATE
 ↓
CLASSIFY
 ↓
CORRELATE
 ↓
SCORE
 ↓
POLICY
 ↓
QUEUE / ACT / INTERRUPT / IGNORE
```

## 14. Event validation

Malformed, duplicated or untrusted events should be rejected or isolated.

## 15. Event correlation

Related events should be grouped into one situation where possible.

Example:

```text
10 email notifications
 ↓
one mail-thread situation
```

## 16. Deduplication

Repeated sensor or system events should not repeatedly interrupt the user.

## 17. Attention score

A conceptual score can combine:

```text
importance
+ urgency
+ user relevance
+ deadline proximity
+ safety impact
+ confidence
− interruption cost
− noise
```

The exact scoring model can evolve.

## 18. Hard overrides

Some classes should bypass ordinary scoring.

Examples:

- critical security event;
- emergency condition;
- explicit user-requested alert;
- imminent destructive operation requiring confirmation.

## 19. User attention states

The OS can model states such as:

```text
AVAILABLE
FOCUSED
BUSY
IN_MEETING
AWAY
SLEEPING
DO_NOT_DISTURB
UNKNOWN
```

## 20. Presence signals

Presence may be inferred from explicit status, keyboard/mouse activity, calendar state or other permitted signals.

Presence inference should remain probabilistic unless explicitly configured otherwise.

## 21. Interruption policy

Every background goal/event should have an interruption policy.

Example:

```text
NEVER_INTERRUPT
INTERRUPT_IF_URGENT
INTERRUPT_IF_CRITICAL
INTERRUPT_ANYTIME
ASK_FIRST
```

## 22. Notification policy

Notification policy is separate from interruption policy.

An event can be recorded without immediately interrupting the user.

## 23. Delivery channels

Potential channels:

- desktop notification;
- assistant voice;
- visual UI;
- laptop display;
- phone notification;
- email/message;
- task queue.

## 24. Channel selection

Choose based on:

- urgency;
- availability;
- user preferences;
- privacy;
- context;
- device state.

## 25. Escalation

An unresolved important event can escalate gradually.

```text
silent record
 ↓
notification
 ↓
repeat notification
 ↓
voice/visible interruption
 ↓
critical alert
```

## 26. Escalation timers

Each escalation step should have a bounded delay and policy.

## 27. No infinite notifications

Repeated delivery must have rate limits and deduplication.

## 28. Expiring events

Events whose relevance expires should automatically disappear from the active queue.

## 29. Emergency classification

The system should distinguish:

```text
NORMAL
IMPORTANT
URGENT
CRITICAL
EMERGENCY
```

These labels should represent operational policy rather than emotional language.

## 30. Email urgency

Incoming email can be assigned an estimated urgency based on:

- sender/context;
- content;
- deadline;
- explicit urgency markers;
- user relationship;
- current goals.

The classifier should produce a confidence score rather than pretending certainty.

## 31. Email interruption example

A routine newsletter:

```text
store → summarize later
```

An important work deadline:

```text
store → notify
```

A genuinely critical event under configured policy:

```text
interrupt current task
```

## 32. Emergency metadata

The original source does not need to contain a manually hard-coded "emergency" field.

The system can derive an urgency assessment from structured content, source metadata and policy.

## 33. Human confirmation

For ambiguous high-impact alerts, the system can notify the user without taking external action.

## 34. Current-task interruption decision

The decision should conceptually evaluate:

```text
incoming event
current task
current user state
urgency
relevance
consequence of delay
interruption cost
policy
```

## 35. Interruption matrix

Example:

| Event | User focused | User idle | Action |
|---|---|---|---|
| low relevance | no | no | queue |
| important | maybe | yes | notify |
| urgent | yes | yes | interrupt |
| critical | yes | yes | immediate |
| security emergency | yes | yes | emergency policy |

This is illustrative; final policy is configurable.

## 36. Current-task protection

The assistant should avoid interrupting a fragile or high-value user operation for low-value events.

## 37. Interruptibility metadata

Active tasks can expose:

```text
interruptibility
checkpoint_available
side_effect_risk
resume_cost
```

## 38. Safe interruption

If a task can be safely paused, the Runtime can checkpoint it before switching attention.

## 39. Unsafe interruption

If interruption could cause data loss or unsafe state, the scheduler should defer unless the event is sufficiently critical.

## 40. User attention budget

The OS should treat interruptions as a scarce resource.

## 41. Notification budget

The system can limit routine notifications per time period.

## 42. Importance aggregation

Several related events can be summarized into one notification.

## 43. Digest mode

Low-priority information can be accumulated into:

```text
morning digest
hourly digest
task-completion digest
```

## 44. Quiet hours

User-configured quiet periods should suppress ordinary notifications.

## 45. Critical override

Explicitly configured critical classes may override quiet hours.

## 46. Do-not-disturb

DND should modify delivery, not erase events.

## 47. Deferred attention

Suppressed events remain available for later retrieval according to retention policy.

## 48. Context-aware notification

The same event can have different interruption values depending on current task.

## 49. Example

If the user is writing a document, a related project deadline may be highly relevant.

If the user is watching a movie, the same deadline may still matter but can be delivered differently unless urgent.

## 50. Goal conflict

When two goals compete, the Goal Manager should evaluate priority, deadline, dependencies and user policy.

## 51. Goal preemption

A higher-priority goal may pause a lower-priority goal.

## 52. Preemption safety

Preemption should respect checkpoint and side-effect state.

## 53. Goal resumption

Paused goals return to a queue with their remaining state.

## 54. Goal starvation

Low-priority tasks should not be permanently ignored.

Aging or fairness mechanisms can gradually increase their scheduling priority.

## 55. Resource-aware attention

An event may be important but expensive to investigate.

The assistant can first perform a cheap classification before waking a large model.

## 56. Tiered attention processing

```text
rule/filter
 ↓
small classifier
 ↓
medium model
 ↓
large model
```

Use the cheapest adequate layer.

## 57. Attention cache

Repeated event patterns can use cached classifications where safe.

## 58. Model escalation

Uncertain high-impact events can be escalated to stronger models.

## 59. Confidence threshold

Low-confidence classification should not silently produce high-impact autonomous behavior.

## 60. Human-in-the-loop threshold

When the consequence is high and confidence is insufficient, ask the user.

## 61. Proactive assistance

The assistant can act before an explicit request when it has a strong reason to believe the action is useful and authorized.

## 62. Proactivity classes

```text
P0 — passive
P1 — prepare
P2 — recommend
P3 — execute low-risk action
P4 — execute consequential action only with explicit policy
```

## 63. Proactive preparation

Examples:

- prefetch relevant documents;
- prepare a draft;
- summarize a meeting transcript;
- stage information for a likely upcoming task.

## 64. Proactive recommendation

The assistant can suggest an action without performing it.

## 65. Proactive execution

Only low-risk, policy-authorized actions should occur automatically by default.

## 66. Proactive side-effect boundary

A prediction of what the user might want is not itself authorization.

## 67. Expected-value model

Proactivity can consider:

```text
expected benefit
× probability of usefulness
− cost
− interruption risk
− privacy risk
− side-effect risk
```

## 68. Proactive budget

Background proactive work should have explicit resource limits.

## 69. Proactive cooldown

After performing a proactive action, avoid repeating it until the relevant state changes.

## 70. User feedback

If the user repeatedly rejects a proactive behavior, its confidence should decline.

## 71. Positive feedback

Repeated acceptance can increase preference confidence, but should not automatically create high-impact permissions.

## 72. Proactive learning boundary

Learned preference:

```text
user likes meeting summaries
```

is different from authorization:

```text
send meeting summary externally
```

## 73. Anticipatory context

The assistant can predict what information may be useful next and prepare retrieval candidates.

## 74. Context prefetch

Prefetching should avoid unnecessary exposure of sensitive data to models or external services.

## 75. Deadline awareness

Upcoming deadlines can increase goal priority and attention relevance.

## 76. Calendar integration

Calendar state can inform attention policy if the user has authorized access.

## 77. Meeting mode

During meetings, the assistant can reduce ordinary interruptions while allowing configured critical events.

## 78. Focus mode

During focused work, the assistant should favor batching and defer low-priority events.

## 79. Away mode

When the user is away, the system can accumulate events and perform authorized background tasks.

## 80. Return-to-user summary

When the user returns, the assistant can present a compact prioritized summary rather than a flood of notifications.

## 81. Attention queue

The queue should support:

```text
priority
expiry
source
related_goal
notification_state
acknowledgement
```

## 82. Acknowledgement

The user can acknowledge an event without necessarily completing its associated task.

## 83. Snooze

Events can be postponed until a specific time or state.

## 84. Escalation after snooze

If the event remains relevant, it can re-enter attention after the snooze period.

## 85. User dismissal

Dismissal should record whether the event is:

```text
ignored once
ignored permanently
not relevant
already handled
```

## 86. Learning from dismissal

Repeated dismissals can reduce relevance for similar future events.

## 87. Avoiding overlearning

One dismissal should not necessarily teach a permanent rule.

## 88. Attention memory

The system can remember patterns such as:

```text
user usually wants build-failure alerts immediately
```

within appropriate scope.

## 89. Alert grouping

Related alerts can form a situation object:

```text
Situation: deployment failure
 ├─ build failed
 ├─ test failed
 └─ deployment blocked
```

The user receives one meaningful update rather than three interruptions.

## 90. Situation lifecycle

```text
DETECTED
ACTIVE
ESCALATING
RESOLVED
EXPIRED
```

## 91. Resolution detection

The system should remove/escalate an alert when the underlying situation changes.

## 92. False alarm handling

If an alert is later shown to be false, its classifier confidence should be updated.

## 93. Attention provenance

A user-facing alert should be traceable to its source event and classification logic.

## 94. Explainable interruption

The assistant should be able to say at a high level:

```text
I interrupted because this matched your configured critical-alert policy and appeared time-sensitive.
```

## 95. No hidden chain-of-thought

Explanation should expose policy reasons and evidence, not private internal reasoning traces.

## 96. Emergency path

```text
critical event
 ↓
validation
 ↓
emergency policy
 ↓
interruptibility check
 ↓
immediate notification / emergency action
```

## 97. Emergency action boundary

Even emergency classification does not automatically authorize arbitrary external actions.

Authorization remains enforced by the Security layer.

## 98. Emergency cancellation

The user should be able to stop emergency automation where policy permits.

## 99. Safety-first escalation

When an event could have serious consequences but confidence is low, the safest useful action may be to alert the user rather than autonomously act.

## 100. Sensor integration

Laptop camera events enter the same attention pipeline.

Example:

```text
camera detects smoke-like visual pattern
 ↓
local classifier
 ↓
Desktop attention
 ↓
stronger verification
 ↓
critical event if confirmed
```

The system should not treat a single uncertain visual classification as a guaranteed emergency.

## 101. Cross-modal confirmation

Where useful, combine:

- camera;
- microphone;
- system sensors;
- application state;
- user context.

## 102. Attention confidence

Confidence should accompany classifications and influence escalation.

## 103. Attention safety

High-impact automatic action requires both:

```text
sufficient confidence
AND
sufficient authority
```

## 104. Attention and permissions

The Attention Cortex may decide **that** the user should be interrupted, but the Security system decides whether the assistant may perform any external action.

## 105. Attention and Goal Manager

Attention can reprioritize goals, but should not silently rewrite user goals.

## 106. Goal modification

A goal can be automatically reprioritized by policy-driven events, but major goal changes should be visible and auditable.

## 107. User command precedence

A new explicit user request generally becomes high-priority input, subject to safety and system constraints.

## 108. Conversational continuity

When an interruption occurs, the Context Manager should preserve enough state to resume the prior conversation/task.

## 109. Interrupt stack

The runtime can maintain:

```text
current task
 ↓
interruption task
 ↓
interruption subtask
```

with bounded nesting.

## 110. Interrupt depth limit

Prevent unbounded chains of interruptions.

## 111. Context restoration

After handling an interruption, the assistant should restore the prior task state when appropriate.

## 112. Interrupted task summary

The runtime can store a compact checkpoint:

```text
task state
next action
important context
resources held
```

## 113. Attention starvation prevention

A stream of urgent-but-not-critical events should not permanently prevent completion of important work.

## 114. Burst handling

During event storms, aggregate and prioritize rather than process every event sequentially through the largest model.

## 115. Backpressure

Event producers should respect queue limits and processing capacity.

## 116. Event shedding

Low-value events can be sampled or dropped under load when retention policy permits.

## 117. Audit of dropped events

For important event classes, dropped/aggregated events should still be observable in telemetry.

## 118. Attention resource manager

The system can budget:

```text
notifications/hour
voice interruptions/hour
large-model attention calls
background CPU
background network
```

## 119. Attention optimization

The objective is not maximum notification frequency; it is maximum useful awareness with minimum unnecessary interruption.

## 120. User-specific adaptation

Attention behavior can learn from explicit preferences and repeated feedback.

## 121. Safe personalization

Personalized attention rules remain subordinate to hard security and safety policy.

## 122. Multi-device delivery

If the desktop is unavailable, an urgent event may be delivered through the laptop or another authorized device.

## 123. Device-aware delivery

The system selects a channel based on:

- device online state;
- user presence;
- privacy;
- urgency;
- availability.

## 124. Delivery acknowledgment

For critical notifications, the system may track whether the user acknowledged the alert.

## 125. Escalation on non-acknowledgment

Only configured critical classes should escalate automatically.

## 126. No spam escalation

Escalation should have hard bounds.

## 127. Notification privacy

Sensitive notification previews should be suppressed on shared or untrusted displays.

## 128. Shared-device policy

The OS should know whether a delivery surface is considered private.

## 129. Voice privacy

Sensitive information should not be spoken aloud when the environment is not trusted.

## 130. Attention security

External content cannot directly set its own priority to emergency.

## 131. Priority spoofing resistance

A malicious email saying "URGENT" is evidence, not authoritative priority.

## 132. Source reputation

Sender/source metadata can influence classification but should not be the sole authority for high-impact action.

## 133. Policy-controlled emergency sources

The user may designate trusted sources whose alerts receive stronger priority.

## 134. Alert authentication

Security/system alerts should originate from authenticated internal services.

## 135. Attention attack resistance

The system should defend against notification flooding intended to exhaust attention.

## 136. Attention denial-of-service

Rate limiting, aggregation and source quarantine can mitigate alert storms.

## 137. User override

The user can change attention mode, snooze classes, mute sources or invoke DND.

## 138. Policy persistence

Attention preferences should be stored separately from transient event state.

## 139. Temporary overrides

A temporary mode such as "don't interrupt me for 2 hours" should expire automatically.

## 140. Project-specific attention

A project can define higher priority for certain event classes without changing global behavior.

## 141. Example

During a production deployment project:

```text
build failure → high priority
newsletter → low priority
```

Outside the project, the same build event may be less relevant.

## 142. Contextual relevance

Relevance can be computed from active goals, projects and recent interactions.

## 143. Semantic event matching

The assistant can use embeddings/models to identify whether an incoming event relates to current goals.

## 144. Deterministic guardrails

Semantic relevance should not override explicit privacy or notification policies.

## 145. Attention planning

The Goal Manager can schedule future attention tasks such as:

```text
remind user at 5 PM
review inbox tomorrow
check build every 15 minutes
```

## 146. Timer service

Scheduled attention should use a deterministic timer service rather than relying on an LLM remembering the time.

## 147. Recurring attention

Recurring tasks should have explicit schedules and cancellation rules.

## 148. Missed schedule

If the system was offline when a scheduled task was due, the scheduler should determine whether to run immediately, skip or notify.

## 149. Deadline proximity

As a deadline approaches, attention priority can increase according to policy.

## 150. Final architecture

```text
                       EVENTS
                         │
                         ▼
                ┌─────────────────┐
                │ EVENT VALIDATOR │
                └────────┬────────┘
                         ▼
                ┌─────────────────┐
                │ ATTENTION CORTEX│
                │ classify/score  │
                └───────┬─────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       IGNORE         QUEUE        INTERRUPT
          │             │             │
          │             ▼             ▼
          │         DIGEST/NOTIFY  GOAL PREEMPT
          │             │             │
          └─────────────┼─────────────┘
                        ▼
                 GOAL MANAGER
                        │
                        ▼
                   SCHEDULER
                        │
                        ▼
                    RUNTIME
                        │
                        ▼
                  TASK / TOOL
```

## 151. Design conclusion

The Cognitive OS should not simply react to everything it can observe.

It should maintain a disciplined hierarchy:

```text
observe
→ understand relevance
→ assess urgency
→ respect user attention
→ decide whether to notify
→ decide whether to interrupt
→ decide whether action is authorized
→ execute if permitted
→ return to the previous task
```

The central principle is:

> **The assistant should be aware enough to notice what matters, disciplined enough to ignore what does not, and respectful enough to interrupt the user only when the value of interruption justifies its cost.**
