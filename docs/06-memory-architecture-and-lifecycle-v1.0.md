# Cognitive OS — Memory Architecture & Lifecycle v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Cognitive Kernel, Event Bus, Attention Cortex, Perception System

---

## 1. Purpose

The Memory System gives the Cognitive OS persistent, retrievable knowledge without forcing the active LLM context window to contain the user's entire history.

The design must solve four problems simultaneously:

1. Preserve useful history for long periods.
2. Retrieve only the information relevant to the current task.
3. Prevent context-window exhaustion and stale-context hallucination.
4. Ensure the assistant does not have to “remember” that a database exists in order to use it.

The core principle is:

> **Memory is an operating-system service, not an LLM habit.**

The LLM may request memory, but the Cognitive OS can also inject the appropriate memory automatically through a deterministic retrieval pipeline.

---

## 2. Fundamental separation

The system must distinguish:

```text
Conversation context
Working memory
Task state
Episodic memory
Semantic memory
User preferences
Procedural memory
System knowledge
Raw archive
```

These are not interchangeable.

---

## 3. Memory architecture

```text
                 EVENT BUS
                     |
                     v
              Memory Intake
                     |
          +----------+----------+
          |                     |
          v                     v
   Short-term state        Long-term candidate
          |                     |
          v                     v
    Working Memory       Memory Consolidator
                                |
              +-----------------+----------------+
              |                 |                |
              v                 v                v
        Episodic DB       Semantic DB       Preference DB
              |                 |                |
              +-----------------+----------------+
                                |
                                v
                       Vector / Keyword Index
                                |
                                v
                       Memory Retrieval API
                                |
                                v
                       Context Composer
                                |
                                v
                         Cognitive LLM
```

A separate raw archive may preserve original records according to retention policy.

---

## 4. Memory is not one database

A single vector database is useful but insufficient.

Vector search is excellent for semantic similarity, but it is not the correct representation for every memory type.

The architecture therefore uses multiple storage mechanisms behind one Memory API.

Examples:

```text
Relational/document store -> exact structured facts
Vector index              -> semantic retrieval
Graph/relationship store  -> entities and relationships
Key-value store           -> current state/preferences
Object store               -> large artifacts/raw records
```

The application should hide these implementation details behind the Memory Service.

---

## 5. Memory classes

### 5.1 Working memory

Information currently required by the active reasoning process.

Examples:

- current conversation;
- current tool result;
- current task state;
- active constraints;
- immediate observations.

Working memory is small and highly relevant.

### 5.2 Episodic memory

Historical experiences and interactions.

Examples:

- previous conversation;
- completed task;
- important event;
- previous decision;
- user-provided story.

### 5.3 Semantic memory

Generalized knowledge extracted from experiences.

Example:

```text
User prefers concise technical explanations.
```

This is different from storing every conversation where the user demonstrated that preference.

### 5.4 Preference memory

Explicit or sufficiently reliable user preferences.

Examples:

- notification preferences;
- preferred applications;
- communication style;
- recurring workflow preferences.

### 5.5 Procedural memory

How the user/system performs recurring tasks.

Example:

```text
For project reports:
collect data -> summarize -> generate chart -> export PDF
```

### 5.6 System memory

Facts about the Cognitive OS itself.

Examples:

- installed tools;
- model capabilities;
- permissions;
- hardware;
- known integrations;
- capability state.

This is critical for capability awareness and should not depend on conversational recall.

---

## 6. Raw archive vs compressed memory

The user's earlier idea of retaining old conversations in a highly compressed/vectorized form is useful, but vectors must not be the only archival representation.

Preferred structure:

```text
Original record
     |
     +--> durable archive (policy-controlled)
     |
     +--> structured metadata
     |
     +--> compressed semantic representation
     |
     +--> embeddings/indexes
     |
     +--> extracted memories
```

Why keep the original when policy permits?

Because an embedding cannot reliably reconstruct exact wording, dates, numbers, code, or evidence.

The vector is an index, not a lossless backup.

---

## 7. Memory record

A conceptual memory record contains:

```text
MemoryRecord
├── memory_id
├── type
├── content / structured_value
├── summary
├── embedding_reference
├── source_event_ids
├── source_conversation_ids
├── entities
├── relationships
├── timestamp
├── confidence
├── importance
├── relevance hints
├── sensitivity
├── provenance
├── retention_policy
├── version
└── lifecycle_state
```

The exact physical schema is implementation-specific.

---

## 8. Provenance is mandatory

A stored fact should answer:

> Where did this information come from?

For example:

```text
Fact: user prefers X
Source: conversation 2026-07-14
Evidence: explicit user statement
Confidence: high
```

This is essential for correcting outdated or hallucinated memory.

---

## 9. Memory confidence

Memory must distinguish:

```text
explicit user fact
inferred preference
model-generated hypothesis
external information
sensor observation
```

A model inference should never silently become an explicit user fact.

Suggested conceptual levels:

```text
VERIFIED
HIGH_CONFIDENCE
PROBABLE
HYPOTHESIS
UNVERIFIED
CONFLICTED
```

---

## 10. Contradictory memories

Users can change their preferences.

Example:

```text
2026-01: prefers X
2026-08: prefers Y
```

The system should not overwrite history blindly.

Instead it should maintain temporal validity:

```text
Preference X
valid_until = 2026-08

Preference Y
valid_from = 2026-08
```

If the user says “I now prefer Y,” that should supersede the old preference for future tasks while preserving the historical record.

---

## 11. Memory retrieval problem

The LLM should not need to remember:

> “I have a vector database, therefore I should search it.”

That is an architectural weakness.

Instead:

```text
User request
     |
     v
Cognitive Kernel
     |
     v
Memory Need Detector
     |
     v
Memory Retrieval Planner
     |
     v
Memory Service
     |
     v
Relevant evidence
     |
     v
Context Composer
     |
     v
LLM
```

Memory retrieval is therefore part of the OS cognition pipeline.

---

## 12. Memory Need Detector

The system should determine whether the current task requires historical/contextual information.

Signals include:

- references to previous conversations;
- known entities;
- active projects;
- user-specific preferences;
- unresolved tasks;
- temporal references;
- explicit “remember” requests;
- required facts absent from working memory;
- task dependencies.

A lightweight classifier/algorithm can generate the initial retrieval plan.

The LLM may refine the plan when ambiguity exists.

---

## 13. Automatic memory retrieval

Retrieval should occur even when the LLM does not explicitly request it when policy indicates that memory is likely relevant.

Example:

```text
User: Continue the website project.
```

The system can recognize the active project entity and automatically retrieve:

- project state;
- recent decisions;
- unresolved issues;
- relevant preferences;
- latest artifacts.

The LLM receives a compact evidence packet rather than the entire history.

---

## 14. Retrieval strategies

Memory retrieval should be hybrid.

### Semantic search

Find conceptually related information.

### Keyword/exact search

Find names, identifiers, dates, exact phrases, code symbols.

### Metadata filtering

Restrict by:

- date;
- project;
- source;
- memory type;
- confidence;
- sensitivity;
- validity.

### Relationship search

Follow entities and dependencies.

### Recency search

Find recent developments.

### Importance search

Find high-value memories even if old.

The retrieval planner combines these methods according to the task.

---

## 15. Query expansion

A user request may use different wording from the stored memory.

Example:

```text
User: “What did we decide about the assistant's ears?”
```

The retrieval system can expand this to known concepts such as:

```text
perception
Auditory Cortex
audio processing
microphone
sound decoder
```

Expansion can be generated from the entity/knowledge graph and, when necessary, a lightweight model.

---

## 16. Multi-pass retrieval

For difficult queries:

```text
Pass 1: cheap broad retrieval
      |
      v
candidate memories
      |
      v
Pass 2: reranking
      |
      v
high-value evidence
      |
      v
Pass 3: optional deep retrieval
```

This is preferable to sending the entire database to a large LLM.

---

## 17. Context Composer

The Context Composer converts retrieved evidence into a compact context package.

It should include:

- relevant facts;
- supporting evidence;
- contradictions;
- timestamps;
- source references;
- confidence;
- task relationship.

It should exclude irrelevant memories even if they are semantically similar.

---

## 18. Context budget

The assistant should reserve context space intentionally.

Example conceptual allocation:

```text
System constraints       -> protected
Current task              -> protected
Recent conversation       -> protected
Retrieved memory          -> dynamic
Tool results              -> dynamic
Optional background       -> disposable
```

Memory retrieval must never consume the entire context window.

---

## 19. Context compression

When working context becomes large, the system should compress it in layers.

```text
raw turns
   |
   v
recent summary
   |
   v
task state
   |
   v
important decisions
   |
   v
long-term memory
```

Old conversation content can leave the active context while remaining retrievable from memory/archive.

---

## 20. Conversation summarization is not deletion

A conversation may leave active context while remaining in long-term storage.

Therefore:

```text
context eviction
     !=
conversation deletion
```

This directly addresses the problem of needing old information someday.

---

## 21. Hierarchical summaries

Long conversations should use hierarchical summaries.

```text
Raw messages
   |
   +--> turn summaries
           |
           +--> topic summaries
                   |
                   +--> session summary
                           |
                           +--> project summary
```

Each summary points back to source material.

This allows the assistant to retrieve the original evidence when necessary.

---

## 22. Memory consolidation

Not every interaction deserves permanent semantic memory.

A background Memory Consolidator can periodically evaluate:

- repeated information;
- explicit user facts;
- recurring preferences;
- completed tasks;
- important decisions;
- useful procedures;
- obsolete information.

This process should be bounded by resource budgets.

---

## 23. Memory formation pipeline

```text
Event / conversation
        |
        v
Candidate extractor
        |
        v
Importance / confidence assessment
        |
        v
Deduplication
        |
        v
Conflict detection
        |
        v
Memory classification
        |
        v
Consolidation
        |
        v
Indexing
```

The LLM may assist with semantic extraction, but deterministic metadata and provenance remain authoritative.

---

## 24. User explicit memory commands

Commands such as:

```text
Remember this.
Forget this.
What do you remember about X?
Don't remember this.
```

must be treated as first-class memory operations.

They should not rely on the LLM merely deciding to store/delete a fact.

The Cognitive Kernel converts them into Memory API operations.

---

## 25. Forgetting and deletion

Memory must support selective deletion.

Deleting a memory should consider:

- derived summaries;
- embeddings;
- indexes;
- cached context;
- related inferred memories;
- backups according to retention policy.

The system should record deletion state without retaining the deleted sensitive content unnecessarily.

---

## 26. Sensitive memory

Sensitive data requires stronger policy.

Examples may include:

- credentials;
- private documents;
- financial information;
- personal communications;
- biometric information.

The Memory Service should attach sensitivity classifications and enforce access policy before retrieval.

The assistant should not treat semantic similarity as permission to retrieve sensitive information.

---

## 27. Memory access control

Every retrieval request should carry context such as:

```text
requesting component
user/task
purpose
required scope
sensitivity clearance
```

The Memory Service returns only authorized evidence.

---

## 28. Memory and hallucination prevention

Memory is one of the primary defenses against hallucination, but badly designed memory can create hallucinations too.

The LLM should receive:

```text
FACT
Source
Confidence
Timestamp
```

rather than:

```text
The assistant remembers that...
```

When evidence conflicts, the context should explicitly state the conflict.

---

## 29. Evidence hierarchy

When multiple sources disagree, the system needs a source hierarchy.

Conceptually:

```text
Current explicit user statement
        >
trusted structured system state
        >
verified external source
        >
historical user statement
        >
inferred memory
        >
model hypothesis
```

The exact ordering can vary by domain.

For example, a current system API may outrank an old conversational statement for current battery status.

---

## 30. Memory freshness

Every memory should have temporal information where relevant.

Examples:

```text
permanent fact
current state
historical fact
expiring fact
periodic preference
```

A memory about current software installation should decay in confidence if it has not been verified for a long time.

---

## 31. Revalidation

Stale memories should be revalidated when necessary.

Example:

```text
Memory:
"Tool X is installed"

Current task needs Tool X
       |
       v
system capability check
       |
       v
verified current state
```

This prevents historical memory from overriding live system state.

---

## 32. Memory graph

Important entities can be connected:

```text
User
 |
 +--> Project A
       |
       +--> Decision
       +--> Document
       +--> Task
       +--> Person
       +--> Tool
```

The graph enables relationship-based retrieval that vector similarity alone cannot reliably provide.

---

## 33. Memory deduplication

Repeated statements should not create unlimited copies.

The consolidator can identify:

- exact duplicates;
- semantic duplicates;
- repeated observations;
- superseded preferences;
- multiple sources supporting the same fact.

Supporting evidence can be merged while retaining provenance.

---

## 34. Memory importance

Importance should not be based only on how frequently something appears.

A single explicit statement may be more important than hundreds of incidental mentions.

Factors include:

- explicitness;
- user impact;
- future usefulness;
- recurrence;
- task dependency;
- sensitivity;
- reliability;
- correction history.

---

## 35. Memory decay

Not all memories should decay equally.

Examples:

```text
User's name -> very slow/no decay
Current software version -> fast decay
Old temporary task -> moderate decay
Long-term preference -> slow decay
One-off observation -> fast decay
```

Decay affects retrieval priority/confidence rather than necessarily deleting the record.

---

## 36. Memory tiers

A practical storage hierarchy is:

```text
Tier 0 — active context
Tier 1 — working/session memory
Tier 2 — hot long-term memory
Tier 3 — compressed historical memory
Tier 4 — raw archive
```

Movement between tiers is policy-driven.

---

## 37. Vector database role

The vector database is a retrieval accelerator.

It should store embeddings for items such as:

- conversation chunks;
- summaries;
- semantic memories;
- documents;
- event descriptions.

It should not be considered the authoritative source of exact facts.

---

## 38. Exact retrieval role

For exact information such as:

```text
invoice number
file path
date
version
configuration value
```

the system should prefer structured/exact stores.

The LLM should not be asked to reconstruct exact data from an embedding.

---

## 39. Memory retrieval and autonomous cognition

The system can create memory-driven tasks.

Example:

```text
Memory:
"User wanted to revisit topic X after project milestone Y."

Milestone Y completed
       |
       v
Memory trigger
       |
       v
Task/event generated
```

This is one way memory participates in proactive assistance.

Such triggers must remain policy-controlled and bounded.

---

## 40. Memory as capability awareness

The assistant should maintain a system-memory record of its capabilities.

For example:

```text
Capability: OCR
Status: available
Provider: local
Offline: yes
Permission: granted
```

Therefore the LLM does not need to remember every installed tool.

The Capability Registry can query the authoritative state.

---

## 41. Preventing “forgot to search memory” failures

This is a binding design requirement.

The system should use multiple safeguards:

### A. Automatic retrieval triggers

Certain request patterns automatically initiate retrieval.

### B. Entity resolution

Known people/projects/tools automatically activate relevant memory retrieval.

### C. Missing-evidence detection

If the LLM attempts to answer a task requiring a known fact but evidence is absent, the Kernel can request retrieval before finalizing.

### D. Tool/API enforcement

Certain operations require authoritative lookup instead of model memory.

### E. Retrieval observability

The execution trace records whether memory retrieval occurred.

This turns memory from a suggestion into infrastructure.

---

## 42. Answer verification

For high-stakes or exact queries, the system can verify the generated answer against retrieved evidence.

Example:

```text
LLM answer
   |
   v
Evidence checker
   |
   +--> supported -> deliver
   |
   +--> unsupported -> retrieve/revise
```

This should be selectively applied because universal verification is expensive.

---

## 43. Memory and offline operation

All core memory functions should work offline:

- local storage;
- vector search;
- structured retrieval;
- graph relationships;
- summarization using local models;
- user preferences;
- historical conversation retrieval.

Online services may enrich information but are not required for core memory.

---

## 44. Memory backup

A local-first assistant should support encrypted local backups.

Possible destinations:

- local secondary disk;
- user-selected external drive;
- user-controlled NAS.

Cloud backup must be opt-in and clearly separated from the default offline architecture.

---

## 45. Memory integrity

Memory records should be protected against corruption.

Useful mechanisms include:

- checksums;
- transactional writes;
- versioning;
- append-only event records for critical state;
- periodic integrity checks;
- backup snapshots.

---

## 46. Memory performance

Retrieval should be fast enough that memory feels like part of cognition rather than an external application.

The system should use:

- cached hot memories;
- metadata indexes;
- vector indexes;
- entity indexes;
- query planning;
- asynchronous prefetching when justified.

---

## 47. Speculative prefetching

The proactive cognition system may prefetch likely-needed memories.

Example:

```text
User opens Project A
       |
       v
prefetch recent Project A state
```

But speculative retrieval must remain bounded to avoid wasting resources and exposing unnecessary sensitive information.

---

## 48. Memory lifecycle

```text
OBSERVED
   |
   v
CANDIDATE
   |
   v
VALIDATED
   |
   v
CONSOLIDATED
   |
   v
INDEXED
   |
   v
RETRIEVED
   |
   v
UPDATED / SUPERSEDED
   |
   v
ARCHIVED / DELETED
```

Not every observation must pass through every state.

---

## 49. Memory garbage collection

Garbage collection can remove:

- expired temporary state;
- redundant intermediate summaries;
- orphaned embeddings;
- obsolete caches;
- invalidated derived records.

It must not accidentally delete authoritative history merely because it is old.

---

## 50. Memory observability

The system should expose diagnostic information such as:

```text
Memory retrieval triggered: yes
Query type: project-context
Sources searched: semantic + graph + exact
Candidates: 47
Selected: 8
Conflicts: 1
Oldest selected memory: 2026-02-11
```

This makes memory failures debuggable.

---

## 51. Testing strategy

### Retrieval tests

- exact fact retrieval;
- semantic retrieval;
- temporal retrieval;
- project retrieval;
- contradictory memories;
- stale memory;
- sensitive memory access.

### Context tests

- long conversation;
- context overflow;
- summary degradation;
- retrieval after old context eviction.

### Lifecycle tests

- remember;
- forget;
- update preference;
- supersede fact;
- archive;
- restore from backup.

### Hallucination tests

- missing memory;
- conflicting evidence;
- stale state;
- unsupported answer.

---

## 52. Acceptance criteria

The Memory System is implementation-ready when it demonstrates:

- old conversations can leave active context without being permanently lost;
- semantic vectors are used as indexes rather than authoritative truth;
- exact facts remain exactly retrievable;
- memory retrieval can occur automatically;
- the LLM does not need to remember the existence of the memory database;
- provenance is preserved;
- contradictory memories are represented explicitly;
- stale memories can be revalidated;
- user memory commands are first-class operations;
- selective forgetting is supported;
- sensitive memory access is policy-controlled;
- memory works offline;
- context is assembled from relevant evidence only;
- long conversations can be compressed hierarchically;
- memory retrieval is observable and debuggable;
- autonomous memory-driven triggers are bounded;
- the system can distinguish fact, inference, hypothesis, and historical state.

---

## 53. Binding architectural decisions

1. **Memory is an OS service, not an LLM behavior.**
2. **Context eviction is not memory deletion.**
3. **Vector embeddings are indexes, not authoritative archives.**
4. **Exact information is stored in exact-retrieval systems.**
5. **Every important memory has provenance.**
6. **Current authoritative state outranks stale conversational memory.**
7. **Contradictions are preserved rather than silently overwritten.**
8. **Automatic retrieval prevents “forgot to search memory” failures.**
9. **Long-term memory is layered rather than one giant context.**
10. **Sensitive memory is permission-controlled.**
11. **Memory operates fully offline.**
12. **Historical data remains recoverable according to retention policy.**

---

## 54. Summary

The Cognitive OS does not need an LLM with an enormous context window to “remember everything.” It needs a well-designed external memory architecture that continuously maintains, indexes, validates, retrieves, and updates knowledge.

The LLM receives a carefully constructed evidence set for the current task. Old conversations can therefore leave the active context while remaining searchable years later. Structured facts remain exact, semantic memories remain searchable, relationships remain navigable, and original evidence can be recovered when needed.

Most importantly, memory retrieval is **architectural infrastructure**. The assistant does not have to remember to use its memory; the Cognitive Kernel and Memory Service make relevant retrieval part of the normal execution path.
