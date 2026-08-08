# Cognitive OS — Event Bus & Universal Event Model v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Cognitive Kernel specification v1.0 and Architecture Invariants v1.0

---

## 1. Purpose

The Event Bus is the nervous-system-like communication layer of the Cognitive OS. It allows perception, cognition, memory, tools, runtime services, user interfaces, distributed nodes, and health systems to communicate without becoming tightly coupled.

Everything important that happens in the system should be representable as an event:

- user speech
- recognized text
- camera observations
- OCR results
- sound detections
- emails
- application notifications
- file changes
- timers
- tool results
- model failures
- memory retrievals
- resource pressure
- network changes
- device/node changes
- goal changes
- task transitions
- security events
- system errors

The Event Bus is not merely a message queue. It is part of the architecture's causal and observability model.

---

## 2. Architectural goals

The Event Bus must provide:

1. Loose coupling between components.
2. Stable event identity.
3. Ordering where ordering is meaningful.
4. Explicit event provenance.
5. Delivery guarantees appropriate to event class.
6. Priority and urgency metadata.
7. Retention according to event importance.
8. Replay/recovery support where required.
9. Correlation across multi-step tasks.
10. Local-first operation.
11. Distributed-node support.
12. Security and trust metadata.
13. Backpressure and overload handling.
14. Observability.
15. Event deduplication where necessary.

---

## 3. Fundamental rule

An event describes **something that happened or was observed**.

A command describes **something a component is being asked to do**.

These must not be conflated.

Example:

```text
Event:
  "Email received from X"

Command:
  "Retrieve the email body"

Result Event:
  "Email body retrieved"
```

This distinction prevents an arbitrary external input from masquerading as an authorized command.

---

## 4. High-level architecture

```text
                  +---------------------------+
                  |       EVENT PRODUCERS      |
                  |                           |
                  | Voice | Vision | OS | UI  |
                  | Email | Timer | Tools | Net|
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |     EVENT INGESTION GATE   |
                  | schema / identity / trust  |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |        EVENT BUS           |
                  | routing / queues / topics  |
                  | priority / backpressure    |
                  +------+------+------+-------+
                         |      |      |
              +----------+      |      +-----------+
              v                 v                  v
       +------------+    +------------+     +------------+
       | Cognitive  |    | Memory     |     | Observability|
       | Kernel     |    | subsystem  |     | / Audit     |
       +------------+    +------------+     +------------+
              |
              v
       +----------------+
       | Commands /     |
       | Capability Bus |
       +--------+-------+
                |
                v
           Runtime / Tools
                |
                v
            Result Events
                |
                +---------> Event Bus
```

---

## 5. Event lifecycle

```text
PRODUCED
   |
   v
INGESTED
   |
   v
VALIDATED
   |
   v
CLASSIFIED
   |
   v
ROUTED
   |
   +----> QUEUED
   |        |
   |        v
   |      DELIVERED
   |
   v
CONSUMED
   |
   v
ACKNOWLEDGED
   |
   v
RETAINED / ARCHIVED / EXPIRED
```

A failure may move an event into retry, dead-letter, quarantine, or recovery state depending on event policy.

---

## 6. Universal event envelope

Every event uses a common envelope.

Conceptual schema:

```text
EventEnvelope
├── event_id
├── event_type
├── event_version
├── created_at
├── observed_at
├── producer
├── producer_instance
├── source_node
├── correlation_id
├── causation_id
├── parent_event_id
├── sequence
├── payload
├── payload_schema
├── confidence
├── importance
├── urgency
├── relevance
├── privacy_class
├── trust_class
├── interruptibility
├── retention_class
├── expiration
├── delivery_class
├── security_context
└── trace_context
```

Not every field must always be populated with a non-null value, but the envelope must provide a consistent place for each concept.

---

## 7. Event identity

### Event ID

Every event receives a globally unique identifier within the system's operational identity domain.

Event IDs must be immutable.

### Correlation ID

Groups events belonging to one logical operation.

Example:

```text
User request
  correlation_id = C1

  -> memory query
  -> model request
  -> tool command
  -> tool result
  -> verification
```

All can retain `C1`.

### Causation ID

Identifies the immediate event or command that caused the current event.

This enables causal reconstruction.

---

## 8. Event taxonomy

A controlled taxonomy prevents every component from inventing incompatible meanings.

### 8.1 Input events

- `user.speech.detected`
- `user.text.received`
- `user.gesture.detected`
- `user.ui_action`

### 8.2 Audio events

- `audio.segment.detected`
- `audio.speech.detected`
- `audio.transcription.available`
- `audio.sound_event.detected`
- `audio.source.classified`

### 8.3 Vision events

- `vision.frame.available`
- `vision.motion.detected`
- `vision.ocr.available`
- `vision.object.detected`
- `vision.scene.changed`
- `vision.screen_state.changed`

### 8.4 External-information events

- `email.received`
- `calendar.event.changed`
- `notification.received`
- `network.state.changed`
- `web.resource.available`

### 8.5 Memory events

- `memory.obligation.created`
- `memory.retrieval.started`
- `memory.retrieval.completed`
- `memory.consolidated`
- `memory.archive.created`

### 8.6 Cognitive events

- `goal.created`
- `goal.updated`
- `task.created`
- `task.state.changed`
- `plan.created`
- `plan.invalidated`
- `reasoning.completed`
- `escalation.requested`

### 8.7 Capability/tool events

- `capability.discovered`
- `capability.health.changed`
- `tool.requested`
- `tool.completed`
- `tool.failed`
- `skill.created`
- `skill.validation.completed`

### 8.8 Resource events

- `resource.pressure.changed`
- `model.loaded`
- `model.unloaded`
- `gpu.memory.pressure`
- `thermal.state.changed`

### 8.9 Security/governance events

- `permission.requested`
- `permission.granted`
- `permission.denied`
- `policy.violation.detected`
- `security.anomaly.detected`
- `network.data_transfer.requested`

### 8.10 System events

- `component.started`
- `component.stopped`
- `component.health.changed`
- `system.offline`
- `system.online`
- `system.emergency_stop`
- `system.error`

---

## 9. Event priority

Priority must not be equivalent to urgency.

### Importance

How significant the event is to the user's goals or system integrity.

### Urgency

How quickly action may be required.

### Relevance

How related the event is to current goals/tasks.

### Confidence

How reliable the observation is.

A useful event can therefore have combinations such as:

```text
High importance + low urgency
Low importance + high urgency
High relevance + low confidence
Low relevance + high confidence
```

This separation is critical for correct attention behavior.

---

## 10. Interruptibility metadata

Every event that may reach the attention system should indicate whether it is:

- non-interrupting;
- background-only;
- user-visible when convenient;
- interruptible;
- emergency-capable.

This is an input to the Scheduler, not an instruction to bypass it.

---

## 11. Delivery classes

Different events require different guarantees.

### Ephemeral

May be dropped if stale.

Example: high-frequency camera frame availability.

### Best effort

Delivery is desirable but loss is tolerable.

### Durable

Must survive temporary consumer failure.

Example: important email event.

### Critical

Must be durably recorded and processed according to a strict policy.

Example: emergency or security events.

---

## 12. Retention classes

Events should not all be stored forever.

### R0 — transient

Used only for immediate processing.

### R1 — short-term

Retained for debugging/recent context.

### R2 — task lifetime

Retained until the associated task/goal closes plus configured grace period.

### R3 — historical

Retained for memory/traceability.

### R4 — permanent/audit

Reserved for critical governance/security/system events where policy requires durable retention.

Raw sensor streams should generally use separate storage policies rather than flooding the Event Bus with permanent records.

---

## 13. Event normalization

Different producers may describe the same semantic event differently.

The ingestion layer converts producer-specific data into canonical event types while preserving source-specific metadata.

Example:

```text
Windows notification
macOS notification
Linux desktop notification
       |
       v
notification.received
```

The Kernel should not need to know which operating system generated the event merely to reason about its semantic meaning.

---

## 14. Event trust

Event sources have different trust levels.

### Example source classes

- system-generated trusted event;
- authenticated local device;
- local application integration;
- user-generated content;
- external network content;
- untrusted document/web content.

Trust metadata affects what downstream components may safely do with an event.

External content must not be able to turn itself into a system command merely by containing imperative language.

---

## 15. Event provenance

Every transformed event should retain provenance.

Example:

```text
Camera frame
   |
   v
Vision detector
   |
   v
Object observation
   |
   v
Semantic interpretation
   |
   v
Attention event
```

The final event should be traceable back to the observation and detector/model that generated it.

This is essential for debugging hallucination-like perception errors.

---

## 16. Multiple simultaneous audio sources

The Event Bus must support multiple concurrent audio observations without forcing them into one text stream.

Example:

```text
Microphone input
   |
   +--> speech source A
   +--> speech source B
   +--> keyboard noise
   +--> door sound
   +--> background music
```

Each detection can generate separate events with timestamps, source hypotheses, confidence, and overlapping intervals.

The Audio subsystem is responsible for source separation/classification. The Event Bus preserves the resulting observations and relationships.

This means the Cognitive Kernel can reason about:

> “The user spoke while another person was talking.”

rather than receiving a single flattened transcript.

---

## 17. Multiple simultaneous visual observations

Vision may generate multiple observations from one frame or across frames:

```text
Camera frame
   |
   +--> person
   +--> document
   +--> screen
   +--> object
   +--> text region
   +--> motion
```

Each observation can become an event, while a frame/session ID links them.

The Event Bus must support relationships such as:

- same frame;
- same object track;
- same scene;
- same OCR region;
- temporal continuity.

---

## 18. Event aggregation

High-frequency perception events should not overwhelm the Kernel.

An aggregation service may combine events such as:

```text
100 camera frames
      |
      v
"Person remains present for 8 seconds"
```

or:

```text
many sound detections
      |
      v
"Repeated high-amplitude mechanical noise detected"
```

Aggregation must preserve access to source evidence where needed.

---

## 19. Debouncing and deduplication

Repeated observations may represent one underlying fact.

The Event system may deduplicate or debounce events using:

- producer ID;
- event type;
- semantic fingerprint;
- time window;
- source location;
- correlation/track ID.

Deduplication must not erase genuinely repeated events that could be meaningful.

---

## 20. Backpressure

When event production exceeds processing capacity, the Event Bus applies class-specific backpressure.

Priority order is not simply “newest wins.” Policies may include:

1. Preserve critical durable events.
2. Preserve events associated with active goals.
3. Aggregate repetitive perception events.
4. Reduce optional background processing.
5. Drop stale ephemeral events.

Backpressure state itself becomes observable through resource/system events.

---

## 21. Queue architecture

A conceptual implementation may use separate logical queues:

```text
CRITICAL
HIGH
NORMAL
BACKGROUND
EPHEMERAL
```

But priority should remain metadata rather than forcing every event into only one fixed queue. Some events can be routed to multiple consumers simultaneously.

---

## 22. Pub/sub model

Consumers subscribe to event types or semantic predicates.

Examples:

```text
Attention Scheduler:
  subscribe to important external events

Memory:
  subscribe to completed tasks and significant user facts

Observability:
  subscribe to all auditable events

Resource Manager:
  subscribe to workload/model events
```

Consumers must not be able to modify the original immutable event.

They produce new events when state changes.

---

## 23. Commands

Commands travel through a controlled command path.

Conceptual command envelope:

```text
Command
├── command_id
├── command_type
├── requester
├── task_id
├── goal_id
├── capability_id
├── arguments
├── authorization_context
├── risk_class
├── timeout
├── cancellation_policy
├── expected_result
└── trace_context
```

Commands must pass the appropriate governance layer before execution.

---

## 24. Command/result separation

Example:

```text
Kernel
  |
  | Command: send_email
  v
Governance
  |
  v
Runtime
  |
  v
Email service
  |
  v
Result Event: email.sent
```

If the email service fails:

```text
Result Event: email.send_failed
```

The Kernel must not infer success from the command being accepted.

---

## 25. Replay

Replay is useful for:

- debugging;
- testing;
- failure recovery;
- evaluating new attention algorithms;
- evaluating new routing algorithms;
- reproducing decisions.

Replay must distinguish between:

- deterministic historical events;
- external state that may have changed;
- model outputs that may not reproduce exactly;
- side effects that must never be replayed automatically.

A replay environment must therefore support **simulation mode**.

---

## 26. Exactly-once vs at-least-once

The architecture should not assume exactly-once delivery everywhere.

For important events, consumers should be designed to tolerate duplicate delivery through idempotency keys and event IDs.

Where duplicate side effects are dangerous, the Runtime must enforce idempotency.

This is more robust than depending on a perfect message broker guarantee.

---

## 27. Distributed-node events

The desktop and laptop can operate as separate nodes.

A node event contains:

- node ID;
- authenticated identity;
- capability declaration;
- clock metadata;
- connection status;
- event origin.

Example:

```text
Laptop camera
    |
    v
vision.ocr.available
source_node = laptop-vision
    |
    v
Desktop Event Bus
    |
    v
Cognitive Kernel
```

The desktop must be able to distinguish a legitimate node event from arbitrary LAN traffic.

---

## 28. Clock and ordering

Distributed systems cannot rely on perfectly synchronized clocks.

Events should retain:

- producer timestamp;
- ingestion timestamp;
- sequence where available;
- causation/correlation metadata.

The system should distinguish **event time** from **processing time**.

Ordering should be established only where semantically necessary.

---

## 29. Security model

The Event Bus is a security boundary.

Requirements:

- authenticated producers for privileged event classes;
- authorization for sensitive subscriptions;
- encrypted inter-node transport;
- schema validation;
- payload size limits;
- rate limits where needed;
- event provenance;
- protection against event injection;
- protection against replay attacks for commands/security-sensitive events.

External content must never receive a privileged producer identity merely because it entered through a trusted application.

---

## 30. Privacy model

Event metadata must classify privacy.

Example classes:

```text
PUBLIC
INTERNAL
PERSONAL
SENSITIVE
HIGHLY_SENSITIVE
CREDENTIAL
```

Consumers should subscribe according to least privilege.

A general observability consumer should not automatically receive raw highly sensitive payloads merely because it needs system health information.

---

## 31. Event expiration

Some events become meaningless after a deadline.

Example:

```text
"Doorbell rang 30 minutes ago"
```

may be less urgent than:

```text
"Doorbell ringing now"
```

Events can therefore carry an expiration or freshness policy.

Expired events should not be presented as current facts.

---

## 32. Event-derived facts vs observations

The system must distinguish:

```text
Observation:
  OCR detected the word "urgent".

Interpretation:
  The document may be urgent.

Fact:
  User classified this document as urgent.
```

These should not be represented as identical event types.

This prevents perception or model inference from silently becoming authoritative truth.

---

## 33. Event-driven attention example

Suppose the assistant is generating a response.

At the same time:

```text
Event A: normal application notification
Event B: important email
Event C: loud unknown sound
Event D: camera detects movement
```

All four enter the Event Bus.

The Scheduler evaluates them independently.

Possible outcome:

```text
A -> queue
B -> interrupt candidate
C -> investigate in background
D -> ignore/aggregate
```

If the loud sound becomes repeated and high-confidence:

```text
C1 + C2 + C3 + C4
       |
       v
aggregated sound event
       |
       v
attention escalation
```

This solves the problem where a single fixed attention snapshot would miss an important event.

---

## 34. Event-to-memory pipeline

Not every event becomes long-term memory.

```text
Event
  |
  v
Significance assessment
  |
  +--> transient only
  |
  +--> task context
  |
  +--> episodic memory
  |
  +--> semantic candidate
  |
  +--> procedural learning candidate
```

Memory policy decides what survives.

---

## 35. Event-to-learning pipeline

Learning candidates should arise from events such as:

- user corrections;
- repeated successful workflows;
- repeated failures;
- explicit preferences;
- tool outcomes;
- capability discoveries.

The Learning subsystem should not automatically rewrite core behavior from one event. It should create a candidate update with evidence and confidence.

---

## 36. Health events

Component failures are themselves events.

Example:

```text
model.runtime.unavailable
```

can trigger:

```text
Health Manager
   -> Capability Graph update
   -> Cognitive Kernel reevaluation
   -> fallback model selection
```

This avoids hard-coding failure recovery into every component.

---

## 37. Emergency event path

Emergency events require a fast path.

```text
Emergency source
      |
      +----> Emergency Controller
      |
      +----> Event Bus for traceability
```

The emergency stop mechanism must not wait for normal LLM reasoning.

The Event Bus records the event, but the safety action is controlled below the model layer.

---

## 38. Event schemas and versioning

Every event type has a version.

A schema change must not silently break old consumers.

Example:

```text
email.received.v1
email.received.v2
```

Consumers should declare supported versions or use a compatibility adapter.

Old events retained for replay must remain interpretable through schema migration rules.

---

## 39. Event contracts

Each event type specification must define:

1. Purpose.
2. Producer(s).
3. Consumer(s).
4. Payload schema.
5. Required metadata.
6. Optional metadata.
7. Confidence semantics.
8. Importance/urgency semantics.
9. Privacy class.
10. Trust requirements.
11. Delivery guarantee.
12. Retention policy.
13. Expiration policy.
14. Deduplication strategy.
15. Failure behavior.
16. Version compatibility.

---

## 40. Observability requirements

The Event Bus should expose:

- event throughput;
- queue depth;
- consumer lag;
- dropped event counts;
- retry counts;
- dead-letter counts;
- event latency;
- producer errors;
- schema violations;
- authorization failures;
- duplicate detection;
- retention activity.

These metrics should themselves be observable without exposing sensitive payloads.

---

## 41. Acceptance criteria

The Event Bus is implementation-ready when tests demonstrate:

- events have stable identities;
- commands and events are distinct;
- causal relationships can be traced;
- high-priority durable events survive consumer failure;
- stale ephemeral events can be discarded safely;
- duplicate delivery does not create dangerous duplicate side effects;
- event provenance survives transformations;
- distributed nodes are authenticated;
- external content cannot impersonate privileged producers;
- privacy-classified events are access-controlled;
- event schemas are versioned;
- high-frequency perception can be aggregated;
- important events are not lost merely because the attention system is busy;
- emergency events reach the safety path without depending on an LLM;
- replay does not accidentally execute real-world side effects;
- backpressure protects critical events;
- offline operation continues for local event production and consumption.

---

## 42. Binding architectural decisions

1. **Events are immutable observations/state changes.**
2. **Commands are separate from events.**
3. **No LLM may directly inject a privileged event or command.**
4. **Attention is a consumer of events, not the owner of event retention.**
5. **Low attention does not mean event deletion.**
6. **High-frequency sensor streams require aggregation/backpressure.**
7. **Event provenance is mandatory for transformed observations.**
8. **Distributed nodes require explicit identity and trust.**
9. **Privacy classification travels with sensitive events.**
10. **Event history supports observability and selected replay, but replay never implies real-world side effects.**

---

## 43. Summary

The Event Bus is the communication fabric that turns the Cognitive OS from a collection of AI components into a coherent operating environment.

Its most important architectural property is that **nothing important depends on a single moment of attention or a single LLM context**.

Events can arrive concurrently, remain traceable, survive temporary lack of attention, be aggregated when repetitive, trigger memory obligations, create or modify goals, interrupt active work when warranted, and produce commands only through the controlled cognitive and governance pipeline.

This makes the Event Bus the foundation for the assistant's ears, eyes, proactive cognition, memory, tools, distributed laptop perception, offline operation, and eventual self-extension.
