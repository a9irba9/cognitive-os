# Cognitive OS — Perception, Visual Cortex, Auditory Cortex, Attention & Multimodal Event Fusion v1.0

**Status:** Detailed subsystem specification  
**Purpose:** Define how the Cognitive OS observes cameras, screens, microphones and other local sensors; detects multiple simultaneous visual/audio events; decides what deserves processing; fuses observations; and delivers only useful, grounded events to the Brain.

---

## 1. Core principle

The Brain should not continuously inspect raw camera frames or raw audio.

Instead:

```text
WORLD
  |
  +--> Visual sensors --> Visual Cortex
  |
  +--> Audio sensors  --> Auditory Cortex
  |
  +--> System events  --> Event adapters
  |
  v
Multimodal Event Fusion
  |
  v
Attention / Salience
  |
  v
Perception Workspace
  |
  v
Brain
```

This keeps the expensive reasoning model focused on meaningful events rather than raw sensory streams.

---

## 2. Perception is not understanding

The perception layer should distinguish:

```text
raw signal
  -> detected object/event
  -> tracked entity
  -> semantic interpretation
  -> confidence
```

For example, the camera may detect a person-shaped object. It should not automatically claim who the person is or what they intend.

---

## 3. Sensor abstraction

All sensors should expose a common interface:

```text
sensor_id
sensor_type
source
resolution/rate
availability
health
privacy state
timestamp
coordinate/time reference
```

This allows the laptop camera, desktop microphone, screen capture, files, and future sensors to participate without changing the Brain.

---

## 4. Laptop camera architecture

Because the desktop does not have a connected camera, the laptop can act as the local visual sensor node.

Conceptually:

```text
Laptop camera
     |
     v
Laptop perception service
     |
     | local network / approved local transport
     v
Desktop Cognitive OS
     |
     v
Visual Event Bus
```

The camera stream should remain local. No cloud service is required for the basic architecture.

---

## 5. Laptop as a perception node

The laptop does not need to send every raw frame to the desktop.

A better design is:

```text
Camera
  |
  v
local frame sampling
  |
  v
lightweight visual detector
  |
  v
candidate event
  |
  v
send event / selected frame
```

Raw video transmission can be activated only when required.

---

## 6. Local transport

The laptop and desktop can communicate through a local authenticated channel.

Possible transport mechanisms can include:

- local Wi-Fi;
- Ethernet;
- encrypted local socket;
- WebSocket/QUIC-like local transport.

The exact transport is an implementation decision.

The architecture must not require an external cloud relay.

---

## 7. Privacy boundary

Perception data should have explicit handling states:

```text
PROCESS_ONLY
STORE_TEMPORARILY
STORE_AS_EVENT
STORE_AS_MEMORY
DISCARD
```

The default should favor minimal retention.

---

## 8. Visual Cortex

The Visual Cortex is a pipeline rather than a single model.

Possible stages:

```text
frame
 |
 +--> motion detection
 +--> object detection
 +--> tracking
 +--> OCR
 +--> scene classification
 +--> face/person detection
 +--> UI/screen analysis
 |
 v
Visual event representation
```

Different stages can use algorithms, small models, or larger models only when needed.

---

## 9. Frame sampling

Continuous full-resolution inference is wasteful.

The system should dynamically vary sampling based on:

- motion;
- current task;
- attention state;
- scene stability;
- battery/compute budget;
- user interaction.

A static scene can be sampled less frequently.

---

## 10. Motion detection

A cheap motion detector can run before expensive visual inference.

```text
frame N
  |
compare
  |
frame N+1
  |
no meaningful change -> reduce processing
```

This is a classic algorithmic optimization and does not require an LLM.

---

## 11. Object detection

The Visual Cortex can detect multiple objects simultaneously.

Each detection should produce approximately:

```text
object_id
category
bounding region
confidence
timestamp
tracking state
```

The system should maintain identities across frames where possible.

---

## 12. Object tracking

Detection answers:

> "What is visible now?"

Tracking answers:

> "Is this the same entity I saw before?"

Tracking reduces repeated expensive detection and enables event reasoning such as:

```text
object appeared
object moved
object disappeared
object changed state
```

---

## 13. OCR

OCR should be an independent capability.

It can process:

- documents;
- screens;
- notifications;
- signs;
- UI elements;
- handwritten text where supported.

OCR output should retain spatial coordinates and confidence.

---

## 14. OCR region selection

Do not OCR the entire frame at maximum quality by default.

The system can first identify text-like regions, then OCR only relevant regions.

This reduces compute dramatically.

---

## 15. Screen perception

If screen capture is enabled, the Visual Cortex can treat the desktop screen as another visual sensor.

Useful events include:

```text
new notification
application changed
dialog appeared
error message visible
text changed
meeting window opened
```

The system should not continuously store screenshots.

---

## 16. Auditory Cortex

The Auditory Cortex is similarly a multi-stage pipeline:

```text
microphone
 |
 v
voice activity detection
 |
 +--> speech
 +--> non-speech
 |
 +--> speaker features
 +--> acoustic event detection
 +--> noise classification
 |
 v
Audio event representation
```

---

## 17. Voice Activity Detection

VAD determines whether a segment contains likely speech.

It is inexpensive and should run before speech recognition.

```text
silence/noise -> no transcription
speech -> ASR pipeline
```

---

## 18. Speech recognition

Speech recognition should be local where possible.

The ASR layer converts speech to:

```text
transcript
timestamps
confidence
speaker/channel metadata
```

It should not automatically become long-term memory.

---

## 19. Non-speech audio

The ear must also recognize important sounds that are not speech.

Examples include:

- alarms;
- knocks;
- glass breaking;
- repeated unusual noise;
- device beeps;
- door sounds;
- music;
- machinery noise.

The actual supported event taxonomy should be configurable.

---

## 20. Acoustic event representation

An audio event should contain:

```text
event_type
timestamp
duration
confidence
source/channel
estimated direction where available
novelty
recurrence
```

---

## 21. Multiple simultaneous sounds

The Auditory Cortex should not assume one sound exists at a time.

Where supported, it should separate or estimate concurrent sources.

Conceptually:

```text
microphone mixture
      |
      v
source separation / event detection
      |
 +----+----+----+
 |         |    |
voice    alarm  machine noise
```

Perfect separation is not guaranteed; confidence must reflect uncertainty.

---

## 22. Microphone array / spatial audio

If multiple microphones are available, the system can estimate direction-of-arrival.

This allows:

```text
sound -> likely direction
```

If only one microphone exists, spatial localization should not be fabricated.

---

## 23. Audio buffering

A short rolling buffer is useful for context.

Example conceptually:

```text
recent audio window
      |
      +--> event detected
      |
      v
retain surrounding segment temporarily
```

This allows the system to inspect what happened immediately before an event without permanently storing everything.

---

## 24. Event-triggered deep analysis

Cheap detectors should wake expensive models only when needed.

```text
continuous cheap detector
        |
        v
interesting event?
   +----+----+
   no       yes
   |         |
 sleep     deep analysis
```

This is one of the most important resource optimizations in the entire perception architecture.

---

## 25. Multimodal Event Bus

All perception subsystems should publish structured events.

Example:

```text
VISUAL_EVENT
AUDIO_EVENT
SPEECH_EVENT
OCR_EVENT
SYSTEM_EVENT
NETWORK_EVENT
APPLICATION_EVENT
```

The Event Bus becomes the common nervous-system pathway.

---

## 26. Event schema

An event should conceptually contain:

```text
event_id
type
timestamp
source
payload
confidence
novelty
severity
relevance hints
privacy class
expiry
correlation ids
```

---

## 27. Event correlation

Separate observations may describe the same real-world event.

Example:

```text
camera detects person entering
microphone detects door opening
screen shows door sensor notification
```

The Fusion layer can correlate them.

---

## 28. Multimodal fusion

Fusion should combine evidence, not simply concatenate text.

```text
visual evidence
       +
audio evidence
       +
system evidence
       |
       v
hypothesis
       |
       v
confidence update
```

This reduces false positives.

---

## 29. Evidence confidence

Confidence should be tracked separately for each observation.

Example:

```text
visual: person detected = 0.91
audio: speech detected = 0.84
identity: unknown = high confidence
```

The system should not turn uncertain observations into certain statements.

---

## 30. Contradictory perception

Sensors may disagree.

Example:

```text
camera: object looks like cat
audio: sound resembles dog
```

The Fusion layer should retain uncertainty and seek additional evidence when useful.

---

## 31. Temporal fusion

A single frame can be misleading.

The system should reason over event sequences:

```text
frame 1 -> object appears
frame 2 -> object moves
frame 3 -> object disappears
```

Temporal evidence is often more reliable than isolated classification.

---

## 32. Attention Cortex

The Attention Cortex decides:

> "Which observations deserve processing or interruption right now?"

It does not decide what the user is allowed to know or what action is authorized.

Those belong to other systems.

---

## 33. The attention problem

A pure attention system can miss important events if it only focuses on the current task.

Therefore the Cognitive OS requires **background sentinel perception**.

```text
Focused task
   |
   +--> local attention
   |
   +--> background safety/importance monitors
```

This directly solves the earlier concern about an important email or strange noise arriving while attention is elsewhere.

---

## 34. Sentinel layer

Sentinels are cheap always-on detectors for classes of events that must not be ignored.

Examples:

```text
critical notification
alarm-like sound
user calling assistant
security event
system failure
high-priority task event
```

Sentinels do not need the large Brain continuously.

---

## 35. Attention lanes

Use separate conceptual lanes:

```text
CRITICAL
URGENT
ACTIVE TASK
BACKGROUND
SPECULATIVE
```

An event can move between lanes as evidence changes.

---

## 36. Attention score

Attention should not depend on text length.

A conceptual score can combine:

```text
severity
urgency
goal relevance
novelty
confidence
user preference
expected benefit
interruption cost
persistence
```

The exact formula should be deterministic/configurable rather than delegated entirely to the LLM.

---

## 37. Persistence matters

A strange sound heard once may be noise.

A strange sound repeating for several minutes becomes more interesting.

Therefore:

```text
novelty + persistence + severity
```

should influence attention.

---

## 38. Important-event protection

Events classified as potentially critical should bypass normal attention suppression.

For example:

```text
critical event
  |
  v
interrupt path
```

The Brain still receives the event with confidence and evidence.

---

## 39. Attention budget

The system must protect the user from notification overload.

Low-value events can be:

- grouped;
- delayed;
- summarized;
- discarded after expiration.

---

## 40. Attention decay

An event that remains unchanged should gradually lose attention priority unless it is persistent or critical.

This prevents repeated alerts for the same condition.

---

## 41. Attention escalation

A previously ignored event can become important.

Example:

```text
unusual noise once -> ignore
unusual noise repeatedly -> monitor
noise increasing -> alert
critical acoustic pattern -> interrupt
```

This is why attention must be stateful.

---

## 42. Brain wake-up policy

The Brain should be activated by meaningful triggers such as:

- user speech;
- important visual event;
- important audio event;
- goal deadline;
- tool result;
- memory retrieval need;
- system event;
- autonomous initiative candidate.

The Brain does not need to poll every sensor continuously.

---

## 43. Brain wake-up packet

Instead of raw streams, the Brain receives a compact event packet:

```text
what happened
confidence
evidence references
why it matters
related goals
relevant memory candidates
required action candidates
```

The Brain can request deeper evidence if needed.

---

## 44. Pull-on-demand evidence

The perception system should support:

```text
Brain: "Show me the frame around the event."
```

or:

```text
Brain: "Give me the audio segment."
```

This avoids continuously sending large sensory data into the Brain context.

---

## 45. Evidence store

Recent raw or semi-processed evidence can live in a short-lived local store.

```text
sensor event
  |
  v
short-term evidence store
  |
  +--> expires automatically
  +--> promoted to memory if justified
```

---

## 46. Perception memory boundary

Not every perception becomes memory.

For example:

```text
person detected for 2 seconds
```

may be discarded.

But:

```text
important document observed
```

may generate a persistent memory candidate.

---

## 47. Promotion to memory

Promotion requires relevance criteria such as:

```text
user importance
future usefulness
explicit user request
goal relevance
repetition
long-term preference evidence
```

This connects Perception to the Memory system.

---

## 48. Identity separation

Perception should distinguish:

```text
entity detection
entity tracking
entity identification
entity authorization
```

These are separate capabilities.

A face detector identifying a face does not automatically establish identity.

---

## 49. Speaker separation

The Auditory Cortex can distinguish speakers where supported.

Possible output:

```text
speaker_cluster_1
speaker_cluster_2
unknown
```

Identity resolution can be a separate higher-level capability.

---

## 50. User speech priority

Direct user speech should normally receive high priority.

But background speech should not automatically be interpreted as commands.

The system needs a command-addressing policy such as:

```text
explicit wake word / active dialogue / confident user-directed speech
```

before treating speech as an instruction.

---

## 51. False activation protection

The assistant should avoid acting on:

- TV dialogue;
- videos;
- other people's conversations;
- recorded audio;
- accidental speech.

This requires speaker/context confidence and command-state tracking.

---

## 52. Visual false-positive protection

Likewise, a visual detector should not directly trigger high-impact actions.

```text
object detection
   !=
authorized action
```

A high-level Brain decision plus Policy validation remains necessary.

---

## 53. Sensor health monitoring

Each sensor node should report:

```text
connected/disconnected
frame/audio rate
latency
quality
CPU use
network latency
failure state
privacy state
```

If the laptop camera disconnects, the OS knows it has lost a perception source.

---

## 54. Degraded perception

If one sensor fails:

```text
camera unavailable
   |
   v
audio + screen + user interaction
```

The system continues with reduced confidence.

---

## 55. Offline operation

The perception stack should remain local when possible.

Internet loss should not stop:

- local camera capture;
- local OCR;
- local object detection;
- local audio detection;
- local ASR;
- event fusion;
- local Brain reasoning;
- local TTS.

---

## 56. Network-aware perception

Online services can be treated as optional enrichment.

Example:

```text
local vision detects unknown object
       |
       v
Brain determines identification requires external knowledge
       |
       v
online search if available and authorized
```

---

## 57. Resource scheduling

Perception tasks should have priorities.

Example:

```text
critical audio detector -> highest
user speech recognition -> high
active visual task -> high
background object detection -> medium
idle OCR -> low
```

The Resource Manager can adjust these dynamically.

---

## 58. GPU sharing

The perception stack should not permanently reserve the entire GPU.

Models can be:

- loaded/unloaded;
- quantized;
- scheduled;
- batched;
- moved to CPU when appropriate.

The exact model placement should be determined during benchmarking.

---

## 59. Tiny-model principle

Use algorithms and tiny models for always-on perception wherever possible.

Examples:

```text
VAD -> lightweight model/algorithm
motion -> algorithm
basic event detection -> small model
OCR trigger -> detector
attention ranking -> algorithm/small model
```

Large models are activated only for ambiguous or complex interpretation.

---

## 60. Visual escalation

```text
cheap frame analysis
      |
      v
interesting?
   +--+--+
   no    yes
   |      |
 discard  object/OCR analysis
             |
             v
          ambiguity?
             |
             v
       larger vision model
```

---

## 61. Auditory escalation

```text
VAD / acoustic detector
      |
      v
speech or important sound?
   +--+--+
   no    yes
   |      |
 discard  ASR/deep audio
             |
             v
          Brain if needed
```

---

## 62. Event deduplication

Sensors can generate repeated observations.

The Event Fusion layer should collapse duplicates:

```text
same event
same source
same time window
same state
       |
       v
one logical event
```

---

## 63. Event lifecycle

```text
DETECTED
  -> CORRELATED
  -> EVALUATED
  -> ACTIVE
  -> RESOLVED
  -> EXPIRED
```

This prevents the system from treating old observations as current events.

---

## 64. Temporal context window

Perception should maintain a short temporal context independently of the Brain context window.

This can contain:

- recent frames/features;
- recent audio features;
- recent events;
- tracking state.

Only selected information is promoted to the Brain.

---

## 65. Semantic event compression

Instead of sending:

```text
1000 camera frames
```

send:

```text
Person entered room at 21:03.
Confidence 0.94.
Camera evidence available.
```

The original evidence can remain locally available for verification.

---

## 66. Grounded perception claims

Every important perception claim should have an evidence reference.

Example:

```text
claim: "alarm-like sound detected"
evidence: audio_event_8291
confidence: 0.88
```

This helps the Brain distinguish observation from inference.

---

## 67. Observation versus inference

This distinction is mandatory.

```text
Observation:
"A person-shaped object is visible."

Inference:
"The user has returned."
```

The second requires additional evidence.

---

## 68. Cross-modal inference

The Brain can combine:

```text
visual: person detected
speech: user's voice detected
screen: workstation active
```

and infer a higher-level state with a confidence score.

---

## 69. Perception uncertainty

Unknown should be a valid result.

Examples:

```text
identity = unknown
sound = unknown
object = uncertain
```

This is essential for reducing hallucination.

---

## 70. Human confirmation

High-impact uncertain perceptions can request confirmation.

For example:

```text
"I detected what may be an important alarm. Should I investigate further?"
```

The exact response is generated by the Brain based on policy.

---

## 71. Attention and goals

Attention should consider active goals.

If the user is working on a document:

```text
OCR event in that document
```

may receive higher relevance than an unrelated visual event.

But critical events still override ordinary goal relevance.

---

## 72. Attention and memory

Past memory can inform salience.

Example:

```text
repeated sound previously marked important
```

may receive higher priority.

Memory does not override fresh evidence.

---

## 73. Attention and user preferences

The user may prefer:

```text
immediate alerts for alarms
no interruption for ordinary notifications
```

Preferences influence ranking but do not suppress safety-critical events.

---

## 74. Event-to-goal linking

Events can create or update goals.

```text
important notification
       |
       v
Goal Manager
       |
       v
candidate goal
```

The Goal Manager determines whether the event warrants a task.

---

## 75. Event-to-memory linking

Events can create memory candidates.

```text
event
 |
 +--> immediate action
 +--> goal update
 +--> memory candidate
 +--> discard
```

The Memory Manager makes the persistence decision.

---

## 76. Event-to-tool linking

The Brain can request a capability in response to an event.

Example:

```text
unknown object detected
 -> object identification capability
```

The Capability System resolves how to perform it.

---

## 77. Complete perception loop

```text
Sensors
  |
  v
Cheap always-on detectors
  |
  v
Event candidates
  |
  v
Tracking + temporal context
  |
  v
Multimodal fusion
  |
  v
Attention + sentinel evaluation
  |
  +--> discard / expire
  |
  +--> store short-term evidence
  |
  +--> wake Brain
  |
  +--> update Goal Manager
  |
  +--> create memory candidate
```

---

## 78. Example: strange noise while user is coding

```text
microphone
  |
  v
acoustic detector
  |
  v
unusual noise
  |
  v
persistence tracker
  |
  v
repeats several times
  |
  v
Attention escalates
  |
  v
Brain receives compact event
  |
  v
Brain may request deeper audio analysis
```

If severity becomes high, the event can interrupt the current coding task.

---

## 79. Example: important email while attention is elsewhere

If email monitoring is connected:

```text
email event
  |
  v
cheap classifier
  |
  v
importance candidate
  |
  v
sentinel / attention evaluation
  |
  +--> ordinary -> queue/digest
  |
  +--> important -> surface when appropriate
  |
  +--> critical -> interrupt
```

The assistant does not need the Brain continuously watching the inbox.

---

## 80. Example: multiple simultaneous events

Suppose:

```text
camera: person enters
mic: music playing
mic: speech detected
screen: notification
```

The system should create four observations, correlate related ones, score them independently, and pass only the important combined state to the Brain.

It should not collapse everything into one ambiguous event.

---

## 81. Perception service boundaries

Recommended logical services:

```text
Camera Service
Audio Service
Visual Cortex
Auditory Cortex
OCR Service
Event Bus
Fusion Engine
Attention Cortex
Evidence Store
```

They can initially run in one process for simplicity, then be separated if resource/isolation needs justify it.

---

## 82. No unnecessary microservices

The architecture is logically modular, but implementation should not create dozens of networked processes immediately.

Start with clear internal modules and split processes only where isolation, crash recovery, GPU scheduling, or security benefits justify it.

---

## 83. Perception process isolation

High-risk or unstable perception components should be isolated from the Brain process.

A camera driver crash should not terminate the Cognitive OS.

---

## 84. Sensor permission control

Camera and microphone access must be controlled outside the LLM.

The Brain cannot grant itself sensor access.

---

## 85. Sensor privacy indicators

The UI should make active sensor states visible.

Example:

```text
Camera: ACTIVE
Microphone: ACTIVE
Screen capture: OFF
```

---

## 86. Data minimization

Default behavior:

```text
raw sensor data -> process -> event -> discard
```

Only justified evidence becomes persistent data.

---

## 87. Retention policy

Different evidence should have different retention:

```text
raw frames -> seconds/minutes
raw audio -> short rolling buffer
semantic events -> longer
important memories -> durable
```

Exact retention periods should be configurable.

---

## 88. Local encryption

Sensitive evidence stored on disk should be protected using local encryption where practical.

The architecture should not require uploading perception data to any parent company.

---

## 89. Network independence

The perception system should work entirely on local models and algorithms during internet loss.

Online enrichment is optional.

---

## 90. Acceptance criteria

The subsystem is implementation-ready when it can:

- accept laptop camera input as a local sensor;
- accept microphone/audio input;
- process multiple visual objects;
- track objects over time;
- perform local OCR;
- detect speech and non-speech events;
- represent multiple simultaneous audio events where supported;
- maintain short rolling evidence buffers;
- generate structured perception events;
- correlate observations across modalities;
- preserve uncertainty;
- distinguish observations from inference;
- run cheap detectors continuously;
- escalate expensive models only when necessary;
- maintain background sentinel monitoring;
- prevent attention focus from hiding critical events;
- interrupt the Brain when policy/attention requires it;
- avoid treating arbitrary background speech as commands;
- degrade gracefully when a sensor fails;
- operate offline;
- retain only justified evidence;
- expose evidence references to the Brain;
- allow Brain-requested deep inspection;
- integrate with Goals, Memory, Capability, and Policy systems.

---

## 91. Binding architectural decisions

1. **Raw sensor streams do not go continuously into the Brain.**
2. **Perception is a layered pipeline of algorithms and models.**
3. **Cheap always-on detectors handle first-stage perception.**
4. **Expensive models are activated only by meaningful events.**
5. **The laptop can function as a local camera sensor node for the desktop.**
6. **All sensor events pass through a common Event Bus.**
7. **Multimodal Fusion combines evidence while preserving uncertainty.**
8. **Attention is stateful and cannot be the only mechanism protecting against missed critical events.**
9. **Background sentinels monitor important event classes independently of the active task.**
10. **Critical events can bypass ordinary attention suppression.**
11. **Observation and inference remain separate.**
12. **Unknown is a valid perception result.**
13. **Raw sensory evidence is short-lived by default.**
14. **Persistent memory requires promotion criteria.**
15. **Camera/microphone permissions are enforced outside the LLM.**
16. **Perception failures must not crash the Brain.**
17. **Offline perception remains functional without internet.**
18. **The Brain receives compact grounded event packets and can request deeper evidence on demand.**

---

## 92. Final principle

The Cognitive OS should perceive like a nervous system rather than like an LLM staring at a camera and microphone continuously.

```text
SENSE
  ↓
FILTER
  ↓
DETECT
  ↓
TRACK
  ↓
CORRELATE
  ↓
EVALUATE SALIENCE
  ↓
PRESERVE EVIDENCE
  ↓
WAKE THE BRAIN WHEN JUSTIFIED
  ↓
REASON
  ↓
ACT / REMEMBER / IGNORE
```

The result is a system that can keep its attention on the user's current work while still retaining a **background awareness of important things happening around it**.
