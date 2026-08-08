# Cognitive OS — Cerebellum / Motor & Real-Time Coordination Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Cerebellum layer is the Cognitive OS subsystem responsible for **fast, continuous, low-latency coordination of actions and outputs**.

It does not decide the assistant's ultimate goals. The Brain decides what should happen; the Cerebellum makes execution smooth, timely, interruptible, and resource-aware.

The design is inspired by the functional idea of a cerebellum rather than attempting to reproduce biological neuroscience literally.

## 2. Core principle

Do not make the Main Brain perform every tiny timing decision.

Instead:

```text
Brain:
"Speak this answer."
        ↓
Cerebellum:
stream / pace / interrupt / coordinate
        ↓
Moshi
```

And similarly:

```text
Brain:
"Move cursor to button and click it."
        ↓
Motor Coordinator
        ↓
OS input subsystem
```

## 3. Responsibilities

The Cerebellum layer should coordinate:

- real-time output timing;
- speech streaming coordination;
- user interruption;
- tool execution handoff timing;
- UI input sequences;
- sensor-action synchronization;
- animation/state transitions;
- actuator/resource timing;
- cancellation;
- retries of safe transient operations;
- execution pacing;
- action-state tracking;
- latency management;
- resource-aware execution.

## 4. What it should not own

It should not independently:

- invent goals;
- reinterpret user intent beyond execution safety;
- bypass permissions;
- approve sensitive actions;
- decide arbitrary tool selection;
- rewrite long-term memory;
- replace the Brain's reasoning.

## 5. Why this layer exists

Without a motor/coordination layer, every operation would return to the LLM:

```text
LLM → speak 50 ms
LLM → wait
LLM → check interruption
LLM → continue
LLM → adjust timing
```

This wastes compute and creates latency.

The Cerebellum handles these loops deterministically.

## 6. Real-time versus cognitive time

The Cognitive OS should separate two timescales:

```text
COGNITIVE TIME
seconds → minutes
planning / reasoning / tool selection

REAL-TIME TIME
milliseconds → seconds
streaming / timing / interruption / coordination
```

## 7. Main Brain boundary

The Brain produces an **Action Plan**.

The Cerebellum turns it into an **Execution Plan**.

```text
Action Plan
 ↓
validation
 ↓
resource check
 ↓
timing
 ↓
execution
 ↓
feedback
```

## 8. Action object

A conceptual action object:

```text
Action {
  action_id,
  goal_id,
  type,
  parameters,
  priority,
  deadline,
  cancellable,
  reversible,
  permission_scope,
  resource_budget
}
```

## 9. Execution state machine

Every action should have explicit state.

```text
CREATED
  ↓
VALIDATING
  ↓
READY
  ↓
RUNNING
  ↓
COMPLETED
```

Alternative exits:

```text
CANCELLED
FAILED
TIMED_OUT
BLOCKED
PAUSED
```

## 10. No ambiguous action state

The system should never rely on the LLM's text alone to know whether an action actually happened.

The execution layer must report the authoritative state.

## 11. Example

Brain says:

```text
open browser
```

Cerebellum reports:

```text
action accepted
process started
window detected
completed
```

The Brain should not hallucinate success before receiving confirmation.

## 12. Feedback loop

```text
Brain
 ↓
Action
 ↓
Cerebellum
 ↓
Tool / OS / device
 ↓
Result
 ↓
Cerebellum
 ↓
Brain
```

## 13. Fast feedback

Some results should be consumed locally without waking the Brain.

Example:

```text
Moshi finished speaking
```

is normally a coordination event, not a reasoning event.

## 14. Significant feedback

Events that change the task state can wake the Brain.

Example:

```text
requested file not found
```

## 15. Event classes

Recommended classes:

```text
REAL_TIME
EXECUTION
STATUS
ERROR
USER_INTERRUPT
RESOURCE
SAFETY
```

## 16. Priority

Actions should have priority independent of LLM generation order.

Example:

```text
emergency stop > user interruption > active task > background task
```

## 17. Preemption

A high-priority action may pause or cancel a lower-priority action when policy permits.

## 18. User interruption

The user must be able to interrupt ongoing assistant activity.

```text
Moshi speaking
 ↓
Ear detects user speech
 ↓
Cerebellum receives interrupt
 ↓
Moshi stops/ducks
 ↓
Brain receives new input
```

## 19. Immediate versus deferred interruption

Some actions can be stopped immediately.

Others may require safe completion.

For example:

```text
stop speech → immediate
cancel network search → usually immediate
terminate file write → depends on atomicity
```

## 20. Cancellation tokens

Every cancellable action should have a cancellation mechanism.

Conceptually:

```text
cancel(action_id)
```

## 21. Cancellation propagation

Cancellation should propagate down the execution chain.

```text
Goal
 ↓
Action Plan
 ↓
Tool
 ↓
Subprocess
 ↓
Network request
```

## 22. Zombie action prevention

After cancellation, stale workers must not continue acting silently.

## 23. Action ownership

Every running operation should identify:

```text
goal_id
action_id
worker_id
initiator
permission scope
```

## 24. Moshi coordination

Moshi is the **mouth/voice subsystem**.

The Cerebellum coordinates its real-time operation without becoming the language-generating Brain.

## 25. Speech output pipeline

```text
Brain text/semantic response
        ↓
Cerebellum speech controller
        ↓
Moshi
        ↓
audio output
```

## 26. Streaming speech

The Brain should be able to provide output incrementally while the Cerebellum handles streaming to Moshi.

## 27. First-token latency

The assistant should begin speaking as soon as enough safe content is available rather than waiting for the entire response.

## 28. Safe streaming boundary

Sensitive or uncertain content may need to be validated before being spoken.

## 29. Speech chunks

The Cerebellum can segment generated text into speech-friendly chunks.

Example:

```text
chunk 1 → Moshi
chunk 2 → queue
chunk 3 → queue
```

## 30. Speech queue

The speech queue should support:

- priority;
- cancellation;
- replacement;
- pause;
- resume;
- interruption.

## 31. Speech replacement

If the Brain corrects itself before a queued chunk is spoken, stale chunks must be removed.

## 32. Prosody metadata

The Brain or speech layer may provide optional metadata:

```text
emphasis
pause
sentence boundary
speaking style
```

The Cerebellum schedules it but does not invent semantic meaning.

## 33. Backpressure

If Moshi cannot consume generated audio fast enough, generation should slow or buffer according to policy.

## 34. Audio synchronization

Moshi output events should be timestamped so the Ear can suppress assistant speech accurately.

## 35. Echo coordination

The Cerebellum publishes:

```text
assistant_audio_started
assistant_audio_finished
```

and optionally an audio reference signal to the Ear.

## 36. Turn-taking

The Cerebellum is a key coordinator for:

```text
listen
speak
listen while speaking
interrupt
resume
```

## 37. Full-duplex behavior

Moshi can continue speaking while the Ear listens for a genuine user interruption.

## 38. Natural conversation

The goal is not rigid alternating turns.

The system should support:

```text
assistant speaks
user interrupts
assistant stops
user finishes
assistant responds
```

## 39. Tool execution coordination

The Brain chooses tools.

The Tool/Action layer executes them.

The Cerebellum manages timing and state around that execution.

## 40. Tool lifecycle

```text
requested
validated
started
progress
result
completed
failed
cancelled
```

## 41. Progress reporting

Long-running actions may emit progress without waking the Brain for every update.

Example:

```text
20%
40%
60%
80%
100%
```

can be summarized into a small state.

## 42. Brain wake policy

The Cerebellum should wake the Brain only when progress changes meaningfully or the task requires reasoning.

## 43. Example

File copy:

```text
progress events → Cerebellum
completion → Brain
failure → Brain
```

## 44. Deterministic operations

Operations with clear deterministic semantics should be handled without an LLM.

Examples:

- waiting;
- retrying safe transient network calls;
- buffering;
- streaming;
- timing;
- checking process state;
- debouncing events.

## 45. Why not LLM?

These tasks do not require semantic reasoning.

Using an LLM would increase:

- latency;
- CPU/GPU load;
- cost;
- failure surface.

## 46. Motor primitives

The system should expose reusable primitives such as:

```text
speak()
stop_speaking()
pause_speaking()
resume_speaking()
click()
type_text()
move_pointer()
open_app()
close_app()
wait()
monitor()
cancel()
```

These are execution primitives, not goals.

## 47. Composite actions

A Brain plan may combine primitives:

```text
open browser
→ navigate
→ wait for page
→ inspect
→ click
```

## 48. State-aware execution

Each primitive should verify expected state where necessary.

## 49. Example

Do not blindly click after:

```text
open browser
```

Instead:

```text
browser process exists
 ↓
window available
 ↓
page ready
 ↓
click
```

## 50. Retry policy

Retries should be deterministic and bounded.

## 51. Retry categories

```text
safe transient retry
conditional retry
never retry automatically
```

## 52. Example safe retry

Temporary connection failure may be retried.

## 53. Example dangerous retry

A payment submission should not be blindly retried unless idempotency is established.

## 54. Idempotency

Actions should declare whether repeating them is safe.

## 55. Action metadata

```text
idempotent
reversible
side_effect_level
```

## 56. Safety gate

The Cerebellum must not bypass the Permission System because an action is technically executable.

## 57. Permission interaction

```text
Brain proposes action
 ↓
Permission System
 ↓
approved/denied/confirmation required
 ↓
Cerebellum executes if approved
```

## 58. Human confirmation

If confirmation is required, the Cerebellum pauses the action safely.

## 59. Confirmation timeout

Pending confirmations should expire rather than remaining indefinitely.

## 60. Physical-device actions

If future versions control physical devices, the same execution architecture can coordinate them.

## 61. Desktop UI actions

Mouse and keyboard automation should be represented as explicit motor actions rather than arbitrary hidden keystrokes.

## 62. UI safety

Before destructive UI actions, the system should verify target identity and permission requirements.

## 63. Action verification

After an action, the system should obtain evidence of success when practical.

```text
click
 ↓
UI changed
 ↓
verified
```

## 64. Vision feedback

The Cerebellum can request visual confirmation after a UI action.

## 65. Audio feedback

The Ear can confirm acoustic state changes when relevant.

## 66. Multimodal execution loop

```text
Brain plan
 ↓
Cerebellum executes
 ↓
Eye observes
 ↓
Ear observes
 ↓
Cerebellum compares expected vs actual
 ↓
Brain only if discrepancy matters
```

## 67. Expected-state model

Every action can optionally specify:

```text
expected_before
expected_after
```

## 68. Example

```text
Action: open calculator
Expected after: calculator window exists
```

## 69. Failure classification

Failures should be structured:

```text
NOT_FOUND
PERMISSION_DENIED
TIMEOUT
RESOURCE_LIMIT
DEVICE_UNAVAILABLE
USER_CANCELLED
UNEXPECTED_STATE
UNKNOWN
```

## 70. Error recovery

Simple deterministic failures can be handled locally.

Complex failures return to the Brain.

## 71. Example

```text
browser not found
 ↓
Cerebellum checks known browser alternatives
 ↓
if policy allows → launch configured browser
 ↓
otherwise → Brain
```

## 72. No silent substitution

The Cerebellum must not substitute a different tool or application if doing so changes the user's intent or permission scope.

## 73. Deadline management

Actions can have deadlines.

Example:

```text
notify user before meeting
```

## 74. Deadline escalation

If a deadline is approaching, priority may increase according to the Goal/Attention policy.

## 75. Scheduling

Scheduled execution belongs to the OS scheduler, while the Cerebellum handles the real-time execution phase.

## 76. Background work

Long-running background work should not monopolize interactive resources.

## 77. Resource classes

```text
interactive
background
maintenance
emergency
```

## 78. Resource arbitration

The Resource Manager can preempt background work for interactive tasks.

## 79. GPU arbitration

Example:

```text
Moshi speech generation
vs
vision model
vs
Brain LLM
```

The Resource Manager decides allocation; the Cerebellum responds to available execution capacity.

## 80. CPU arbitration

High-frequency deterministic loops should be lightweight and avoid competing with large model inference unnecessarily.

## 81. Thermal throttling

If thermal limits are reached, background motor/automation work should yield before interactive behavior.

## 82. Battery policy

On battery power:

```text
background monitoring ↓
background automation ↓
interactive latency preserved
```

unless the user explicitly chooses otherwise.

## 83. Network loss

The Cerebellum must distinguish:

```text
network-dependent action
local action
```

## 84. Offline execution

Local actions should continue when possible.

Examples:

- speak with Moshi;
- local application control;
- local file operations;
- local memory retrieval;
- local sensor coordination.

## 85. Online action failure

If an online tool is unavailable, the Cerebellum returns a structured failure rather than pretending the action succeeded.

## 86. Queueing

Some network-dependent actions can be queued for later execution if the Brain/Goal Manager explicitly permits deferred execution.

## 87. No implicit deferred side effects

The system must not silently perform a future action unless the user or policy explicitly authorized that behavior.

## 88. Action journaling

Every meaningful action should generate a compact execution record:

```text
action_id
start
end
status
result
error
permission
```

## 89. Execution truth

The action journal is authoritative for whether an action actually ran.

## 90. Brain context

The Brain should receive action summaries rather than low-level motor noise.

Example:

```text
browser opened successfully
```

instead of hundreds of mouse events.

## 91. Debug mode

Developers can inspect the low-level events when necessary.

## 92. Normal mode

Low-level motor events remain below the Brain context boundary.

## 93. Learning from execution

The system can learn timing characteristics without allowing the LLM to rewrite execution safety rules automatically.

Example:

```text
application X usually takes 2.1 seconds to start
```

## 94. Adaptive timing

Timing estimates can improve scheduling.

## 95. Safety limits remain fixed

Learning may optimize performance but must not weaken permission or safety constraints.

## 96. Habit integration

The Basal Ganglia/Goal Manager can identify repeated user-approved action patterns.

The Cerebellum executes those patterns deterministically once authorized.

## 97. Example habit

```text
User repeatedly opens project dashboard every morning.
```

The system may eventually offer or automate the routine according to the user's policy.

## 98. Habit boundary

A repeated behavior is not automatically permission for every future variant.

## 99. Context-sensitive execution

Actions should verify the current context before applying learned habits.

## 100. Action templates

Reusable workflows can be stored as parameterized templates.

```text
open_project(name)
```

## 101. Template execution

The Brain supplies parameters; the Cerebellum executes the known workflow.

## 102. Template verification

Templates should have version and permission metadata.

## 103. Dynamic tools

New tools created by the Skill/Tool system must expose standardized execution contracts so the Cerebellum can coordinate them.

## 104. Tool adapter

```text
Brain-selected tool
 ↓
Tool adapter
 ↓
Cerebellum execution
 ↓
result
```

## 105. Tool timeouts

Every external or potentially blocking operation should have a timeout or cancellation strategy unless explicitly designed as a persistent service.

## 106. Persistent services

Long-lived services should be represented as managed processes with health checks.

## 107. Health checks

The Cerebellum should be able to determine:

```text
worker alive
worker responsive
worker stuck
worker crashed
```

## 108. Watchdogs

Failed execution workers should be isolated and restarted where safe.

## 109. No automatic restart for dangerous state

Processes involving sensitive external side effects may require Brain or human review before restart.

## 110. Event ordering

Execution events should carry sequence numbers or monotonic timestamps to prevent stale updates from overriding newer state.

## 111. Exactly-once versus at-least-once

The architecture should explicitly classify action delivery semantics.

For dangerous side effects, idempotency and verification are more important than blindly retrying.

## 112. Race conditions

Concurrent actions targeting the same resource should be coordinated.

Example:

```text
Action A edits file
Action B deletes file
```

The system must prevent uncontrolled races.

## 113. Resource locks

The execution layer can use bounded locks for shared resources.

## 114. Deadlock prevention

Locks should be acquired in a defined order or use timeout-based recovery.

## 115. User-facing progress

The Cerebellum can expose meaningful progress to Moshi/UI without waking the Brain unnecessarily.

## 116. Example

```text
Moshi:
"I'm still working on that — almost done."
```

This can be produced from execution state if policy allows, without requiring a fresh reasoning cycle.

## 117. Autonomous interruption

If an action fails repeatedly or reaches a safety threshold, the Cerebellum can pause it and notify the Brain.

## 118. Cerebellum-triggered Brain wake

The assistant can therefore become active without a new user message:

```text
action running
 ↓
unexpected event
 ↓
Cerebellum detects meaningful deviation
 ↓
Brain wake request
```

## 119. Example

```text
Goal: download report
 ↓
network disconnects
 ↓
Cerebellum retries safely
 ↓
still unavailable
 ↓
Brain wakes
 ↓
Brain chooses alternative strategy
```

## 120. Autonomous execution limits

The Cerebellum can react automatically only within pre-authorized execution policies.

It cannot create unlimited autonomy from nowhere.

## 121. Emergency stop

A global stop mechanism should immediately cancel cancellable actions and silence output where appropriate.

## 122. Hardware/software separation

The Cerebellum should operate through standardized drivers/adapters rather than hardcoding hardware assumptions.

## 123. Device adapters

Examples:

```text
audio_output_adapter
keyboard_adapter
mouse_adapter
window_adapter
camera_adapter
smart_device_adapter
```

## 124. Adapter contract

Each adapter should expose:

```text
capabilities
state
execute
cancel
health
```

## 125. Capability discovery

The Brain should not assume a device capability exists.

The Tool/Capability Registry reports available actions.

## 126. Dynamic hardware

If a new device appears, the OS can register its capabilities without changing the Brain architecture.

## 127. Execution sandbox

Potentially dangerous automation should execute inside constrained workers where possible.

## 128. Least privilege

Workers should receive only the permissions required for their action.

## 129. Audit trail

Security-relevant execution should produce audit records.

## 130. User transparency

The user should be able to inspect meaningful autonomous actions and their origin.

## 131. Action provenance

Every action should answer:

```text
Who/what requested it?
Which goal caused it?
Which policy authorized it?
Which worker executed it?
What was the result?
```

## 132. Brain provenance

The Brain's reasoning need not expose private chain-of-thought, but the system should preserve structured decision metadata such as:

```text
goal_id
action_id
tool_id
policy_id
confidence/status
```

## 133. Preventing hallucinated execution

Never infer:

```text
"I clicked it"
```

from an LLM-generated sentence.

Only the execution layer can confirm it.

## 134. Execution result schema

```text
ExecutionResult {
  action_id,
  status,
  started_at,
  completed_at,
  result_data,
  evidence,
  error_code
}
```

## 135. Evidence

Evidence can be:

- process state;
- API response;
- file hash;
- UI state;
- sensor confirmation;
- device acknowledgment.

## 136. Human-visible response

The Brain turns verified execution results into natural language.

Moshi delivers the final response.

## 137. Example complete flow

```text
User:
"Open my project folder."

Ear
 ↓
Brain
 ↓
Goal/Action plan
 ↓
Permission
 ↓
Cerebellum
 ↓
File-system adapter
 ↓
folder opened
 ↓
execution evidence
 ↓
Brain
 ↓
Moshi: "Done."
```

## 138. Example failure

```text
User:
"Open my project folder."

Brain → action
 ↓
Cerebellum
 ↓
folder unavailable
 ↓
structured error
 ↓
Brain
 ↓
Moshi:
"I couldn't find that folder."
```

## 139. Example interruption

```text
Brain generating answer
 ↓
Moshi speaking
 ↓
User interrupts
 ↓
Ear → interrupt event
 ↓
Cerebellum → stop speech
 ↓
Brain → new user request
```

## 140. Example multimodal control

```text
Brain:
"Watch for the package and tell me when it arrives."
 ↓
Goal Manager
 ↓
Eye monitoring goal
 ↓
visual event
 ↓
Attention
 ↓
Cerebellum schedules notification
 ↓
Brain/Moshi informs user
```

## 141. Offline example

Internet disappears.

```text
Brain local model
 +
Moshi
 +
Ear
 +
Eye
 +
Cerebellum
 +
local tools
```

continue operating.

Only network-dependent actions fail or become queued according to policy.

## 142. Resource optimization

The Cerebellum should be predominantly deterministic code rather than an LLM.

This is one of the largest opportunities to reduce resource usage.

## 143. Why deterministic code wins here

Real-time coordination requires:

- predictable latency;
- precise state;
- repeatability;
- cancellation;
- low CPU cost.

These are software-engineering problems, not language-reasoning problems.

## 144. LLM boundary

Use the LLM when the system must decide:

```text
what should happen?
why?
which strategy?
which tool?
what does this result mean?
```

Use the Cerebellum when the system already knows:

```text
how to execute it safely and continuously.
```

## 145. Performance target

The Cerebellum should add minimal latency to interactive actions.

## 146. Scheduling architecture

A practical implementation can use:

```text
priority queues
monotonic clocks
async workers
cancellation tokens
bounded queues
state machines
watchdogs
```

rather than model inference.

## 147. Failure containment

A failed motor worker must not crash the Brain.

## 148. Process isolation

High-risk or unstable adapters should run separately from the main cognitive process.

## 149. API stability

The Brain communicates with the Cerebellum through stable action contracts so internal implementation can evolve independently.

## 150. Final architecture

```text
                         ┌─────────────────────┐
                         │      MAIN BRAIN     │
                         │  goals / reasoning  │
                         │  planning / tools   │
                         └──────────┬──────────┘
                                    │
                              Action Plan
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     CEREBELLUM      │
                         │ timing / state      │
                         │ streaming           │
                         │ cancellation        │
                         │ coordination        │
                         └───────┬─────┬───────┘
                                 │     │
                ┌────────────────┘     └────────────────┐
                ▼                                       ▼
        ┌─────────────────┐                     ┌─────────────────┐
        │ MOSHI / MOUTH   │                     │ TOOL/OS/DEVICE  │
        │ speech output   │                     │ adapters        │
        └────────┬────────┘                     └────────┬────────┘
                 │                                       │
                 ▼                                       ▼
             AUDIO OUT                              REAL WORLD
                 │                                       │
                 └────────────────┬──────────────────────┘
                                  │
                                  ▼
                         ┌─────────────────────┐
                         │ EAR / EYE FEEDBACK  │
                         │ observation/evidence│
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ CEREBELLUM / EVENT  │
                         │ RECONCILIATION      │
                         └──────────┬──────────┘
                                    │
                          meaningful deviation
                                    │
                                    ▼
                               MAIN BRAIN
```

## 151. Design principles

1. The Brain decides **what**; the Cerebellum manages **how/when to execute**.
2. Real-time loops should be deterministic whenever possible.
3. The Cerebellum must never be required to hallucinate state.
4. Execution state must be authoritative and observable.
5. User interruption must have a fast path.
6. Cancellation must propagate through the execution hierarchy.
7. High-priority events must be able to preempt lower-priority work.
8. Safe deterministic retries belong below the Brain.
9. Dangerous retries require stronger safeguards or Brain/user involvement.
10. Every meaningful action should have provenance and an execution record.
11. Permissions remain authoritative above execution.
12. The Cerebellum cannot manufacture unlimited autonomy.
13. Moshi remains the voice subsystem; the Cerebellum coordinates it.
14. Eye and Ear feedback can verify real-world effects.
15. The system must distinguish intended action from confirmed action.
16. Resource, thermal, battery, and network conditions should influence execution scheduling.
17. Low-level events stay outside the Brain context unless they matter.
18. Stable interfaces allow new tools and devices to attach without redesigning the Brain.
19. Offline operation should preserve local execution and voice even when online tools fail.
20. The Cerebellum exists to make the Cognitive OS feel **responsive, continuous, physical, and reliable** without wasting LLM compute on tasks deterministic software can do better.
