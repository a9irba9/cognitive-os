# Cognitive OS — Perception & Multimodal Fusion Runtime v1.0

**Status:** Detailed subsystem specification  
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`  
**Depends on:** Cognitive Kernel, Attention Cortex, Resource Manager, Memory, Policy Engine, Event Bus, laptop-camera bridge

---

## 1. Purpose

The Perception Runtime is the assistant's sensory system. It converts raw streams from microphones, the desktop/laptop camera, screen capture, files, notifications, and other permitted sources into **structured, time-aware evidence**.

The brain must not receive every raw frame or every audio sample. Perception should filter, compress, classify, track, and forward only information that is useful to cognition or attention.

```text
Raw world
   |
   +--> audio
   +--> camera
   +--> screen
   +--> notifications
   +--> documents
   |
   v
Perception Runtime
   |
   v
Events + observations + tracks
   |
   v
Attention / Memory / Brain
```

---

## 2. Core design principle

The assistant should not ask:

> "How do I send everything to the LLM?"

It should ask:

> "What changed, what matters, and what evidence does the brain need?"

This keeps compute and context usage manageable.

---

## 3. Sensory sources

The architecture can support:

```text
MICROPHONES
├── user speech
├── ambient audio
├── sound events
└── acoustic context

VISION
├── laptop camera
├── desktop screen
├── application windows
├── documents/images
└── visual events

SYSTEM
├── notifications
├── email events
├── application events
├── filesystem events
└── device events
```

Every source is independently permission-controlled.

---

## 4. Laptop camera architecture

Because the desktop does not have a camera, the laptop can operate as a remote sensor.

```text
Laptop
  |
  | secure local connection
  v
Camera Gateway
  |
  v
Desktop Cognitive OS
  |
  v
Perception Runtime
```

The laptop does not need to run the entire assistant. It can primarily provide camera frames and optional preprocessing.

---

## 5. Local-network camera transport

When the laptop and desktop are on the same trusted local network, camera data can be transported directly without sending it to a cloud service.

The transport layer should support:

- authentication;
- encryption where appropriate;
- frame-rate control;
- resolution control;
- backpressure;
- reconnect;
- device identification.

The architecture should also support a direct wired connection in a future implementation.

---

## 6. Camera gateway modes

Possible modes:

```text
RAW
LOW_RES_STREAM
EVENT_STREAM
ON_DEMAND
```

The default should favor event-driven or reduced-resolution processing rather than continuously transmitting maximum-resolution video.

---

## 7. Camera privacy states

The camera gateway should expose explicit states:

```text
DISABLED
AVAILABLE
ACTIVE
PAUSED
BLOCKED_BY_POLICY
```

The user should be able to determine when camera capture is active.

---

## 8. Audio architecture

Audio is split into several layers rather than treating every sound as speech.

```text
Microphone
    |
    v
Audio front-end
    |
    +--> voice activity
    +--> speech
    +--> speaker/event features
    +--> acoustic event detector
    |
    v
ASR / sound analysis
    |
    v
Auditory events
```

---

## 9. Audio front-end

The front-end can perform inexpensive deterministic processing such as:

- sampling;
- channel handling;
- noise estimation;
- gain normalization;
- voice activity detection;
- silence detection;
- basic spectral features.

This should happen before expensive models.

---

## 10. Multiple simultaneous sounds

The assistant cannot assume one sound equals one event.

An audio window can contain:

```text
speech + keyboard + fan + vehicle + music
```

The auditory runtime should therefore produce multiple candidate observations when supported by the model pipeline.

Example:

```text
Audio segment
   |
   +--> speech probability
   +--> alarm probability
   +--> glass/impact probability
   +--> music probability
   +--> environmental noise
```

Confidence and timestamps accompany each observation.

---

## 11. Speech path

Speech intended for the assistant follows:

```text
microphone
  |
  v
VAD
  |
  v
speech segment
  |
  v
ASR
  |
  v
text + timestamps
  |
  v
Cognitive Kernel
```

Moshi can independently participate in conversational speech interaction according to the final voice architecture.

---

## 12. ASR and Moshi separation

The architecture should not force Moshi to be the only audio intelligence.

Conceptually:

```text
Audio
 |
 +--> Moshi conversational voice path
 |
 +--> ASR path
 |
 +--> acoustic event path
```

This allows the assistant to detect important non-speech sounds even when the conversational speech engine is not active.

---

## 13. Acoustic event detection

The assistant can maintain a low-cost event detector for sounds such as:

- alarms;
- knocks;
- impacts;
- glass-like events;
- unusual sustained noise;
- door/notification sounds;
- machine anomalies where supported.

These are candidate observations, not automatically interpreted as emergencies.

---

## 14. Audio temporal reasoning

Audio events require temporal context.

For example:

```text
single loud sound
```

is different from:

```text
repeated loud sounds for 30 seconds
```

The perception layer should maintain short rolling windows and event tracks.

---

## 15. Visual architecture

The visual pipeline should also be hierarchical.

```text
Camera frame
   |
   v
cheap visual analysis
   |
   +--> no meaningful change -> compress/discard
   |
   +--> change -> object/event analysis
                    |
                    v
               detailed vision
                    |
                    v
                 evidence
```

This avoids running an expensive vision model on every frame.

---

## 16. Visual change detection

Cheap algorithms can detect:

- motion;
- scene changes;
- large object movement;
- screen changes;
- lighting changes.

These are triggers for more expensive analysis.

They do not need an LLM.

---

## 17. Object detection

A lightweight detector can identify candidate objects or people.

The output should be structured:

```text
object
bounding region
confidence
timestamp
source
track id
```

The detector should not automatically infer identity.

---

## 18. Object tracking

Tracking prevents the assistant from treating the same object in every frame as a new event.

```text
frame 1 -> person #7
frame 2 -> person #7
frame 3 -> person #7
```

The track becomes one evolving observation.

---

## 19. Identity is separate

"There is a person" and "this is Alice" are different capabilities.

Identity recognition belongs to a separate capability and should be permission-controlled.

This also preserves the user's decision to handle the final "who it is" design later.

---

## 20. Scene understanding

A more expensive vision model can be invoked when the lightweight layer detects something relevant.

Example:

```text
person enters room
       |
       v
vision reasoning
       |
       v
"person is holding a package"
```

The result should remain evidence with provenance rather than becoming unquestioned truth.

---

## 21. OCR architecture

OCR should be a pipeline, not an always-on giant vision model.

```text
image/frame
   |
   v
text-region detector
   |
   v
OCR
   |
   v
text + bounding boxes + confidence
```

OCR can be triggered by:

- visible document;
- user request;
- screen change;
- detected text region;
- active task requirement.

---

## 22. Screen perception

The desktop screen can be treated as another visual source.

Potential events:

```text
window changed
application changed
new dialog
notification appeared
text changed
error displayed
```

A deterministic UI/event integration should be preferred over full screenshot interpretation when available.

---

## 23. Screen + accessibility metadata

Where supported, the assistant should obtain structured UI information such as:

```text
application
window
control
text
state
position
```

This is generally more reliable and cheaper than asking a vision model to infer everything from pixels.

Vision remains a fallback for interfaces that do not expose useful structure.

---

## 24. Files and documents as perception

Documents can enter the perception pipeline through:

- filesystem events;
- user attachment;
- application integration;
- downloads.

The system should extract metadata and structure before invoking expensive semantic analysis.

---

## 25. Event normalization

Every sensory observation should become a common event structure.

Conceptually:

```text
PerceptEvent
├── source
├── modality
├── timestamp_start
├── timestamp_end
├── observation
├── confidence
├── provenance
├── sensitivity
├── spatial_info
├── temporal_info
└── correlation_keys
```

This is the bridge between perception and cognition.

---

## 26. Provenance

The brain should know where an observation came from.

Example:

```text
"There is a package on the table"
source = laptop_camera
model = vision-detector-X
confidence = 0.91
time = ...
```

This prevents an observation from becoming indistinguishable from user-confirmed fact.

---

## 27. Confidence handling

Confidence is useful for prioritization but is not truth.

The system should distinguish:

```text
observation
inference
user-confirmed fact
system fact
```

A low-confidence visual guess should not automatically trigger a consequential action.

---

## 28. Temporal fusion

Different modalities may describe the same event.

Example:

```text
10:31:02 camera -> person approaches door
10:31:03 microphone -> door sound
10:31:04 screen -> notification
```

The Multimodal Fusion layer can correlate these into one event hypothesis.

---

## 29. Spatial fusion

Where possible, the system should associate observations with approximate spatial relationships.

Example:

```text
person #7
near desk
holding object #3
```

Spatial data can help distinguish multiple simultaneous events.

---

## 30. Event correlation

The system should correlate events using:

- timestamps;
- source;
- spatial relationship;
- object track IDs;
- application/session context;
- semantic similarity.

This should produce an **event hypothesis**, not an irreversible fact.

---

## 31. Multimodal fusion levels

Fusion can occur at several levels:

### Early fusion
Raw or low-level features are combined.

### Feature fusion
Independent models produce embeddings/features which are combined.

### Evidence fusion
Structured observations are combined.

### Reasoning fusion
The LLM reasons over selected evidence.

The Cognitive OS should prefer cheap structured/evidence fusion before expensive reasoning fusion.

---

## 32. Why the brain should not see raw streams

Sending continuous raw camera/audio data to an LLM would:

- waste compute;
- fill context;
- increase latency;
- increase hallucination opportunities;
- make attention management difficult;
- create unnecessary privacy exposure.

The perception layer exists specifically to prevent this.

---

## 33. Perceptual working memory

The perception runtime should maintain a short-lived buffer of recent observations.

Example:

```text
last 5–30 seconds
```

The exact window should be adaptive.

This allows the system to interpret events that unfold over time without permanently storing every frame.

---

## 34. Persistent sensory memory

Not every sensory observation should be stored permanently.

The system can persist only:

- important events;
- user-requested recordings;
- memory-worthy observations;
- evidence needed by active goals;
- security/audit events subject to policy.

This keeps storage manageable and protects privacy.

---

## 35. Attention-driven perception

The Attention Cortex can change what perception processes deeply.

Example:

```text
Goal: user is waiting for package
             |
             v
camera attention increases around entry area
```

This is an optimization, not a reason to blind the assistant to unrelated critical events.

---

## 36. Background safety perception

A small baseline of cheap perception should remain active even when attention is elsewhere.

For example:

```text
continuous low-cost monitoring
        |
        +--> unusual sound
        +--> major visual change
        +--> emergency-like event candidate
        +--> important notification
```

If an event crosses an attention threshold, detailed analysis is activated.

This solves the earlier concern that an important event might be missed simply because the assistant was focused elsewhere.

---

## 37. Dual-layer attention

The perception architecture should therefore have:

```text
FOCUSED ATTENTION
+
BASELINE WATCH
```

Focused attention consumes more resources for the current goal.

Baseline watch remains cheap and broad enough to detect events worth escalating.

---

## 38. Event escalation

```text
cheap detector
     |
     v
candidate event
     |
     v
severity estimate
     |
     +--> low -> log/discard
     +--> medium -> enrich if resources allow
     +--> high -> interrupt attention
     +--> critical -> immediate escalation path
```

The Policy Engine still controls any consequential action.

---

## 39. Avoiding false alarms

Important events should not be triggered from one weak signal when confirmation is possible.

The system can use:

```text
multi-frame confirmation
multi-audio-window confirmation
cross-modal confirmation
contextual evidence
```

For high urgency, however, the system may escalate on a strong single signal and mark it as uncertain.

---

## 40. Perception uncertainty

Every perception result should have a state such as:

```text
OBSERVED
LIKELY
UNCERTAIN
CONTRADICTED
EXPIRED
```

This is more useful than a single floating-point confidence value.

---

## 41. Observation expiration

Perceptual facts become stale.

Example:

```text
"person is at the door"
```

may be valid for seconds, not hours.

The event store should support temporal validity and expiration.

---

## 42. Sensor disagreement

If camera and audio disagree:

```text
camera: no person detected
microphone: speech detected
```

the fusion layer should not force a false consensus.

It can preserve both observations and ask the brain whether further evidence is useful.

---

## 43. Resource-aware perception

The Resource Manager controls:

- frame rate;
- resolution;
- model selection;
- audio analysis frequency;
- OCR frequency;
- number of concurrent vision jobs.

When the system is busy, perception degrades gracefully.

---

## 44. Perception quality ladder

A useful ladder is:

```text
Level 0: deterministic signals
Level 1: lightweight detector
Level 2: specialized model
Level 3: multimodal model
Level 4: LLM reasoning
```

The system should climb the ladder only when necessary.

---

## 45. Example: user enters room

```text
Camera
  -> motion detected

Detector
  -> person detected

Tracker
  -> person #3

Scene model
  -> person entering room

Context
  -> user expected home arrival

Brain
  -> decide whether response is useful
```

The LLM is involved at the reasoning stage, not every frame.

---

## 46. Example: important email

```text
Email event
   |
   v
cheap metadata classifier
   |
   v
candidate importance
   |
   v
Attention Cortex
   |
   v
policy/context analysis
   |
   v
LLM if semantic understanding is required
   |
   v
user interruption if threshold is met
```

This allows urgent information to surface even while another task is active.

---

## 47. Example: strange noise

```text
microphone
   |
   v
acoustic detector
   |
   v
unusual event
   |
   v
temporal confirmation
   |
   v
attention escalation
   |
   v
brain interpretation
```

The system can distinguish "something unusual happened" from "this is definitely dangerous."

---

## 48. Example: multiple visual objects

The assistant should maintain a scene graph rather than repeatedly describing the entire scene.

```text
Scene
├── person #1
│   └── holding cup
├── person #2
├── laptop
├── package
└── table
```

Only changed relationships need to be sent upward.

---

## 49. Scene delta architecture

Instead of:

```text
Frame 1 = full description
Frame 2 = full description
Frame 3 = full description
```

use:

```text
initial scene
+
changes
+
new objects
+
removed objects
+
relationship changes
```

This dramatically reduces cognitive bandwidth.

---

## 50. Audio delta architecture

Similarly, audio can be represented as event changes:

```text
speech started
speech continued
speech ended
alarm appeared
alarm stopped
noise increased
```

The brain does not need raw waveforms for ordinary reasoning.

---

## 51. Sensor fusion with user speech

User speech can reference visual/audio context.

Example:

```text
User: "What is that?"
```

The system resolves "that" using the most relevant current visual/audio objects.

This is a multimodal grounding problem handled by the Cognitive Kernel and Perception Runtime together.

---

## 52. Temporal grounding

A user may say:

```text
"What happened just now?"
```

The system should query the recent perceptual event buffer rather than asking the LLM to hallucinate from general memory.

---

## 53. Perception and memory

Perception produces candidate memory records.

Memory decides whether they deserve persistence.

```text
Perception
   |
   v
candidate event
   |
   v
Memory policy
   |
   +--> discard
   +--> short-term only
   +--> episodic memory
   +--> semantic memory
```

---

## 54. Privacy boundary

Camera and microphone data are highly sensitive.

The system should minimize retention and processing scope.

Local processing should be preferred.

External processing requires explicit policy evaluation and appropriate data-flow authorization.

---

## 55. Sensor permissions

Permissions should distinguish:

```text
camera.available
camera.capture
camera.record
camera.stream
microphone.listen
microphone.record
screen.capture
screen.read
```

The assistant should not treat these as one giant "access sensors" permission.

---

## 56. Sensor health

The runtime should monitor:

- camera connection;
- microphone availability;
- frame drops;
- audio dropouts;
- clock drift;
- network latency to laptop;
- model failures.

A missing sensor should become an explicit state, not an assumed source of data.

---

## 57. Laptop disconnect

If the laptop camera disappears:

```text
camera source -> unavailable
```

The brain should know:

> Visual perception from the laptop is currently unavailable.

It should not infer that the environment is unchanged.

---

## 58. Clock synchronization

Multimodal fusion requires comparable timestamps.

The laptop and desktop should synchronize clocks sufficiently for event correlation.

Events should also include monotonic local timestamps where possible to survive clock adjustments.

---

## 59. Bandwidth management

The camera gateway should adapt transmission based on:

- network quality;
- resource pressure;
- current attention;
- requested resolution;
- motion/activity.

A static maximum-rate video stream is unnecessary for most cognitive tasks.

---

## 60. Backpressure

If the desktop cannot process incoming frames fast enough:

```text
camera gateway
     |
     v
backpressure
     |
     v
reduce frame rate / resolution
```

The system should drop obsolete frames rather than building an unbounded queue.

---

## 61. Latest-frame preference

For many real-time vision tasks, processing the newest frame is more valuable than processing every historical frame.

The runtime should support a latest-frame queue for appropriate workloads.

Historical frames remain available only when a task explicitly needs temporal reconstruction.

---

## 62. Event bus integration

Perception should publish events onto the common Event Bus.

Examples:

```text
speech.transcript.created
vision.object.detected
vision.scene.changed
audio.event.detected
ocr.text.detected
sensor.camera.disconnected
```

The Attention Cortex, Goal Manager, Memory, and Brain can subscribe selectively.

---

## 63. Brain input contract

The brain should receive compact evidence packets, for example:

```text
Observation:
A person entered the room.

Evidence:
- camera track #12
- observed 2.1 seconds ago
- confidence 0.94
- laptop camera
```

Not:

```text
2,000 raw video frames
```

---

## 64. Multimodal context assembly

When the brain needs deeper analysis, a Context Assembler gathers:

```text
current user request
+
relevant visual observations
+
relevant audio observations
+
recent event history
+
active goal
+
retrieved memory
```

Only then is the appropriate LLM invoked.

---

## 65. Model selection for perception

Perception models are themselves capabilities in the registry.

The Resource Manager can choose among:

```text
lightweight detector
medium vision model
large multimodal model
```

based on task requirements and resource availability.

---

## 66. Perception does not equal understanding

The system should maintain a distinction:

```text
Sensor data
   ↓
Observation
   ↓
Interpretation
   ↓
Hypothesis
   ↓
Decision
```

Each stage has increasing uncertainty and should be traceable.

---

## 67. Human confirmation

For ambiguous high-impact interpretations, the system can ask the user.

Example:

```text
"I detected what may be an important document on the desk. Would you like me to read it?"
```

This keeps uncertain perception from turning into autonomous action.

---

## 68. Continuous perception does not mean continuous cognition

This is an important architectural distinction.

```text
Sensors can remain active
        |
        v
cheap perception can remain active
        |
        v
attention selects important events
        |
        v
LLM cognition activates selectively
```

The brain therefore does not need to continuously reason about everything it senses.

---

## 69. Continuous perception does not mean continuous storage

Similarly:

```text
sensor stream
   |
   v
short-term buffer
   |
   +--> irrelevant -> discard
   +--> relevant -> event
   +--> important -> memory candidate
```

This prevents enormous storage growth.

---

## 70. Security requirements

Perception components must obey the Policy Engine.

External content must be treated as untrusted data.

OCR text, speech transcripts, and web/document text can contain instructions intended to manipulate the agent. They must not modify policy or grant capabilities.

---

## 71. Failure modes

The runtime should handle:

- camera unavailable;
- laptop disconnected;
- microphone unavailable;
- audio overload;
- poor lighting;
- motion blur;
- OCR failure;
- ASR failure;
- detector false positives;
- detector false negatives;
- sensor disagreement;
- network interruption;
- model crash;
- resource pressure.

---

## 72. Graceful degradation

When resources fall:

```text
full scene analysis
       ↓
lightweight object detection
       ↓
motion/event detection
       ↓
critical-event watch only
```

Speech can similarly degrade from rich processing to basic local transcription where available.

---

## 73. Testing strategy

### Audio

- speech in noise;
- multiple simultaneous sounds;
- short transient sounds;
- repeated sounds;
- silence;
- overlapping speakers where supported.

### Vision

- multiple people;
- object movement;
- lighting changes;
- camera movement;
- occlusion;
- screen changes.

### Fusion

- audio + video same event;
- conflicting modalities;
- delayed modalities;
- missing modality;
- laptop disconnect.

### Attention

- focused task plus emergency-like event;
- important email during active task;
- irrelevant noise during deep reasoning.

---

## 74. Acceptance criteria

The Perception Runtime is implementation-ready when it can:

- ingest audio and laptop-camera streams;
- distinguish continuous streams from discrete events;
- process audio through speech and non-speech paths;
- process vision hierarchically;
- perform OCR on demand or by trigger;
- track objects over time;
- maintain short-lived perceptual context;
- generate structured observations with provenance;
- correlate multiple modalities temporally;
- preserve uncertainty;
- expire stale observations;
- provide focused attention and baseline watch simultaneously;
- escalate potentially important events;
- avoid sending raw streams to the LLM by default;
- use scene/audio deltas to reduce cognitive bandwidth;
- degrade gracefully under resource pressure;
- work with the laptop as a remote camera;
- detect sensor failure explicitly;
- obey privacy and security policy.

---

## 75. Binding architectural decisions

1. **Perception is a filtering and evidence-generation layer, not a raw-data pipe to the LLM.**
2. **Audio is processed through separate speech and non-speech paths.**
3. **Vision uses hierarchical processing from cheap detection to expensive reasoning.**
4. **The laptop can serve as the desktop's remote camera.**
5. **Camera transport is local-first and policy-controlled.**
6. **Focused attention and baseline safety/event monitoring run simultaneously.**
7. **Important events can escalate even when the brain is focused elsewhere.**
8. **Perception observations carry provenance, timestamps, uncertainty, and sensitivity.**
9. **Temporal and spatial fusion combines evidence without pretending uncertainty is certainty.**
10. **Scene and audio deltas are preferred over repeatedly transmitting complete streams.**
11. **Short-term perceptual buffers are separate from persistent memory.**
12. **Continuous sensing does not require continuous LLM reasoning or permanent storage.**
13. **The brain receives compact evidence packets and requests deeper perception only when needed.**
14. **Sensor failure is represented explicitly; absence of evidence is not evidence of absence.**
15. **All sensor access remains subordinate to the Policy Engine.**

---

## 76. Summary

The Perception Runtime gives the Cognitive OS a practical sensory architecture:

```text
                 WORLD
                   |
        +----------+----------+
        |                     |
      AUDIO                 VISION
        |                     |
   +----+----+          +-----+-----+
   |         |          |           |
 Speech   Sound       Camera      Screen
   |       Events        |           |
   +-------+------------+-----------+
           |
           v
     Perception Runtime
           |
    +------+------+ 
    |             |
 Events       Observations
    |             |
    +------+------+
           |
           v
     Multimodal Fusion
           |
           v
      Attention Cortex
           |
           v
    Context Assembler
           |
           v
      LLM Brain
```

The essential optimization is that **the assistant can keep its senses open without forcing its expensive reasoning machinery to think about every sensory event**.

That is what makes continuous multimodal perception practical on the target hardware while preserving the assistant's ability to notice important events outside its current focus.
