# Cognitive OS — Continuous Perception & Proactive Autonomy Architecture v1.0

**Status:** Architectural extension to the Final Architecture Blueprint
**Purpose:** Define how Cognitive OS continuously observes the local environment, maintains a world model, predicts likely user needs, and performs governed low-risk actions without requiring a spoken or textual command.

> **Core principle:** Continuous awareness does not mean continuous expensive reasoning. Sensors may operate continuously; interpretation, prediction, LLM reasoning and action are selectively scheduled according to relevance, confidence, risk, resource availability and policy.

---

## 1. Scope

This specification adds the proactive, event-driven behavior required for Cognitive OS to operate as an ambient cognitive system rather than a request/response chatbot.

It defines:

- continuous screen and system perception
- local visual perception
- OS/application event sensing
- audio/environment sensing interfaces
- change detection
- event generation
- attention management
- world-model maintenance
- prediction of likely user activity
- procedural behavior recognition
- proactive task initiation
- silent action execution
- autonomy levels
- proactive-action governance
- continuous perception/reasoning/action loops
- privacy and resource controls

The existing identity, authorization, policy, risk, action gateway, audit, memory, safety and emergency-stop controls remain authoritative.

---

## 2. Design objective

Cognitive OS must be capable of this lifecycle:

```text
observe
  ↓
understand
  ↓
update world model
  ↓
detect relevance
  ↓
predict
  ↓
propose action
  ↓
classify risk
  ↓
check autonomy policy
  ↓
act if permitted
  ↓
remain silent when appropriate
  ↓
observe result
  ↓
update world model
```

The system must also be able to conclude:

```text
observe → no meaningful change → do nothing
```

Doing nothing is a valid cognitive outcome.

---

## 3. Top-level proactive architecture

```mermaid
flowchart TB
    subgraph SENSORS[Local Perception / Sensors]
        SCREEN[Screen Sensor]
        OS[OS / Application Events]
        AUDIO[Audio Sensor]
        INPUT[Keyboard / Mouse / Input Events]
        FILES[Filesystem / Device Events]
    end

    SCREEN --> CHANGE[Change Detector]
    OS --> EVENTS[Event Generator]
    AUDIO --> EVENTS
    INPUT --> EVENTS
    FILES --> EVENTS
    CHANGE --> EVENTS

    EVENTS --> PERCEPT[Perception Layer]
    PERCEPT --> ATTENTION[Attention / Relevance Engine]
    ATTENTION --> WORLD[World Model]
    WORLD --> SCHED[Cognitive Scheduler]
    SCHED --> PRED[Prediction Engine]
    SCHED --> GOAL[Goal Manager]
    PRED --> ROUTER[Cognitive Router]
    GOAL --> ROUTER

    ROUTER --> CAP[Capability Graph]
    CAP --> DET[Deterministic Capabilities]
    CAP --> SMALL[Small / Specialized Models]
    CAP --> LLM[Reasoning Models]
    CAP --> TOOLS[Controlled Tools]

    DET --> PROPOSE[Action Proposal]
    SMALL --> PROPOSE
    LLM --> PROPOSE
    TOOLS --> PROPOSE

    PROPOSE --> RISK[Risk + Autonomy Classification]
    RISK --> POLICY[Policy / Authorization]
    POLICY -->|Allow| ACTION[Action Gateway]
    POLICY -->|Confirm| HUMAN[User Confirmation]
    POLICY -->|Escalate| OVERSIGHT[Human Oversight]
    POLICY -->|Deny| STOP[Stop / No Action]
    HUMAN --> ACTION
    OVERSIGHT --> ACTION

    ACTION --> OBS[Observation / Result]
    OBS --> WORLD
    OBS --> AUDIT[Audit / Provenance]

    ACTION --> OUTPUT[Output Router]
    OUTPUT --> SILENT[Silent]
    OUTPUT --> UI[UI / Notification]
    OUTPUT --> VOICE[Speech]
```

---

## 4. Continuous screen perception

The screen is treated as a local sensor rather than a stream that is continuously sent to an LLM.

The perception pipeline is:

```text
screen capture
    ↓
frame / region change detection
    ↓
relevance filtering
    ↓
local visual perception
    ↓
structured observation
    ↓
world model
```

The system should support:

- full-screen capture
- active-window capture
- region-of-interest capture
- application/window identity
- OCR
- UI element detection where supported
- visual change detection
- dialog/error detection
- state transition detection
- temporal comparison

The default behavior is to avoid expensive interpretation when there is no meaningful change.

---

## 5. Multi-rate perception

Perception operates at different rates.

```text
Tier 0 — event-driven
OS/window/application events

Tier 1 — cheap continuous sensing
pixel/change detection
active-window state
input activity

Tier 2 — selective local perception
OCR
UI structure
visual classification

Tier 3 — selective multimodal reasoning
local VLM / reasoning model

Tier 4 — exceptional deep reasoning
large local model or optional online model
```

This prevents the system from wasting compute by invoking a large model every second.

---

## 6. Event generator

Raw sensor data must be converted into structured events.

Example:

```json
{
  "event_type": "application_changed",
  "application": "VS Code",
  "window": "project/main.py",
  "timestamp": "...",
  "source": "os_sensor",
  "confidence": 0.99
}
```

Other event classes include:

```text
application_opened
application_closed
window_changed
screen_region_changed
dialog_appeared
error_detected
notification_received
file_created
file_modified
file_deleted
user_input_started
user_input_stopped
audio_event
network_state_changed
system_state_changed
scheduled_event
workflow_pattern_detected
```

Events should contain source, timestamp, confidence, sensitivity and correlation metadata.

---

## 7. Attention and relevance engine

Continuous perception must not imply continuous cognitive processing.

The attention engine decides whether an observation deserves deeper analysis.

```mermaid
flowchart LR
    EVENT[Raw Event] --> RELEVANCE[Relevance Score]
    RELEVANCE --> CONTEXT[Context Match]
    CONTEXT --> PRIORITY[Priority]
    PRIORITY --> DECIDE{Worth Processing?}
    DECIDE -->|No| IGNORE[Ignore / Aggregate]
    DECIDE -->|Yes| WORLD[World Model]
```

Attention may consider:

- active user task
- current application
- recent behavior
- explicit goals
- deadlines
- anomalies
- errors
- repeated patterns
- safety significance
- confidence
- current cognitive load
- privacy settings

---

## 8. World model

The World Model is a continuously maintained structured representation of the current local environment.

It may contain:

```text
active application
active window
open documents
recent user actions
current task hypothesis
known workflows
system state
pending notifications
errors / anomalies
recent tool results
active goals
user availability state
relevant deadlines
known constraints
current network state
current model availability
```

The World Model is state, not a transcript of screenshots.

It should retain compact structured facts and provenance rather than unnecessary raw sensory data.

---

## 9. World-model update loop

```text
sensor event
   ↓
observation normalization
   ↓
confidence estimation
   ↓
state comparison
   ↓
world-model delta
   ↓
state update
   ↓
attention / prediction trigger
```

World-model updates must be auditable when they materially influence an autonomous action.

---

## 10. Prediction engine

The Prediction Engine estimates what may happen next.

It must distinguish:

```text
observation
prediction
inference
intent hypothesis
confirmed user intent
```

A prediction is never treated as confirmed intent merely because confidence is high.

Example:

```text
Observed:
User opened VS Code.

Observed:
Python tests failed.

Prediction:
User may inspect the traceback.

Possible proactive action:
Open the known failing source file.
```

The final action still requires autonomy-policy approval.

---

## 11. Intent inference hierarchy

The system should maintain explicit levels:

```text
L0 — observed fact
L1 — contextual inference
L2 — predicted next action
L3 — inferred likely intent
L4 — explicit user intent
```

Higher-impact actions should require higher-confidence intent evidence.

An inferred intent must never silently become equivalent to an explicit command for high-impact operations.

---

## 12. Procedural behavior recognition

Repeated user behavior can become procedural knowledge.

Example:

```text
Open application X
    ↓
Open file Y
    ↓
Run command Z
    ↓
Inspect result
    ↓
Save output
```

After repeated validated observations, Cognitive OS may represent this as a candidate workflow.

```yaml
workflow: known_local_workflow
trigger:
  application: X
confidence: 0.94
steps:
  - open: Y
  - run: Z
  - inspect: result
policy_class: reversible_local
```

The workflow remains a proposal until its autonomy policy permits execution.

---

## 13. Proactive action architecture

Proactive actions originate from:

```text
prediction
procedural memory
active goals
scheduled conditions
anomaly detection
system state
known user preferences
```

The action path is:

```text
prediction / goal
      ↓
action proposal
      ↓
capability selection
      ↓
risk classification
      ↓
autonomy policy
      ↓
authorization
      ↓
action gateway
      ↓
execution
      ↓
observation
      ↓
world-model update
```

No proactive action may bypass the existing control plane.

---

## 14. Autonomy levels

Cognitive OS uses explicit autonomy classes.

| Level | Description | Default behavior |
|---|---|---|
| A0 | Observe only | No action |
| A1 | Silent low-risk action | May execute automatically |
| A2 | Reversible local action | Automatic only when policy allows |
| A3 | Material action | User confirmation normally required |
| A4 | High-impact action | Human authorization required |
| A5 | Prohibited / unsafe | Never execute |

Examples of A1/A2 candidates:

- open a known local file
- open a known application
- start an approved local development service
- arrange a known workspace
- perform a previously approved reversible workflow

Examples of A3/A4:

- send external communications
- delete important data
- modify sensitive files
- change security configuration
- install privileged software
- financial or legal actions

The exact classification is determined by policy and context, not by the model.

---

## 15. Silent action mode

Speech is not required for every action.

The Output Router supports:

```text
SILENT
UI_ONLY
NOTIFICATION
VOICE
TEXT
MULTIMODAL
```

For a permitted proactive action:

```text
observe → infer → authorize → execute → verify → remain silent
```

Silence is a deliberate output state, not an absence of system behavior.

The system should speak only when communication materially benefits the user, is required by policy, or is explicitly requested.

---

## 16. Output routing

```mermaid
flowchart LR
    RESULT[Action / Cognitive Result] --> ROUTER[Output Router]
    ROUTER -->|No communication needed| SILENT[Silent]
    ROUTER -->|Useful visual feedback| UI[UI]
    ROUTER -->|Important event| ALERT[Notification]
    ROUTER -->|Conversation / explicit request| VOICE[Speech]
```

Output selection must respect user preferences, privacy, urgency and policy.

---

## 17. Continuous cognitive loop

The system operates as an event-driven loop rather than a fixed one-second LLM cycle.

```text
┌────────────────────────────────────────────────────┐
│                                                    │
│  SENSE → EVENT → ATTEND → UPDATE WORLD MODEL      │
│                    ↓                               │
│               PREDICT / GOAL                       │
│                    ↓                               │
│              COGNITIVE ROUTER                      │
│                    ↓                               │
│        deterministic / model / tool                │
│                    ↓                               │
│               ACTION PROPOSAL                      │
│                    ↓                               │
│          RISK + AUTONOMY + POLICY                  │
│                    ↓                               │
│                 EXECUTE                             │
│                    ↓                               │
│                 OBSERVE                             │
│                    │                               │
│                    └──────────→ WORLD MODEL        │
│                                                    │
└────────────────────────────────────────────────────┘
```

No fixed cycle is required. Events, timers and state changes wake the relevant subsystems.

---

## 18. LLM invocation policy

LLMs are not continuously invoked merely because the system is continuously observing.

The Cognitive Router should prefer, in order of suitability:

```text
deterministic computation
→ database / search
→ cached result
→ procedural workflow
→ small / specialized local model
→ medium local reasoning model
→ large local reasoning model
→ optional online model
```

The exact order may change according to task requirements.

The router should consider:

- complexity
- uncertainty
- novelty
- latency requirement
- available compute
- model availability
- privacy classification
- network state
- action risk
- expected value of deeper reasoning

A large LLM is a capability, not the default control loop.

---

## 19. Local/offline behavior

All perception, world-model, prediction and safe proactive-action paths must be designed to function locally where their required capabilities are available.

Offline mode must not depend on:

- cloud vision APIs
- cloud LLMs
- cloud telemetry
- cloud authentication
- remote action gateways

Optional remote models may improve reasoning when connectivity exists, but they are not required for core operation.

---

## 20. Privacy architecture

Continuous perception is privacy-sensitive.

Default principles:

1. Screen data remains local.
2. Raw frames are not retained unless explicitly required and permitted.
3. Prefer structured observations over raw screenshots.
4. Sensitive applications/regions can be excluded.
5. Users can pause perception.
6. Users can disable proactive autonomy.
7. High-sensitivity data must not be forwarded to optional remote models without explicit policy authorization.
8. Perception and action events are auditable according to sensitivity rules.

Support privacy controls such as:

```text
pause all perception
pause screen perception
pause audio perception
exclude application
exclude window
exclude region
private session
proactive autonomy OFF
remote inference OFF
```

---

## 21. Resource and energy scheduling

Continuous awareness must respect local compute and battery constraints.

The Cognitive Scheduler should manage:

- CPU budget
- GPU budget
- VRAM budget
- memory budget
- thermal state
- battery state
- foreground workload
- latency requirements

Example:

```text
battery low
    ↓
reduce screen sampling
    ↓
disable expensive VLM analysis
    ↓
use OS events / lightweight perception
    ↓
reduce background cognition
```

---

## 22. False-positive control

Proactive behavior must be conservative.

Before automatic action, evaluate:

```text
confidence
prediction stability
history of successful predictions
reversibility
impact
user preferences
current task
policy
```

Repeatedly incorrect proactive actions must reduce autonomy for that workflow.

The system should learn:

```text
false positive → reduce confidence / autonomy
successful action → increase evidence gradually
user correction → strong negative signal
```

---

## 23. User correction loop

A user correction must be treated as high-value feedback.

```text
proactive action
      ↓
user reverses / corrects it
      ↓
record correction
      ↓
identify workflow / policy
      ↓
reduce autonomy or update procedure
      ↓
regression test
```

The system must not repeatedly perform a behavior after the user has clearly rejected it.

---

## 24. Proactive action audit

Every autonomous consequential action should record:

```text
trigger event
world-model state
prediction
prediction confidence
action proposal
capability selected
risk classification
autonomy level
policy decision
authorization
execution result
verification result
user-visible output mode
user correction if any
```

Low-risk sensor events may be aggregated rather than individually persisted.

---

## 25. Safety invariants for proactive autonomy

1. Observation is not authorization.
2. Prediction is not intent.
3. High confidence is not permission.
4. Model output is not authority.
5. Proactive execution uses the same action gateway as explicit execution.
6. High-impact actions cannot become autonomous solely through learned behavior.
7. User corrections reduce or remove autonomy for the affected behavior.
8. Emergency stop overrides proactive execution.
9. Privacy controls override perception.
10. Offline operation must not weaken safety policy.
11. Silent operation must not mean unlogged operation.
12. A learned workflow cannot silently escalate its own privilege.

---

## 26. Failure behavior

| Failure | Behavior |
|---|---|
| Screen sensor unavailable | Continue using other permitted sensors |
| Visual model unavailable | Fall back to events / OCR / deterministic perception |
| World model unavailable | Suspend proactive actions requiring it |
| Prediction uncertain | Do not auto-execute material actions |
| Policy unavailable | Fail closed for governed actions |
| Action result unknown | Reconcile before retry |
| Perception overload | Reduce sampling / disable expensive analysis |
| Battery critical | Reduce or suspend background perception |
| Repeated false positives | Reduce autonomy level |
| User disables autonomy | Immediately fence proactive actions |
| Emergency stop | Fence proactive and high-impact actions |

---

## 27. Implementation boundaries

The following components should remain distinct:

```text
Screen Sensor
Event Generator
Perception Layer
Attention Engine
World Model
Prediction Engine
Goal Manager
Cognitive Scheduler
Cognitive Router
Capability Graph
Autonomy Policy
Action Gateway
Output Router
```

Do not collapse them into one autonomous agent.

The LLM may assist perception, prediction, planning or reasoning, but it must not become the sole owner of the continuous control loop.

---

## 28. Relationship to the final architecture blueprint

This specification extends the following existing architecture concepts:

```text
Perception
Event generation
World model
Cognitive scheduler
Goal manager
Prediction engine
Cognitive router
Capability graph
Memory
Tool / Action Gateway
Governance
Learning / self-calibration
```

The extension makes their proactive, continuous and event-driven behavior explicit.

The existing control-plane invariants remain authoritative.

---

## 29. Canonical proactive flow

```text
                    ┌─────────────────────┐
                    │ Local Environment   │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┼─────────────┐
                 ▼             ▼             ▼
              Screen          OS          Audio/Input
                 │             │             │
                 └─────────────┼─────────────┘
                               ▼
                       Event Generator
                               │
                               ▼
                     Attention / Relevance
                               │
                               ▼
                         World Model
                               │
                  ┌────────────┴────────────┐
                  ▼                         ▼
             Current Goals             Prediction
                  │                         │
                  └────────────┬────────────┘
                               ▼
                       Cognitive Router
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
        Deterministic     Local Models      Reasoning LLM
              │                │                │
              └────────────────┼────────────────┘
                               ▼
                         Action Proposal
                               │
                               ▼
                    Risk + Autonomy Policy
                               │
               ┌───────────────┼───────────────┐
               ▼               ▼               ▼
             Allow          Confirm          Deny
               │               │               │
               ▼               ▼               ▼
          Action Gateway     User           No Action
               │          Confirmation
               ▼
            Execute
               │
               ▼
          Verify / Observe
               │
               └──────────────► World Model
```

---

## 30. Architectural conclusion

Cognitive OS is not intended to wait passively for commands.

It is intended to maintain **bounded, privacy-preserving, local-first awareness** of the user's computing environment and to respond to meaningful changes through governed cognition and action.

The intended behavior is:

> **See continuously, understand selectively, predict cautiously, act only within authority, and speak only when communication is useful.**

The system therefore behaves as an ambient cognitive layer rather than a conventional chatbot while preserving the original separation between intelligence, authority, execution, memory, safety and governance.
