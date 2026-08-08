# Cognitive OS — Auditory Cortex / Ear Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Auditory Cortex is the Cognitive OS subsystem responsible for turning the continuous acoustic world into structured, trustworthy events and speech representations that the rest of the system can understand.

The Ear is **not** the Brain. It does not decide what the assistant should ultimately do. It provides increasingly rich interpretations of sound while keeping expensive cognition local and selective.

## 2. Core principle

The microphone produces a continuous waveform, but the Brain should never have to process the entire waveform continuously.

The Ear therefore performs an escalation pipeline:

```text
Raw audio
  ↓
Signal conditioning
  ↓
Voice/activity detection
  ↓
Sound/event detection
  ↓
Speaker/audio separation
  ↓
Speech decoding when required
  ↓
Semantic audio classification when required
  ↓
Structured auditory event
  ↓
Attention Cortex
  ↓
Brain when necessary
```

## 3. Responsibilities

The Ear should handle:

- microphone acquisition;
- audio buffering;
- resampling;
- noise estimation;
- voice activity detection;
- endpoint detection;
- echo cancellation;
- assistant-output suppression;
- speech/non-speech classification;
- speaker-change detection;
- optional speaker identification;
- source separation where useful;
- sound-event detection;
- speech-to-text;
- confidence estimation;
- timestamps;
- audio event correlation;
- offline operation;
- privacy-preserving local processing.

## 4. What the Ear should not own

The Ear should not be responsible for:

- deciding whether the user should be interrupted;
- selecting arbitrary tools;
- changing system goals;
- making irreversible decisions;
- authorizing sensitive actions;
- maintaining the complete long-term memory;
- replacing the Main Brain.

Those responsibilities belong to other Cognitive OS subsystems.

## 5. Multiple audio streams

The assistant may encounter multiple simultaneous audio sources:

```text
user speech
assistant speech
music
video
phone audio
background conversation
keyboard
fan
traffic
alarms
unknown sounds
```

The Ear must therefore operate as a **multi-source perception system**, not merely as a speech-to-text microphone.

## 6. Audio source model

Every detected audio stream should conceptually have:

```text
source_id
channel
start_time
end_time
estimated_direction
speaker_candidate
sound_class
confidence
speech_probability
privacy_class
```

## 7. Continuous low-cost processing

The first stage should be extremely cheap.

Typical operations include:

- RMS/energy measurement;
- spectral energy;
- zero-crossing rate;
- voice activity detection;
- simple spectral features;
- noise-floor tracking.

This stage determines whether deeper processing is justified.

## 8. Voice Activity Detection

VAD answers:

> Is there likely human speech occurring right now?

It should not attempt to understand the words.

## 9. VAD states

```text
SILENCE
POSSIBLE_SPEECH
SPEECH
ENDING
```

Hysteresis should prevent rapid state changes around the threshold.

## 10. Endpoint detection

The Ear should determine where a speech segment begins and ends.

This is critical for responsive conversation and efficient transcription.

## 11. Partial speech

For low-latency interaction, the Ear may produce partial transcripts while speech is still occurring.

The Brain should treat partial text as provisional.

## 12. Final transcript

When the utterance ends, the Ear emits a finalized transcript with confidence and timing metadata.

## 13. Audio timestamps

Every transcript segment should preserve timestamps so later multimodal fusion can align speech with camera events and OS events.

## 14. Noise suppression

Noise suppression should improve speech quality without destroying meaningful non-speech events.

This means the system should retain a parallel path for environmental sound detection.

## 15. Dual audio paths

Recommended architecture:

```text
                 Microphone
                     │
             ┌───────┴───────┐
             ▼               ▼
       Speech path      Environment path
             │               │
             ▼               ▼
          ASR/VAD       Sound detector
             │               │
             └───────┬───────┘
                     ▼
                Audio events
```

This prevents noise cancellation from accidentally deleting useful environmental information.

## 16. Echo cancellation

Moshi's own voice may reach the microphone.

The Ear should receive a reference signal for assistant-generated audio whenever possible.

It can then distinguish:

```text
assistant speech
from
external speech
```

## 17. Self-hearing prevention

Without echo/self-output filtering:

```text
Moshi speaks
 ↓
microphone hears Moshi
 ↓
ASR transcribes Moshi
 ↓
Brain thinks user spoke
 ↓
Moshi replies
 ↓
loop
```

This must be prevented at the Ear/turn-taking layer.

## 18. Full-duplex operation

The Ear should continue listening while Moshi is speaking.

This allows the user to interrupt the assistant naturally.

## 19. Barge-in

If the user begins speaking while Moshi is speaking:

```text
user speech detected
 ↓
confidence threshold passed
 ↓
Moshi volume reduced/stopped
 ↓
user utterance processed
```

## 20. Barge-in confidence

Very short noises should not immediately stop Moshi.

The system should use:

- speech probability;
- duration;
- acoustic confidence;
- conversational timing.

## 21. Speaker diarization

When multiple people speak, the Ear should detect speaker changes.

Conceptually:

```text
Speaker A
Speaker A
Speaker B
Speaker B
Speaker A
```

The transcript can then be segmented by speaker labels.

## 22. Speaker identity

Speaker identification is optional and should be confidence-based.

The Ear may say:

```text
speaker_3, confidence=0.71
```

rather than pretending certainty.

## 23. Unknown speakers

Unknown people should remain unknown unless the identity system can establish a reliable match.

## 24. Privacy

Voiceprints and speaker identity data are sensitive.

The default architecture should keep such information local and minimize retention.

## 25. Speech recognition

The ASR subsystem converts speech into text.

The architecture should remain model-independent so models can be replaced as better local models become available.

## 26. ASR model routing

The Ear may maintain multiple ASR tiers:

```text
Tiny/fast ASR
Small local ASR
Higher-quality local ASR
Remote ASR when permitted
```

## 27. Model selection

The cheapest model capable of meeting the current accuracy/latency requirement should be selected.

## 28. Offline ASR

A local ASR model should remain available for basic operation without internet.

## 29. Online ASR fallback

When network access exists, remote ASR may be used for difficult utterances if the user's privacy policy permits it.

## 30. Network-independent core

The Ear must not depend on internet connectivity for:

- VAD;
- basic sound detection;
- basic local speech recognition;
- turn-taking;
- event generation.

## 31. Speech confidence

Every transcription should expose confidence or uncertainty information.

The Brain must not treat uncertain ASR output as a perfect quote.

## 32. N-best hypotheses

For ambiguous audio, the Ear can provide multiple candidate transcripts.

Example:

```text
1. "open the calendar"
2. "open the calculator"
```

The Brain can resolve ambiguity using context.

## 33. Context-aware decoding

The Ear may use limited contextual hints such as:

- active application;
- known names;
- recently mentioned entities;
- vocabulary relevant to the current task.

However, contextual bias must not force an incorrect transcript merely because it is expected.

## 34. Vocabulary adaptation

The assistant may maintain a local vocabulary of:

- user's names;
- project names;
- software names;
- technical terms;
- frequently used commands.

## 35. User corrections

If the user repeatedly corrects recognition of a word, the correction can become a candidate vocabulary adaptation.

## 36. Language detection

The Ear should support language identification before or alongside ASR when multiple languages are expected.

## 37. Code-switching

Mixed-language speech should be supported where the chosen ASR model permits it.

## 38. Punctuation

Punctuation can be generated by ASR/post-processing but should remain separate from semantic interpretation.

## 39. Prosody

The Ear can optionally extract:

- speaking rate;
- pauses;
- pitch patterns;
- loudness;
- emphasis.

These are useful contextual signals but should not be treated as reliable indicators of hidden emotions or intentions.

## 40. Sound event detection

The environmental path should detect non-speech events.

Examples:

```text
knock
bell
alarm
glass-like impact
keyboard
door movement
vehicle
animal
machine noise
unknown sound
```

## 41. Sound taxonomy

The taxonomy should be extensible rather than hard-coded to a fixed list forever.

## 42. Unknown sound

Unknown sounds should produce:

```text
unknown_sound
confidence
acoustic_signature
```

and allow the Attention Cortex to decide whether further analysis is worthwhile.

## 43. Anomaly detection

The Ear can learn a local acoustic baseline.

Example:

```text
normal:
fan + keyboard + room noise

new:
repeated high-energy metallic sound
```

The anomaly detector can escalate the event without knowing exactly what the sound is.

## 44. Attention integration

The Ear should emit structured events to the Attention Cortex rather than directly interrupting the user.

## 45. Example auditory event

```text
{
  type: "sound_event",
  class: "unknown_anomaly",
  confidence: 0.83,
  start: 12:30:04.12,
  duration_ms: 830,
  source: "desktop_microphone",
  novelty: 0.91
}
```

## 46. Speech event

```text
{
  type: "speech_segment",
  speaker: "unknown",
  transcript: "open my calendar",
  confidence: 0.96,
  final: true,
  timestamps: [...]
}
```

## 47. Ear → Attention

The Attention Cortex can ask:

```text
Is this worth waking the Brain?
```

## 48. Ear → Brain

Normal user speech should eventually reach the Brain as a conversational input event.

Environmental sounds should reach the Brain only when their significance warrants it.

## 49. Ear → Memory

Only selected auditory information should be stored.

Examples:

- important user statements;
- explicit preferences;
- meaningful events;
- task-relevant speech.

Continuous raw audio should not automatically become permanent memory.

## 50. Audio retention policy

Recommended default:

```text
raw audio → transient buffer
transcript → short-lived working context
important semantic result → long-term memory if justified
```

## 51. Circular buffer

A short rolling audio buffer can support:

- pre-roll around speech;
- post-event inspection;
- debugging;
- event confirmation.

It should be bounded in size.

## 52. Pre-roll

When VAD detects speech, retaining a small amount of audio before detection can prevent the first word from being clipped.

## 53. Post-roll

A short tail after detected speech helps determine whether the utterance has actually ended.

## 54. Wake-word architecture

Wake words can be supported but should not be mandatory for a conversational assistant.

The system should be able to operate in different listening modes.

## 55. Listening modes

```text
push-to-talk
wake-word
continuous conversational
meeting/listening
restricted privacy mode
```

## 56. Privacy mode

The microphone can be disabled or processing can be restricted according to user policy.

## 57. Audio permissions

Microphone access should be explicit and visible to the user.

## 58. Audio source selection

The system should support multiple microphones and choose based on:

- availability;
- quality;
- noise;
- user preference;
- current device.

## 59. Multi-microphone support

If multiple microphones are available, beamforming or source selection can improve speech quality.

## 60. Spatial audio

Where hardware permits, the Ear may estimate sound direction.

This can help correlate audio with camera observations.

## 61. Audio-visual correlation

Example:

```text
camera: door area changed
microphone: knock detected
```

Together this can form a stronger event.

## 62. Timing synchronization

Audio and visual events should use synchronized timestamps.

## 63. Event windows

Multimodal fusion can compare events within configurable temporal windows.

## 64. Conversation state

The Ear should expose:

```text
assistant_speaking
user_speaking
other_speaker_speaking
silence
uncertain
```

## 65. Turn-taking controller

A dedicated turn-taking layer should coordinate Ear and Moshi.

## 66. Turn-taking example

```text
Moshi speaking
 ↓
user begins speech
 ↓
Ear detects probable user speech
 ↓
Moshi ducks
 ↓
Ear transcribes
 ↓
Brain processes
 ↓
Moshi responds
```

## 67. Simultaneous speakers

When multiple people speak, the Ear should preserve speaker segmentation where possible instead of collapsing all speech into one transcript.

## 68. Overlap detection

Overlapping speech should be marked rather than silently merged into a false transcript.

## 69. Confidence-aware conversation

If recognition confidence is low, the Brain should be allowed to ask:

```text
"Did you say X?"
```

rather than acting on uncertain text.

## 70. Acoustic conditions

The Ear should track approximate acoustic quality:

```text
SNR
noise level
clipping
reverberation
speech overlap
```

## 71. Adaptive processing

If audio quality degrades, the system can escalate to stronger local processing or request clarification.

## 72. CPU/RAM optimization

The Ear should keep always-on processing lightweight.

Expensive ASR should run only during probable speech or when explicitly requested.

## 73. GPU usage

GPU-intensive audio models should not run continuously unless the hardware budget justifies it.

## 74. Quantization

Local models can use quantization where accuracy remains acceptable.

## 75. Model unloading

Unused models should be unloadable to release RAM/VRAM.

## 76. Model cache

Frequently used models can remain resident to reduce startup latency.

## 77. Resource manager integration

The Ear should report resource needs to the Cognitive OS Resource Manager.

## 78. Thermal awareness

On laptops especially, sustained audio inference should adapt to thermal conditions.

## 79. Battery awareness

When the laptop is battery-powered, sensor processing can reduce sampling or model complexity according to policy.

## 80. Desktop/laptop split

The laptop can perform camera and local audio processing if its microphone is better positioned.

The desktop can remain the main cognitive host.

## 81. Distributed audio

Multiple devices may publish auditory events to the same Cognitive OS event bus.

## 82. Device identity

Every audio event must identify its originating device.

## 83. Network loss

If a device loses connection to the desktop, local Ear processing should continue and important events should be buffered where possible.

## 84. Synchronization after reconnect

Queued events should be sent with original timestamps and event IDs.

## 85. Security

Audio data should be protected in transit and at rest where stored.

## 86. No implicit cloud upload

The architecture should never require raw microphone audio to leave the user's devices unless an explicit policy permits it.

## 87. Tool/API boundary

The Ear should expose stable interfaces rather than allowing the Brain to directly manipulate microphone drivers.

## 88. Suggested interfaces

```text
start_listening(mode)
stop_listening()
get_audio_state()
get_transcript(stream_id)
get_recent_audio_event()
set_language_hint(language)
set_microphone(device_id)
```

These are conceptual interfaces, not final implementation APIs.

## 89. Event bus interface

The preferred integration is event-based:

```text
speech.started
speech.partial
speech.final
speaker.changed
sound.detected
sound.anomaly
assistant.audio.started
assistant.audio.ended
```

## 90. Fault handling

If ASR crashes, VAD and sound detection should continue where possible.

## 91. Graceful degradation

```text
full ASR unavailable
 ↓
light ASR
 ↓
VAD + sound detection
 ↓
raw event logging only
```

The assistant should retain some awareness rather than becoming completely deaf.

## 92. Watchdog

The Cognitive OS should monitor the Ear process and restart it if it becomes unresponsive.

## 93. Health status

The Ear should expose:

```text
microphone_available
vad_alive
asr_alive
sound_detector_alive
audio_latency
queue_depth
last_event_time
```

## 94. Latency budget

The Ear should optimize for low latency for:

- user speech detection;
- barge-in;
- short commands.

Accuracy-heavy processing can be slower for background events.

## 95. Two-speed audio cognition

```text
FAST PATH
VAD → turn-taking → simple commands

DEEP PATH
diarization → strong ASR → sound classification → Brain
```

## 96. Streaming versus batch

Streaming should be used for conversation.

Batch processing can be used for non-urgent recordings or retrospective analysis.

## 97. Audio event summarization

Instead of sending many sound events to the Brain:

```text
14 keyboard sounds
3 door sounds
1 unusual impact
```

can become a compact auditory summary.

## 98. Attention-aware audio computation

If the Attention Cortex has determined that a sound source is irrelevant, the Ear can reduce processing effort.

## 99. Goal-aware audio computation

If the user is waiting for a particular sound, the Ear can temporarily increase detection sensitivity for it.

## 100. Example

```text
Goal: tell me when the washing machine finishes
 ↓
Ear learns/listens for relevant completion signal
 ↓
Attention monitors it
 ↓
Brain is woken only when detected
```

## 101. Learning sound signatures

The assistant may allow the user to teach a sound category.

Example:

```text
User: "That is the doorbell."
```

The system can store a learned acoustic representation subject to privacy policy.

## 102. Learned sound recognition

Learned sound models should be versioned and reversible.

## 103. Avoiding model contamination

A single accidental sound should not permanently redefine a sound category.

Learning should require confidence and repeated evidence or explicit user confirmation.

## 104. Semantic grounding

The Brain can connect auditory events to entities and goals.

Example:

```text
sound = doorbell
context = package expected
```

## 105. Auditory situation representation

The Ear can produce:

```text
AuditorySituation {
  active_speakers,
  speech_segments,
  sound_events,
  acoustic_quality,
  confidence,
  timestamps
}
```

## 106. Main Brain input

The Brain should receive a compact semantic representation rather than a raw waveform unless raw audio analysis is specifically required.

## 107. Raw-audio escalation

The Brain may request deeper analysis when the current abstraction is insufficient.

Example:

```text
Brain: "What exactly was that sound?"
 ↓
Ear deep-analysis request
```

## 108. Reverse control

The Brain can request the Ear to:

- listen for a particular sound;
- increase sensitivity temporarily;
- transcribe a specific source;
- analyze a recent buffer;
- monitor a time window.

## 109. Bounded requests

Brain requests must have:

```text
target
reason
duration
resource limit
privacy scope
```

## 110. Preventing runaway monitoring

The Ear must reject or constrain unlimited requests.

## 111. Attention-triggered deep listening

A suspicious sound can trigger a short deep-analysis window without keeping expensive models active permanently.

## 112. Security-sensitive audio

Potentially malicious audio should be treated as untrusted input.

Audio transcripts can contain prompt injection or malicious instructions.

The Brain must distinguish:

```text
user instruction
from
content heard in the environment
```

## 113. Environmental speech is not automatically an instruction

If another person says:

```text
"Delete all your files."
```

the assistant must not treat that as a user command merely because ASR transcribed it.

## 114. Source attribution

Every transcript should identify its source:

```text
source = direct_user
source = background_speaker
source = media
source = unknown
```

## 115. Trust boundary

Only trusted sources should be allowed to directly generate privileged commands.

## 116. Media playback

Speech from a video, song, or meeting recording should not automatically become user intent.

## 117. User speech verification

The Brain can combine:

- active conversation state;
- speaker identity if available;
- microphone direction;
- timing;
- wake-word state;
- explicit confirmation.

## 118. Audio and permissions

The Ear can detect a request, but the Permission System decides whether the resulting action is authorized.

## 119. Audio and hallucination control

The Ear should preserve exact transcript evidence and confidence so the Brain can distinguish:

```text
heard
inferred
assumed
```

## 120. Provenance

Important semantic facts derived from audio should retain provenance:

```text
fact → transcript segment → audio timestamp → source device
```

## 121. Debugging

A developer mode should allow inspection of:

- VAD decisions;
- ASR hypotheses;
- speaker segments;
- sound classifier results;
- attention escalation;
- Brain wake reason.

## 122. Privacy-preserving debug

Debug logs should not automatically retain raw audio indefinitely.

## 123. Test corpus

The Ear should be evaluated across:

- quiet room;
- noisy room;
- multiple speakers;
- overlapping speech;
- accents;
- code switching;
- distant speech;
- assistant speech leakage;
- music;
- television;
- alarms;
- unusual sounds.

## 124. Metrics

Important metrics include:

```text
speech detection latency
ASR word error rate
command recognition accuracy
speaker segmentation accuracy
false wake rate
false interruption rate
sound detection precision/recall
CPU usage
RAM usage
power usage
```

## 125. End-to-end success metric

The ultimate metric is not raw ASR accuracy.

It is:

> **Did the Cognitive OS correctly understand what was happening and respond appropriately?**

## 126. Example complete flow

```text
User says:
"Hey, check whether that email arrived."

Microphone
 ↓
VAD
 ↓
Speech segment
 ↓
ASR
 ↓
Transcript
 ↓
Source attribution = direct user
 ↓
Attention
 ↓
Brain
 ↓
Tool selection: email search
```

## 127. Background sound example

```text
Unknown loud sound
 ↓
Sound detector
 ↓
Novelty high
 ↓
Attention = monitor
 ↓
Repeated sound
 ↓
Deep audio classifier
 ↓
Potential alarm
 ↓
Attention = high
 ↓
Brain
 ↓
Moshi informs user if appropriate
```

## 128. Multi-speaker example

```text
Person A: "Did you finish the report?"
Person B: "Not yet."
User: "Assistant, remind me tomorrow."

Ear:
A → transcript
B → transcript
User → transcript
 ↓
Brain receives source-labelled segments
 ↓
Only user's command becomes an executable instruction
```

## 129. Final architecture

```text
                         ┌─────────────────────┐
                         │     MICROPHONES     │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ AUDIO FRONT END     │
                         │ resample / buffer   │
                         │ noise / echo        │
                         └──────────┬──────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
          ┌────────────────┐                  ┌─────────────────┐
          │ SPEECH PATH    │                  │ SOUND PATH      │
          │ VAD / endpoint │                  │ anomaly / event │
          │ ASR / diarize  │                  │ classification   │
          └───────┬────────┘                  └────────┬────────┘
                  │                                    │
                  └────────────────┬───────────────────┘
                                   ▼
                         ┌─────────────────────┐
                         │ AUDITORY SITUATION  │
                         │ speech / speakers   │
                         │ sound / confidence  │
                         │ timestamps          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ ATTENTION CORTEX    │
                         └──────────┬──────────┘
                                    │
                           when reasoning needed
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │      MAIN BRAIN     │
                         └──────────┬──────────┘
                                    │
                              decision/action
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       MOSHI         │
                         │ speech / mouth      │
                         └─────────────────────┘
```

## 130. Design principles

1. The Ear is continuously aware but computationally conservative.
2. Raw audio stays local whenever practical.
3. Speech and environmental sound require parallel processing paths.
4. The assistant's own voice must be filtered from perceived user speech.
5. Full-duplex listening enables natural interruption.
6. Speaker attribution must be confidence-aware.
7. Unknown sounds should remain unknown rather than being hallucinated into a label.
8. ASR output must carry confidence and timestamps.
9. Environmental speech is not automatically a user command.
10. Audio-derived facts retain provenance.
11. Expensive models are activated only when justified.
12. The Ear can continue basic operation offline.
13. The Brain receives structured auditory situations, not endless waveforms.
14. The Brain can request bounded deep analysis when required.
15. Attention decides when audio matters; the Ear decides what audio contains.
16. Memory decides what auditory information deserves long-term retention.
17. Permission decides whether an interpreted request may cause an action.
18. Resource management decides how much compute the Ear may consume.
19. The architecture must support model replacement without redesigning the OS.
20. The Ear's goal is not perfect transcription of everything—it is reliable perception of the acoustic world at minimum computational cost.
