# Cognitive OS — Perception System: Auditory Cortex, Visual Cortex & Multimodal Fusion v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Event Bus v1.0, Attention Cortex v1.0, Cognitive Kernel v1.0

---

## 1. Purpose

The Perception System converts raw signals from the user's environment into structured, uncertainty-aware observations that the Cognitive OS can reason about.

It covers three major functions:

1. **Auditory Cortex** — understands simultaneous sound sources and speech.
2. **Visual Cortex** — understands camera/screen imagery, text, objects, people, motion, and scene changes.
3. **Multimodal Fusion** — determines when independently observed audio and visual information refers to the same underlying event.

The system must remain useful when the Internet is unavailable and must avoid sending raw sensory data to external services unless explicitly authorized by the network/privacy policy.

---

## 2. Core principle

Perception is not the same as understanding.

```text
RAW SIGNAL
   |
   v
DETECTION
   |
   v
OBSERVATION
   |
   v
TRACK / CONTEXT
   |
   v
MULTIMODAL FUSION
   |
   v
SEMANTIC INTERPRETATION
   |
   v
EVENT BUS
   |
   v
ATTENTION / COGNITION
```

The Perception System should report what it observed, its confidence, its source, and its uncertainty. It should not silently convert uncertain perception into fact.

---

## 3. Physical architecture

The intended system has at least two physical nodes:

```text
                    +-----------------------+
                    |       DESKTOP         |
                    |                       |
                    | CPU/GPU               |
                    | Cognitive Kernel      |
                    | Local LLMs            |
                    | Memory                |
                    | Audio input           |
                    +-----------+-----------+
                                |
                         secure local link
                                |
                    +-----------v-----------+
                    |        LAPTOP         |
                    |                       |
                    | Camera                |
                    | Visual perception     |
                    | Optional local audio  |
                    +-----------------------+
```

The laptop acts as a perception node rather than requiring a camera to be physically attached to the desktop.

The desktop remains the primary cognitive node.

---

## 4. Sensor abstraction

All physical sensors are represented through a common abstraction:

```text
Sensor
├── sensor_id
├── node_id
├── modality
├── capabilities
├── sampling_rate
├── resolution
├── health
├── privacy_class
└── trust_level
```

Examples:

```text
Desktop microphone
Laptop camera
Laptop microphone
System audio capture
Screen capture
```

This lets the rest of the OS reason about capabilities rather than device-specific APIs.

---

# PART I — AUDITORY CORTEX

## 5. Auditory architecture

```text
Microphone / system audio
          |
          v
Audio capture
          |
          v
Voice activity detection
          |
          +------------------+
          |                  |
          v                  v
Speech path             Non-speech path
          |                  |
          v                  v
Speaker/source        Sound event classifier
separation                  |
          |                  |
          v                  v
ASR / speech             Sound tracks
recognition                   |
          |                  |
          +--------+---------+
                   |
                   v
             Audio events
                   |
                   v
                Event Bus
```

---

## 6. Audio is not one stream

A major design rule is:

> Do not assume everything the microphone hears belongs to the user.

The system may simultaneously encounter:

- user speech;
- another person's speech;
- television speech;
- music;
- keyboard noise;
- fan noise;
- doors;
- impacts;
- alarms;
- animals;
- machinery;
- environmental sounds.

The auditory subsystem must preserve source hypotheses instead of flattening everything into one transcript.

---

## 7. Audio segmentation

Continuous audio is divided into overlapping analysis windows.

The exact windowing strategy is implementation-specific, but each segment should retain:

- start time;
- end time;
- source node;
- channel information;
- acoustic features;
- detected activity;
- confidence.

Segments should be linked into longer tracks where evidence indicates continuity.

---

## 8. Voice activity detection

Voice Activity Detection determines whether speech-like activity exists.

It is an inexpensive first-stage filter.

It should not be treated as proof that:

- the user is speaking;
- the speech is directed at the assistant;
- the speech is intelligible;
- the content is important.

Those decisions belong to later stages.

---

## 9. Speech source separation

When possible, the system should estimate separate speech sources.

Example:

```text
Microphone
   |
   +--> speaker A
   +--> speaker B
   +--> background speech
```

Perfect separation is not guaranteed.

The output should therefore include source confidence and overlap information.

---

## 10. Speaker identity

Speaker recognition may estimate:

- known user;
- known person;
- unknown speaker;
- uncertain speaker.

Identity should never be inferred with absolute certainty from a weak acoustic match.

The event should carry confidence.

Example:

```text
speaker_hypothesis = user
confidence = 0.91
```

---

## 11. Speech recognition

Automatic Speech Recognition produces transcript candidates.

The output should include:

- transcript;
- timestamps;
- word/segment confidence where available;
- speaker/source ID;
- language hypothesis;
- acoustic quality;
- overlap indicators.

The Cognitive Kernel should be able to distinguish:

```text
"The user definitely said X"
```

from:

```text
"The ASR system believes the user probably said X"
```

---

## 12. Directed speech detection

Speech existing in the environment does not automatically mean the user is talking to the assistant.

Possible evidence includes:

- wake word / activation gesture;
- conversational state;
- speaker identity;
- timing after assistant output;
- explicit addressing;
- proximity/direction when available;
- semantic continuity.

This should be a probabilistic state, not a single hard-coded condition.

---

## 13. Non-speech sound classification

The auditory cortex should also classify non-speech sounds.

Possible classes:

- alarm;
- knock;
- door;
- impact;
- glass break-like sound;
- keyboard;
- appliance;
- vehicle;
- animal;
- human vocalization;
- music;
- unknown.

The exact taxonomy can expand through plugins/capabilities.

---

## 14. Unknown sound handling

Unknown is a valid result.

The system should not force an unknown sound into a known category merely because a classifier has no better option.

Unknown sounds can create bounded monitoring obligations:

```text
unknown sound
   |
   v
low-confidence observation
   |
   v
monitor repetition
   |
   +--> disappears -> archive
   |
   +--> repeats -> escalate
```

---

## 15. Audio source tracking

An audio source may persist over time.

Example:

```text
10:01 sound source #4
10:02 sound source #4
10:03 sound source #4
```

Tracking lets the system understand persistence rather than treating each detection as unrelated.

---

## 16. Audio event output

Conceptual event:

```text
AudioObservation
├── source_id
├── source_type
├── start_time
├── end_time
├── classification
├── transcript_candidate
├── speaker_hypothesis
├── direction_estimate
├── confidence
├── acoustic_quality
├── overlap_state
└── provenance
```

---

# PART II — VISUAL CORTEX

## 17. Visual architecture

```text
Laptop camera / screen
          |
          v
Frame acquisition
          |
          v
Motion / change detection
          |
          +-----------------------+
          |                       |
          v                       v
Object/person pipeline       Text/OCR pipeline
          |                       |
          v                       v
Tracking                   text regions
          |                       |
          +-----------+-----------+
                      |
                      v
               Scene understanding
                      |
                      v
               Visual observations
                      |
                      v
                   Event Bus
```

---

## 18. Camera processing strategy

The camera should not necessarily run the most expensive visual model on every frame.

A staged pipeline is preferred:

```text
Low-cost frame/change detection
            |
            v
Interesting change?
       /           \
     no             yes
     |               |
 sleep/reduce       detector
                     |
                     v
                deeper analysis
```

This reduces GPU/CPU consumption.

---

## 19. Frame sampling

Frame rate should adapt to context.

Examples:

```text
Static room -> low sampling
User interacting -> higher sampling
Object moving -> higher sampling
OCR task -> targeted high-quality frames
Emergency candidate -> temporary high sampling
```

Sampling is controlled by the Perception Scheduler and resource state.

---

## 20. Motion detection

Motion detection is an inexpensive trigger for deeper analysis.

It should identify:

- scene changes;
- moving regions;
- new objects;
- disappearing objects;
- camera movement.

Motion alone should not be interpreted semantically.

---

## 21. Object detection

Object detectors generate observations such as:

```text
object = laptop
location = region X
confidence = 0.94
```

The detector's output is evidence, not an authoritative fact.

---

## 22. Object tracking

Objects should receive temporary track identities.

Example:

```text
frame 100 -> person track P7
frame 101 -> person track P7
frame 102 -> person track P7
```

This prevents the system from treating the same person as three separate people.

Track IDs can be merged/split when evidence changes.

---

## 23. Person detection and identity

The system separates:

1. person detection;
2. person tracking;
3. identity estimation.

A detected person is not automatically identified.

Identity confidence must be explicit.

---

## 24. OCR pipeline

OCR should be treated as targeted perception rather than permanent full-resolution processing.

```text
frame
 |
 v
text-region detection
 |
 v
crop/rectify
 |
 v
OCR
 |
 v
text candidate
 |
 v
confidence + location
```

Text should retain its visual location and source frame.

---

## 25. Screen understanding

If the user grants screen access, the visual cortex may process desktop UI independently of the camera.

It should distinguish:

- application window;
- browser page;
- document;
- dialog;
- notification;
- text region;
- button/control;
- cursor/focus state where available.

The system should prefer accessibility APIs or structured UI metadata when available instead of relying solely on screenshots.

---

## 26. Scene state

The visual cortex maintains a compact current scene representation.

Example:

```text
Scene
├── room
├── person track P7
├── desk
├── laptop
├── document
├── text regions
└── recent changes
```

This state is not necessarily stored forever. Historical visual observations follow memory policy.

---

## 27. Visual attention

The camera should not inspect every region equally.

Regions can receive higher analysis priority because of:

- motion;
- user interaction;
- known task relevance;
- text presence;
- object novelty;
- prior track importance;
- explicit user request.

This is coordinated with the Attention Cortex.

---

## 28. Visual unknowns

The system should be able to say:

```text
unknown object
unknown text
uncertain identity
ambiguous scene
```

Unknown perception must remain uncertain rather than being hallucinated into a definitive description.

---

# PART III — MULTIMODAL FUSION

## 29. Why fusion is required

Audio and vision frequently describe the same event.

Example:

```text
Audio: impact sound
Vision: object fell
```

The assistant should ideally reason:

```text
Likely one event: object impact/fall
```

rather than treating them as unrelated events.

---

## 30. Fusion dimensions

Fusion can use:

- time proximity;
- spatial relationship;
- source relationship;
- semantic compatibility;
- object identity;
- motion correlation;
- speaker/face association;
- task context.

---

## 31. Temporal alignment

Different sensors have different latency.

Therefore fusion should operate over bounded temporal windows rather than requiring identical timestamps.

Example:

```text
Audio impact: 12:00:01.120
Visual movement: 12:00:01.300
```

These may represent the same event.

---

## 32. Spatial alignment

Where available, audio direction and camera position can be combined.

Example:

```text
Audio direction -> left side
Camera object -> left side
```

This increases association confidence.

The system should account for uncertain microphone/camera geometry.

---

## 33. Semantic fusion

Independent observations can be combined semantically.

Example:

```text
OCR: "FRAGILE"
Vision: package
Audio: impact
```

The fused interpretation might become:

```text
possible package impact
```

The system should preserve the underlying evidence and confidence.

---

## 34. Fusion does not create certainty

Three correlated detectors do not necessarily provide three independent confirmations.

For example, three vision models processing the same incorrect frame are not independent evidence.

Fusion must account for source dependence where practical.

---

## 35. Multimodal event representation

Conceptual structure:

```text
MultimodalObservation
├── event_id
├── source_observations[]
├── temporal_window
├── spatial_relationship
├── semantic_relationship
├── fused_hypotheses[]
├── confidence
├── contradictions[]
└── provenance_graph
```

---

## 36. Contradiction handling

Example:

```text
Audio: possible alarm
Vision: normal appliance
Other detector: normal room sound
```

The fusion engine should produce:

```text
alarm hypothesis confidence reduced
```

rather than selecting the most dramatic interpretation.

---

## 37. Perception-to-event conversion

Only meaningful state changes should necessarily become high-level events.

For example:

```text
Every frame:
  person still present
```

does not require a new important event every frame.

Instead:

```text
person.entered
person.moved
person.left
person.identity_changed
```

can represent meaningful transitions.

---

## 38. Perception memory

Perception maintains short-term working state for tracking.

Examples:

- current speaker tracks;
- current object tracks;
- current scene;
- recent audio patterns;
- active OCR regions.

This should not automatically become long-term user memory.

Long-term storage requires memory policy.

---

## 39. Confidence propagation

Confidence should propagate through transformations.

Example:

```text
Audio classifier confidence: 0.70
Vision confidence: 0.85
Association confidence: 0.60
```

The final fused event should reflect uncertainty instead of simply taking 0.85.

The exact mathematical combination is implementation-specific and must be validated empirically.

---

## 40. Perception errors and hallucination prevention

Perception is a major source of false information.

Therefore every perception-derived fact should retain:

- source;
- timestamp;
- detector/model;
- confidence;
- evidence reference;
- transformation chain.

The Cognitive Kernel should be able to ask:

> “What evidence caused you to believe this?”

without relying on the model's conversational memory.

---

## 41. Deep semantic perception

The Perception System should use LLMs only when deterministic/specialist perception is insufficient.

Example:

```text
OCR result -> enough
Object detector -> enough
Scene ambiguity -> semantic model
Complex visual question -> larger multimodal model
```

This aligns with the overall architecture of using LLMs where they provide unique value.

---

## 42. Relationship to the Cognitive LLM

The perception subsystem should not make autonomous user-facing decisions merely because it detected something.

It produces structured evidence.

The Cognitive Kernel decides:

- whether it matters;
- whether to remember it;
- whether to investigate;
- whether to ask the user;
- whether to call a tool;
- whether to interrupt.

---

## 43. Relationship to Moshi

Moshi is the assistant's speech interaction/mouth subsystem in the planned architecture.

The Perception System is independent of Moshi.

The flow may be:

```text
User speech
   |
   +--> Auditory Cortex -> semantic transcript/event
   |
   +--> Moshi -> real-time conversational voice processing
```

The exact division of responsibility must prevent duplicate expensive audio processing where possible.

Moshi's generated voice output should also be marked as system-generated audio so the Auditory Cortex does not mistakenly interpret the assistant's own speech as user speech.

---

## 44. Echo/self-speech suppression

A critical requirement is preventing the assistant from hearing itself.

The audio subsystem should maintain a model of locally generated assistant audio.

Possible mechanisms include:

- playback reference signal;
- echo cancellation;
- acoustic echo suppression;
- output-to-input correlation;
- temporal masking.

This is especially important when Moshi speaks continuously.

---

## 45. Laptop camera node

The laptop perception node should perform as much preprocessing locally as practical.

Preferred flow:

```text
Laptop camera
   |
   v
local frame preprocessing
   |
   v
local detection/tracking/OCR where practical
   |
   v
structured observations
   |
   v
secure desktop link
```

Raw video should not be continuously streamed to the desktop unless a capability explicitly requires it.

This reduces bandwidth, privacy exposure, and desktop processing load.

---

## 46. Adaptive raw-frame escalation

Sometimes the desktop needs the original frame.

Example:

```text
Structured observation:
  "unknown document detected"
```

The Cognitive Kernel may request:

```text
specific frame region
```

rather than the entire camera stream.

This creates a request-driven high-resolution path.

---

## 47. Distributed perception failure

If the laptop disconnects:

```text
node.offline
```

The desktop should:

- mark visual capabilities unavailable;
- continue auditory/local cognition;
- not assume the camera still exists;
- preserve pending visual tasks;
- retry according to policy;
- inform the user only when relevant.

---

## 48. Network boundary

The laptop-to-desktop link should be treated as a trusted local transport only after authentication.

Required concepts:

- node identity;
- mutual authentication;
- encrypted transport;
- capability authorization;
- replay protection;
- event provenance.

The fact that two devices share a Wi-Fi network is not sufficient trust.

---

## 49. Privacy controls

The user should be able to control:

- camera activation;
- microphone activation;
- screen capture;
- raw-frame retention;
- audio retention;
- OCR retention;
- identity recognition;
- remote transfer.

Privacy state should be visible to the OS and reflected in event metadata.

---

## 50. Resource management

Perception is potentially one of the largest resource consumers.

The Perception Scheduler should dynamically adjust:

- frame rate;
- resolution;
- model size;
- number of active detectors;
- OCR frequency;
- audio analysis complexity;
- tracking frequency.

When the user is actively interacting, resources can increase. When the system is idle, perception can reduce itself to low-cost monitoring.

---

## 51. Failure degradation levels

### Level 0 — full perception

All available local perception capabilities operate.

### Level 1 — reduced rate

Lower frame/audio processing frequency.

### Level 2 — specialist-only

Only essential detectors remain active.

### Level 3 — event-only

Use cheap triggers and explicit requests.

### Level 4 — unavailable

Capability is disabled or hardware failed.

The rest of the OS receives explicit capability state events.

---

## 52. Testing strategy

### Audio tests

- multiple speakers;
- overlapping speech;
- assistant speech echo;
- background television;
- unknown sounds;
- repeated noise;
- quiet environment;
- loud environment.

### Vision tests

- static scene;
- moving person;
- multiple people;
- changing lighting;
- small text;
- screen text;
- occlusion;
- camera movement;
- unknown objects.

### Fusion tests

- audio + visual impact;
- person speech + visible speaker;
- contradictory sensors;
- asynchronous timestamps;
- laptop disconnect;
- network delay.

---

## 53. Acceptance criteria

The Perception System is implementation-ready when it demonstrates:

- multiple concurrent audio sources can be represented independently;
- speech and non-speech are separated;
- assistant self-speech is suppressed from user perception;
- audio tracks preserve timestamps and confidence;
- camera processing can operate independently on the laptop;
- objects and people can be tracked over time;
- OCR retains source location and confidence;
- scene changes can trigger deeper analysis;
- visual and audio observations can be correlated;
- contradictory evidence reduces unjustified certainty;
- raw sensor data is not automatically retained forever;
- raw video need not be continuously streamed to the desktop;
- perception works offline for local capabilities;
- distributed perception survives temporary node failure;
- resource pressure reduces perception gracefully;
- perception uncertainty remains visible to cognition.

---

## 54. Binding architectural decisions

1. **Perception produces evidence, not unquestionable truth.**
2. **Audio is treated as multiple possible sources, not one transcript stream.**
3. **Vision separates detection, tracking, OCR, and identity.**
4. **Multimodal fusion preserves underlying evidence and uncertainty.**
5. **High-frequency raw sensing is aggressively filtered/aggregated.**
6. **The laptop is a first-class perception node.**
7. **Raw camera data is not continuously required by the desktop.**
8. **Moshi's generated audio must be distinguishable from environmental/user audio.**
9. **LLMs are used for semantic ambiguity, not routine sensor processing.**
10. **Perception history and long-term memory are separate systems.**
11. **Offline local perception remains functional without cloud services.**
12. **Every perception-derived claim remains traceable to evidence.**

---

## 55. Summary

The Perception System is the Cognitive OS's sensory layer.

Its job is not to constantly tell the assistant what everything “means.” Its job is to maintain a reliable, uncertainty-aware representation of what the environment may contain and how that environment is changing.

The architecture deliberately separates:

```text
sensing
  -> detection
  -> tracking
  -> evidence
  -> fusion
  -> attention
  -> cognition
```

This separation allows the system to process many simultaneous sounds and visual elements without requiring the large reasoning model to inspect everything continuously. It also allows the desktop and laptop to cooperate as one cognitive system while keeping raw sensory data local whenever possible.
