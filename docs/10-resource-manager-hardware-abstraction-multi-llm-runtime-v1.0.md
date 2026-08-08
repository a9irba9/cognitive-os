# Cognitive OS — Resource Manager, Hardware Abstraction & Multi-LLM Runtime v1.0

**Status:** Detailed subsystem specification  
**Target reference hardware:** Intel Core i9-14900KF, 32 GB RAM, NVIDIA RTX 4070 Ti  
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`  
**Depends on:** Cognitive Kernel, Capability Registry, Policy Engine, Goal Manager, Event Bus

---

## 1. Purpose

This subsystem controls how the Cognitive OS shares finite hardware resources among the brain, Moshi, perception, memory, tools, and multiple local LLMs.

The key requirement is not simply to make every model run simultaneously. It is to make the **whole assistant responsive and stable while concurrency is useful**.

```text
CPU / RAM / GPU / VRAM / storage / power
                  |
                  v
           Resource Manager
                  |
       +----------+----------+
       |          |          |
       v          v          v
   Scheduler   Memory    Health Monitor
       |
       v
Cognitive workloads
```

---

## 2. Target machine

The initial design assumes:

```text
CPU: Intel Core i9-14900KF
RAM: 32 GB
GPU: NVIDIA RTX 4070 Ti
VRAM: typically 12 GB for the reference 4070 Ti
```

The architecture must query the actual machine at runtime rather than hard-code these values.

A future machine with different RAM/VRAM should use the same architecture with different resource profiles.

---

## 3. Critical hardware reality

The system must distinguish **RAM capacity** from **VRAM capacity**.

Multiple LLMs can be stored in system RAM while only some layers or models are actively resident on the GPU.

Therefore:

```text
Model installed
    !=
Model loaded in RAM
    !=
Model resident in VRAM
    !=
Model actively generating
```

This distinction is fundamental to realistic resource planning.

---

## 4. Resource classes

The Resource Manager tracks at least:

```text
CPU cores / utilization
system RAM
GPU utilization
GPU VRAM
storage I/O
network availability
process count
thermal state where available
power state where available
```

The first four are especially important for local inference.

---

## 5. Hardware abstraction layer

The Cognitive OS should not make the Cognitive Kernel depend directly on NVIDIA APIs or operating-system-specific resource calls.

Instead:

```text
Cognitive Kernel
      |
      v
Resource API
      |
      v
Hardware Abstraction Layer
      |
 +----+----+
 |         |
Windows/Linux/...   NVIDIA/CPU backend
```

This allows the architecture to evolve independently from hardware vendors.

---

## 6. Resource profile

At startup, the Hardware Abstraction Layer creates a resource profile:

```text
CPU profile
RAM profile
GPU profile
VRAM profile
storage profile
accelerator profile
```

It also records capabilities such as supported inference backends.

---

## 7. Workload classes

Workloads should be classified so the scheduler understands their behavior.

### Interactive

- voice response;
- wake-word/voice interaction;
- immediate user queries;
- low-latency perception.

### Cognitive

- reasoning;
- planning;
- tool selection;
- complex analysis.

### Perceptual

- ASR;
- OCR;
- vision analysis;
- audio classification.

### Background

- embedding generation;
- indexing;
- memory consolidation;
- cache preparation.

### Maintenance

- model loading;
- skill testing;
- backups;
- diagnostics.

Interactive work has the highest latency sensitivity.

---

## 8. Resource priority

A conceptual priority order is:

```text
Critical safety / emergency
        |
Interactive voice I/O
        |
Active user task
        |
Required perception
        |
Agentic background planning
        |
Memory/indexing
        |
Maintenance
```

This is not an absolute static priority. The Goal Manager and Attention Cortex can raise or lower workload priority according to context.

---

## 9. Latency budgets

Every interactive workload should have a target latency budget.

For example:

```text
voice input processing -> low latency
first response token/audio -> low latency
normal dialogue -> moderate latency
complex reasoning -> higher latency acceptable
background indexing -> latency insensitive
```

The exact numerical targets should be measured on the actual system rather than guessed during architecture design.

---

## 10. CPU scheduling

The i9-14900KF contains heterogeneous performance and efficiency cores.

The runtime should discover the actual topology and allow workload affinity where useful.

Potential strategy:

```text
P-core preference:
interactive / latency-sensitive workloads

E-core preference:
background / indexing / maintenance
```

This should remain a scheduling preference rather than a rigid assignment because real workloads vary.

---

## 11. CPU oversubscription

Running many inference workers with unrestricted CPU thread counts can make the assistant slower, not faster.

Each provider should declare an approximate CPU demand.

The Resource Manager can then prevent:

```text
small LLM: 100% CPU
medium LLM: 100% CPU
OCR: 100% CPU
ASR: 100% CPU
indexer: 100% CPU
```

from simultaneously starving the machine.

---

## 12. RAM budgeting

32 GB RAM must be treated as a shared pool.

It is consumed by:

- operating system;
- applications;
- model weights;
- inference buffers;
- KV caches;
- perception models;
- vector database/index;
- filesystem cache;
- tool processes.

Therefore the full 32 GB must never be allocated to models.

A safety reserve should remain available for the OS and unexpected workload spikes.

---

## 13. VRAM budgeting

The RTX 4070 Ti's VRAM is a critical shared resource.

The scheduler must track:

```text
currently allocated VRAM
reserved VRAM
free VRAM
model weights
KV cache
CUDA/runtime overhead
perception models
```

A model should not be loaded simply because its weights appear to fit; runtime overhead and concurrent workloads must also fit.

---

## 14. Model residency states

Each local model can have states:

```text
INSTALLED
COLD
RAM_RESIDENT
VRAM_RESIDENT
ACTIVE
SUSPENDING
SUSPENDED
UNLOADING
FAILED
```

This enables fast response without requiring every model to occupy VRAM permanently.

---

## 15. Hot model vs cold model

A model used frequently can remain warm.

A rarely used model can be unloaded or moved out of VRAM.

Example:

```text
Small LLM -> warm
Medium LLM -> warm/available
Large LLM -> cold until needed
```

This is likely more realistic on a 12 GB VRAM system than keeping three substantial models fully GPU-resident simultaneously.

---

## 16. Important correction to “all models work at a time”

The architecture supports **concurrent availability and concurrent execution**, but it must not assume that all three LLMs can simultaneously run at full GPU speed.

A more accurate design is:

```text
All providers available to the OS
        |
        +--> some active on GPU
        +--> some active on CPU/RAM
        +--> some warm
        +--> some cold
```

The scheduler decides the actual execution state.

This preserves the user's desired multi-LLM architecture without making an unrealistic VRAM assumption.

---

## 17. LLM tier architecture

### Small model

Primary functions:

- lightweight dialogue;
- semantic routing support;
- simple tool interactions;
- short response generation;
- TTS text preparation;
- low-complexity reasoning.

### Medium model

Primary functions:

- moderate reasoning;
- multi-step local planning;
- ordinary coding tasks;
- tool orchestration;
- synthesis.

### Large model

Primary functions:

- difficult reasoning;
- complex coding/design;
- deep planning;
- difficult synthesis;
- tasks where verification indicates the smaller tiers are insufficient.

The registry, not individual applications, determines actual provider selection.

---

## 18. Complexity routing

Complexity must not be estimated from message length.

The routing layer should use structured signals:

```text
task type
reasoning depth
ambiguity
planning depth
tool count
verification requirements
domain difficulty
consequence of error
context dependency
```

A small routing model or deterministic feature extractor can estimate these signals.

The selected model can then be escalated if its result is inadequate.

---

## 19. Two-stage routing

A practical design is:

```text
Input
  |
  v
Fast intent/task analyzer
  |
  v
Candidate tier
  |
  v
Execute
  |
  v
Verify
  |
  +--> sufficient -> finish
  |
  +--> insufficient -> escalate
```

This avoids sending every request through the largest model.

---

## 20. Confidence is not truth

A model's self-reported confidence should not be treated as proof.

Escalation can also be triggered by deterministic signals:

- failed schema validation;
- failed tool execution;
- contradictory evidence;
- failed calculation verification;
- incomplete plan;
- missing required capability.

---

## 21. Large-model activation

The large model should be activated when:

```text
complexity high
OR
small/medium result fails verification
OR
user requests deep reasoning
OR
high-value task requires stronger reasoning
OR
planner detects difficult dependency structure
```

It should be possible to avoid activating the large model for routine interaction.

---

## 22. Online LLM integration

An online provider such as Groq is represented as another provider in the Capability Registry.

It may be selected when:

- online access is available;
- policy permits network use;
- local capability is insufficient;
- current information requires an external resource;
- user explicitly requests online assistance.

It is not a required dependency for the local brain.

---

## 23. Online model as escalation/resource provider

Conceptually:

```text
Local small
   |
   v
Local medium
   |
   v
Local large
   |
   +--> online provider when permitted/needed
```

The exact order can vary by task. For example, a current web research task may require an online search tool before an online LLM.

---

## 24. Moshi runtime

Moshi is treated as a specialized speech workload.

It can run concurrently with the cognitive pipeline where resources allow.

```text
Microphone
   |
   v
Moshi / speech pipeline
   |
   v
Audio interaction

Cognitive brain runs separately.
```

The speech subsystem should not block the reasoning subsystem unnecessarily.

---

## 25. Moshi and text generation

The lightweight LLM can prepare concise semantic response content for speech, while Moshi handles speech interaction.

This allows:

```text
complex reasoning -> medium/large model
response wording -> small model
speech -> Moshi
```

The large model does not need to generate every conversational sentence.

---

## 26. Perception workloads

Vision and auditory processing compete for resources with LLMs.

The scheduler should therefore classify perception workloads as:

```text
continuous low-cost
periodic
on-demand
high-priority event-driven
```

For example, continuous audio feature extraction may be cheap while full vision analysis is expensive.

---

## 27. Event-driven perception

Expensive perception should not necessarily run at maximum resolution continuously.

Example:

```text
camera frame
   |
   v
cheap motion/object detector
   |
   +--> nothing relevant -> discard
   |
   +--> relevant -> detailed vision model
```

This reduces compute without losing important events.

---

## 28. Attention-aware resource allocation

The Attention Cortex can raise resource priority.

Example:

```text
important email detected
        |
        v
attention priority increases
        |
        v
OCR/email analysis gets resources
        |
        v
user notification
```

A background indexing job can be paused to make room.

---

## 29. Memory workloads

Memory operations should have separate priorities:

```text
interactive retrieval -> high
active task indexing -> medium/high
background consolidation -> low
historical re-embedding -> very low
```

This prevents memory maintenance from interfering with conversation.

---

## 30. Vector database resource use

The vector database should be treated as a persistent service, but its indexing work can be scheduled in the background.

Queries needed for active reasoning receive priority over bulk re-indexing.

---

## 31. KV cache management

LLM inference may consume substantial memory through KV caches.

The runtime should track:

```text
context length
KV cache size
number of concurrent sessions
cache reuse
model quantization
```

Long contexts should not be allowed to consume all available RAM/VRAM.

---

## 32. Context-aware memory budgeting

Instead of simply limiting total context length, the runtime should budget context by usefulness.

```text
current task
   |
   +--> essential context
   +--> relevant memories
   +--> tool results
   +--> recent conversation
   +--> optional background context
```

The Memory system determines what is retrieved; the Resource Manager ensures the resulting context fits the available compute budget.

---

## 33. Model quantization

Quantized local models can reduce memory usage and increase feasibility on consumer hardware.

Possible formats include modern low-bit weight representations supported by the selected inference runtime.

The architecture should treat quantization as a provider property rather than hard-code one format.

Quality must be measured after quantization.

---

## 34. CPU/GPU split

A provider may use:

```text
CPU only
GPU only
CPU + GPU offload
```

The Resource Manager chooses according to:

- available VRAM;
- latency;
- CPU load;
- model size;
- concurrent workloads.

---

## 35. Memory pressure states

The Resource Manager should expose states such as:

```text
NORMAL
PRESSURED
HIGH_PRESSURE
CRITICAL
```

Example behavior:

```text
PRESSURED -> reduce background tasks
HIGH_PRESSURE -> unload cold providers
CRITICAL -> preserve interactive services only
```

---

## 36. Graceful degradation

If resources become constrained:

```text
Large reasoning
    |
    v
pause/background

Perception detail
    |
    v
reduce resolution/rate

Memory indexing
    |
    v
pause
```

The basic brain and speech interface should remain operational as long as possible.

---

## 37. Worst-case power loss

A power cut is different from ordinary resource pressure.

The OS should periodically persist:

- active goals;
- task state;
- memory writes;
- important event state;
- provider configuration;
- pending actions.

After restart, consequential actions require revalidation.

---

## 38. Watchdog

Each major provider should have a health watchdog.

```text
provider heartbeat
       |
       v
watchdog
       |
       +--> healthy
       +--> stalled -> restart provider
       +--> repeated failure -> quarantine
```

The Cognitive Kernel should not hang because one model process froze.

---

## 39. Process isolation

Each major model/runtime should ideally run in an independently controllable process or worker boundary.

Benefits:

- crash isolation;
- resource accounting;
- restartability;
- hot unloading;
- provider replacement.

---

## 40. Inference queue

Inference requests should enter a scheduler queue.

```text
Request
 |
 v
priority queue
 |
 v
resource feasibility
 |
 v
provider selection
 |
 v
execution
```

Urgent interactive work can jump ahead of background inference.

---

## 41. Fairness

Priority alone can starve low-priority work.

The scheduler should use aging or bounded fairness.

For example:

```text
background task waits too long
       |
       v
priority gradually increases
```

Emergency work still retains preemption authority.

---

## 42. Resource reservations

Critical components may reserve a minimum resource budget.

Example:

```text
speech subsystem -> reserved CPU/RAM budget
Cognitive Kernel -> reserved RAM
perception -> minimum processing budget
```

This prevents a large model from consuming everything.

---

## 43. Admission control

Before starting a new heavy task, the Resource Manager asks:

```text
Can this workload fit without violating reserved resources?
```

If not:

```text
queue
reduce quality
unload provider
pause background work
or reject/defer
```

---

## 44. Thermal and power awareness

If telemetry is available, sustained workloads can be adjusted based on:

- GPU temperature;
- CPU temperature;
- throttling;
- power state.

This avoids designing for a short benchmark rather than stable long-running behavior.

---

## 45. Storage management

Models can consume significant disk space.

The Resource Manager should track:

- model storage;
- temporary files;
- vector index;
- logs;
- caches;
- skill packages.

Temporary artifacts should have retention policies.

---

## 46. Network resource state

Although the brain is offline-capable, network availability is another resource state.

```text
ONLINE
LIMITED
OFFLINE
BLOCKED_BY_POLICY
```

Online capability resolution must distinguish technical unavailability from policy denial.

---

## 47. Concurrent multi-LLM scenario

A realistic workload might look like:

```text
Moshi
  -> active speech

Small LLM
  -> response preparation / lightweight cognition

Medium LLM
  -> current moderate task

Large LLM
  -> loaded but cold

OCR
  -> periodic

ASR / audio analysis
  -> continuous lightweight processing

Memory
  -> active retrieval

Background indexing
  -> paused
```

This is more sustainable than forcing every model to generate simultaneously.

---

## 48. Parallel reasoning

Some tasks can be parallelized.

Example:

```text
Large LLM -> architecture reasoning
Medium LLM -> independent verification
Deterministic checker -> factual/structural validation
```

The Goal Manager can combine results.

Parallel execution is used only when the expected benefit exceeds resource cost.

---

## 49. Speculative work

The assistant can perform low-cost speculative preparation when likely to help.

Example:

```text
User asks about project architecture
        |
        v
Small model predicts likely next information
        |
        v
local memory retrieval
```

Heavy speculative large-model reasoning should generally be avoided unless value is high.

---

## 50. Cancellation

Long-running inference must be cancellable.

If the user changes the subject:

```text
old task -> cancellation request
```

The runtime should stop or deprioritize obsolete work and release resources.

This is especially important for large-model generation.

---

## 51. Cooperative cancellation

Tools and model workers should periodically check cancellation state.

A provider that cannot be immediately interrupted should at least be prevented from starting additional work after cancellation.

---

## 52. Resource-aware model loading

Loading a model should be a scheduled operation.

```text
Need large model
    |
    v
estimate VRAM/RAM
    |
    v
can fit?
  /   \
 yes   no
 |      |
 v      v
load   free resources / fallback / wait
```

The OS should never discover memory infeasibility only after destabilizing the machine.

---

## 53. Model unloading policy

A model can be unloaded when:

- idle for a configured period;
- resource pressure is high;
- another critical provider needs VRAM;
- the model is unhealthy;
- the user requests a low-resource mode.

Frequently used lightweight providers may remain warm.

---

## 54. Warm-start optimization

Startup time matters.

The system can maintain a preferred warm set:

```text
small LLM
speech engine
ASR
critical perception
```

Large or rarely used models can remain cold.

---

## 55. Context/session isolation

Multiple concurrent conversations or tasks must not accidentally share KV cache or private context.

Each session requires an explicit identity and context boundary.

---

## 56. Resource telemetry

The Resource Manager should expose metrics such as:

```text
CPU utilization
RAM usage
VRAM usage
GPU utilization
queue depth
provider latency
model load time
cache hit rate
thermal state
```

Metrics enable real optimization instead of guessing.

---

## 57. Adaptive scheduling

The scheduler should learn measured performance.

Example:

```text
Provider A:
fast but low quality

Provider B:
slower but high quality
```

The registry can update provider performance profiles.

Hard policy constraints still override learned preferences.

---

## 58. Failure isolation

If the large model crashes:

```text
large model -> restart/quarantine
small model -> continue
Moshi -> continue
```

The entire assistant should not crash because one provider failed.

---

## 59. Brain continuity

The minimum survivable cognitive stack should be:

```text
Cognitive Kernel
+ Small local LLM or deterministic reasoning
+ Memory access
+ Moshi/speech path
+ basic perception/input
```

Heavy models and online resources are enhancement layers, not single points of failure.

---

## 60. Low-resource mode

The system should support a deliberate low-resource mode:

```text
small model only
minimal perception
pause background tasks
limited memory indexing
no large-model activation
```

This is useful during battery/thermal/resource constraints and during degraded operation.

---

## 61. Maximum-performance mode

A performance mode may permit:

```text
multiple local models active
parallel verification
higher perception frequency
larger context budgets
background preparation
```

The Resource Manager must still enforce hard resource limits.

---

## 62. User transparency

The assistant should be able to report:

```text
Large model currently unavailable because GPU memory is occupied.
I can continue with the medium model or wait.
```

This is preferable to silently pretending the same capability is available.

---

## 63. Resource-aware proactive cognition

The Goal Manager's proactive work should be filtered through resource state.

Example:

```text
Potentially useful background research
        |
        v
GPU currently saturated
        |
        v
Defer research
```

Proactivity is therefore subordinate to system stability.

---

## 64. Resource-aware attention

Attention priorities can influence scheduling.

A critical event can reclaim resources from:

- indexing;
- speculative work;
- dormant model inference;
- low-priority perception.

This allows the assistant to react quickly to important events.

---

## 65. Testing strategy

### Hardware tests

- CPU saturation;
- RAM pressure;
- VRAM pressure;
- GPU contention;
- thermal throttling;
- storage pressure.

### Multi-model tests

- small + medium;
- small + large;
- medium + large;
- all three providers;
- Moshi + LLM;
- perception + LLM;
- background indexing + active conversation.

### Failure tests

- provider crash;
- model load failure;
- GPU out-of-memory;
- worker deadlock;
- power loss;
- network loss.

### Quality tests

- routing accuracy;
- escalation rate;
- latency;
- memory use;
- user-perceived responsiveness.

---

## 66. Acceptance criteria

The Resource Manager is implementation-ready when it can:

- discover the actual hardware configuration;
- expose hardware through an abstraction layer;
- track CPU/RAM/GPU/VRAM state;
- schedule multiple workload classes;
- reserve resources for critical services;
- keep frequently used lightweight services warm;
- load heavy models on demand;
- unload models under pressure;
- avoid assuming all LLMs fit simultaneously in VRAM;
- route workloads according to task complexity rather than text length;
- support escalation and de-escalation;
- run Moshi independently from the reasoning brain;
- schedule perception and memory workloads;
- cancel obsolete work;
- isolate provider failures;
- survive provider crashes;
- support low-resource and high-performance modes;
- persist essential task state for recovery;
- expose telemetry for optimization.

---

## 67. Binding architectural decisions

1. **Hardware capabilities are discovered at runtime.**
2. **RAM and VRAM are treated as different resources.**
3. **Installed, RAM-resident, VRAM-resident, and active model states are distinct.**
4. **The architecture supports concurrent providers but does not assume all models can run at full GPU speed simultaneously.**
5. **Interactive speech and cognition receive strong latency priority.**
6. **Background work yields to active tasks.**
7. **Resource reservations protect critical services.**
8. **Large models are loaded on demand when practical.**
9. **Routing is based on task characteristics, verification, and capability—not text length.**
10. **Moshi is independently schedulable from the cognitive LLMs.**
11. **Perception and memory workloads are resource-managed like model inference.**
12. **Provider processes should be independently restartable where practical.**
13. **Resource pressure triggers graceful degradation before system instability.**
14. **All heavy autonomous work is cancellable or bounded.**
15. **The Cognitive OS must retain a minimal local cognitive stack during degraded operation.**

---

## 68. Summary

The Resource Manager turns the proposed multi-LLM design into a realistic runtime architecture for consumer hardware.

The goal is not to keep every model fully loaded and generating forever. The goal is to make every capability **available when needed**, while keeping the most important services responsive.

On the reference machine, the most practical design is likely:

```text
                COGNITIVE OS
                     |
        +------------+------------+
        |                         |
   always/usually warm        on-demand
        |                         |
   Moshi + small LLM       medium + large LLM
        |                         |
        +------------+------------+
                     |
              Resource Manager
                     |
        +------------+------------+
        |            |            |
       CPU          RAM         GPU/VRAM
```

The architecture therefore preserves the user's desired **small + medium + large + online escalation + Moshi + perception + memory** design while acknowledging the physical limits of a 32 GB / 12 GB-VRAM class machine.

The strongest optimization is not simply buying more compute. It is **scheduling the right computation at the right time, keeping lightweight services warm, loading expensive models only when their reasoning value justifies the cost, and aggressively preventing unnecessary background work from competing with the user's active interaction.**
