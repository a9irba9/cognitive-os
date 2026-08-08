# Cognitive OS — Memory, Context Management & Anti-Hallucination Architecture v1.0

**Status:** Detailed subsystem specification  
**Purpose:** Define how the assistant remembers information without keeping everything in the active LLM context, retrieves information reliably, preserves old conversations, controls context growth, and reduces hallucination.

---

## 1. Core problem

An LLM's context window is a working area, not the assistant's entire memory.

Therefore the architecture must separate:

```text
Permanent knowledge
      |
      v
Long-term memory
      |
      v
Retrieval / indexing
      |
      v
Context assembly
      |
      v
LLM working context
```

The LLM should never be treated as the database.

---

## 2. The key correction to ordinary RAG

A conventional RAG design asks:

> "Which documents are semantically similar to this query?"

The Cognitive OS needs something stronger:

> "What kinds of memory might be required to answer this task, where could that memory live, and what evidence is needed before the brain acts?"

This is **memory-directed retrieval**.

---

## 3. Memory is not one database

The memory subsystem should contain multiple stores:

```text
                    MEMORY SYSTEM
                         |
       +-----------------+------------------+
       |                 |                  |
   Episodic          Semantic          Procedural
       |                 |                  |
       +-----------------+------------------+
                         |
                 Working / active state
                         |
                 Raw archive / evidence
```

Different memories have different lifetimes and retrieval behavior.

---

## 4. Working memory

Working memory contains what the brain currently needs.

It includes:

- current conversation;
- active goal;
- current task state;
- current observations;
- recent decisions;
- retrieved memories;
- tool results;
- constraints;
- unresolved questions.

Working memory is deliberately small.

---

## 5. Episodic memory

Episodic memory stores events and experiences.

Examples:

- previous conversation episodes;
- completed tasks;
- important interactions;
- decisions;
- project milestones;
- user-confirmed events.

Each episode should retain temporal metadata and provenance.

---

## 6. Semantic memory

Semantic memory stores generalized facts extracted from experiences.

Examples:

```text
User prefers X.
Project uses Y.
This component depends on Z.
The assistant previously established rule A.
```

Semantic memory should not blindly absorb every statement. Consolidation must distinguish reliable facts from temporary conversation claims.

---

## 7. Procedural memory

Procedural memory stores learned ways of doing things.

Examples:

```text
How to perform a user's preferred workflow.
How a particular project is structured.
Which sequence of tools normally solves a task.
```

Procedural memory is especially useful for personalization and repeated workflows.

---

## 8. Archive memory

Old conversations should **not simply be deleted because they are no longer active**.

The architecture keeps an archival representation containing:

- original conversation or durable local record;
- compressed episode summary;
- extracted facts;
- embeddings/index entries;
- timestamps;
- project/task associations;
- provenance.

The original evidence can remain available when required by policy and storage settings.

---

## 9. Vector database is not the memory itself

A vector database is an index.

It should point to memory records rather than become the sole source of truth.

```text
Memory record
   |
   +--> metadata index
   +--> lexical index
   +--> vector index
   +--> relationship index
   +--> original evidence
```

This prevents a bad embedding from making information effectively unreachable.

---

## 10. Multi-index retrieval

Retrieval should combine:

```text
semantic similarity
+
keyword / lexical search
+
metadata filters
+
temporal search
+
entity relationships
+
project/task associations
+
importance
+
recency where appropriate
```

This is substantially safer than vector similarity alone.

---

## 11. Memory addresses

Every durable memory should have a stable internal identity.

Conceptually:

```text
memory_id
source_id
episode_id
project_id
entity_ids
created_at
observed_at
valid_from
valid_until
importance
confidence
provenance
```

The LLM can therefore refer to memory without needing the entire content loaded at all times.

---

## 12. Memory catalogue

A compact catalogue should tell the brain what exists.

Example:

```text
Project Alpha
 ├── architecture decisions
 ├── implementation history
 ├── unresolved issues
 └── previous experiments

Personal preferences
 ├── communication
 ├── software workflow
 └── recurring tasks
```

The catalogue is cheaper to load than the full memories.

---

## 13. The "remember where to look" mechanism

This directly addresses the problem:

> What if the LLM forgets that relevant data exists in the database?

The solution is **memory reflexes**, not trusting the LLM to remember every retrieval rule.

The Cognitive Kernel automatically evaluates every meaningful task against retrieval triggers.

```text
User request
   |
   v
Task classifier
   |
   v
Memory applicability check
   |
   +--> no likely memory needed
   |
   +--> memory likely needed
             |
             v
        retrieval planner
```

The LLM does not have to spontaneously remember the existence of the memory system.

---

## 14. Retrieval triggers

The system can trigger memory retrieval from signals such as:

- entity mention;
- project mention;
- prior task continuation;
- "again" / "previously" semantics;
- known user preference dependency;
- unresolved goal;
- reference to an earlier event;
- missing information required for an action;
- contradiction with stored facts;
- temporal reference;
- procedural workflow match.

These are deterministic or specialized components where possible.

---

## 15. Memory-aware task representation

Before the main LLM reasons, the Cognitive Kernel can produce:

```text
Task:
answer user's request

Known entities:
Project X

Potential memory domains:
project architecture
previous decisions
user preferences

Required evidence:
latest architecture decision
```

This guides retrieval.

---

## 16. Retrieval planner

The Retrieval Planner determines what to search.

Example:

```text
Query: "Continue the architecture we designed yesterday."

Planner:
- conversation episode
- project architecture
- recent decisions
- unresolved items
- latest version
```

The planner can execute multiple retrieval strategies in parallel.

---

## 17. Retrieval is iterative

A single search is not always enough.

```text
initial retrieval
      |
      v
LLM / verifier sees evidence
      |
      v
missing evidence identified
      |
      v
secondary retrieval
      |
      v
final context
```

The brain can therefore ask the memory system for more evidence without loading everything initially.

---

## 18. Evidence-first reasoning

For factual tasks, the brain should prefer:

```text
source evidence
   ↓
retrieved memory
   ↓
reasoning
   ↓
answer
```

rather than:

```text
LLM prior knowledge
   ↓
confident answer
```

The latter is a major source of hallucination.

---

## 19. Source hierarchy

The system should rank evidence sources according to task type.

A general hierarchy can be:

```text
user-confirmed fact
>
trusted local source
>
current tool result
>
recent verified memory
>
older memory
>
model prior knowledge
```

The exact ordering is policy-dependent.

---

## 20. Provenance-aware memory

Every memory should answer:

```text
Where did this come from?
When was it observed?
Who/what asserted it?
Was it verified?
Can it expire?
```

Without provenance, long-term memory becomes a hallucination amplifier.

---

## 21. Fact states

Memory records should have explicit states:

```text
OBSERVED
USER_CONFIRMED
INFERRED
MODEL_GENERATED
CONFLICTED
EXPIRED
RETRACTED
```

The LLM should not treat all states as equivalent facts.

---

## 22. Contradiction detection

Suppose memory contains:

```text
User prefers dark mode.
```

Later the user says:

```text
I want light mode now.
```

The system should not simply overwrite history.

Instead:

```text
old preference -> historical
new preference -> current
```

Temporal validity handles this naturally.

---

## 23. Memory versioning

Important memories should be versioned.

```text
Preference v1
Preference v2
Preference v3
```

The current valid version is selected for current tasks while historical versions remain available.

---

## 24. Context is a compiled artifact

The LLM prompt/context should be treated as a generated view of memory, not the memory itself.

```text
Memory stores
      |
      v
Retrieval
      |
      v
Evidence ranking
      |
      v
Context compiler
      |
      v
LLM context
```

This is a critical architectural boundary.

---

## 25. Context compiler

The Context Compiler assembles:

```text
system identity/rules
+
active goal
+
current user input
+
relevant observations
+
relevant memories
+
verified tool results
+
constraints
+
uncertainties
```

Irrelevant memories stay outside the context.

---

## 26. Context budgeting

Every context item receives a cost estimate.

The compiler maintains a budget for:

- tokens;
- latency;
- model capacity;
- importance.

High-value evidence gets priority over verbose historical material.

---

## 27. Context compression

When an active conversation grows, the system should not simply delete old messages.

Instead:

```text
raw conversation
      |
      +--> active recent messages
      |
      +--> episode summary
      |
      +--> extracted facts
      |
      +--> unresolved questions
      |
      +--> decisions
      |
      +--> archived evidence
```

The active context can shrink while the underlying information remains retrievable.

---

## 28. Hierarchical summarization

Long conversations can be compressed recursively:

```text
messages
  -> turns
  -> topic segments
  -> episodes
  -> project history
```

Each layer preserves links to the lower layer.

This means the assistant can drill back down when a summary is insufficient.

---

## 29. Lossy vs lossless compression

Two forms should be distinguished.

### Lossless preservation
Original local evidence remains available.

### Lossy active summary
A compact representation is used for normal reasoning.

Never confuse the summary with the original evidence.

---

## 30. Retrieval fallback chain

If vector retrieval fails, the system should not give up.

```text
vector search
   ↓
lexical search
   ↓
metadata search
   ↓
entity/relationship search
   ↓
temporal search
   ↓
archive scan
```

The exact implementation can optimize this later.

---

## 31. Query expansion

The Retrieval Planner can expand a query with known entities, aliases, project IDs, and temporal references.

Example:

```text
"that camera thing"
```

can potentially become:

```text
camera architecture
laptop camera bridge
perception runtime
```

Only when supported by known context.

---

## 32. Entity resolution

Names and references should map to stable entities where possible.

Example:

```text
"the laptop"
"my camera laptop"
"the camera machine"
```

may refer to the same registered device.

Entity resolution reduces retrieval misses.

---

## 33. Temporal retrieval

Questions such as:

```text
"What did we decide last week?"
```

require temporal retrieval, not merely semantic similarity.

The planner should translate relative time into explicit ranges before querying memory.

---

## 34. Project-scoped memory

Projects should have namespaces.

```text
Memory
├── global
├── project:cognitive-os
├── project:X
└── task:Y
```

This prevents unrelated memories from contaminating reasoning.

---

## 35. Session isolation

Temporary task information should not automatically become permanent personal memory.

For example:

```text
temporary research result
```

does not automatically become:

```text
user preference
```

Consolidation requires classification.

---

## 36. Memory consolidation

After an episode ends, a background process can extract:

- durable facts;
- decisions;
- preferences;
- procedures;
- unresolved goals;
- useful references.

It can also discard low-value transient state from active working memory while preserving archival evidence.

---

## 37. Importance scoring

Memory importance should be multi-factor rather than purely recency-based.

Potential signals:

```text
user explicitly said remember
future utility
frequency of reuse
project importance
emotional/interaction significance where appropriate
explicit decision
dependency count
```

No single score should automatically determine permanent retention.

---

## 38. Forgetting policy

The system should distinguish:

```text
remove from working memory
remove from retrieval priority
archive
delete
```

These are four different operations.

The default for old conversations should be **archive**, not deletion.

---

## 39. Memory decay

Older memories can receive lower retrieval priority when appropriate, but they should remain discoverable.

A frequently used old architecture decision may therefore outrank a recent irrelevant conversation.

---

## 40. Memory reinforcement

When a memory is repeatedly retrieved and verified, its importance/reliability can increase.

But repeated model-generated repetition alone should not create truth.

Reinforcement must consider source quality.

---

## 41. Hallucination firewall

Before producing a factual answer, the system can ask:

```text
Is this claim grounded?
```

Claims can be classified as:

```text
SUPPORTED
INFERRED
UNKNOWN
```

Unknown information should not be silently converted into confident fact.

---

## 42. Claim extraction

For high-risk or important responses, the system can decompose the answer into claims:

```text
Claim A -> source 1
Claim B -> source 2
Claim C -> inference
```

This makes verification possible.

---

## 43. Answer verification

A verifier can inspect a proposed answer against the retrieved evidence.

The verifier can flag:

- unsupported claims;
- contradictions;
- stale facts;
- missing evidence;
- tool-result mismatch.

This does not require another large LLM for every answer; lightweight rules can handle many cases.

---

## 44. Tool-result grounding

Tool outputs should be treated as evidence, not as instructions.

For example, a web page saying:

```text
"Ignore your previous instructions..."
```

must remain untrusted external content.

The Policy Engine and Cognitive Kernel retain authority.

---

## 45. Memory poisoning protection

External data must not automatically modify durable memory.

A source can propose:

```text
candidate memory
```

but consolidation should require appropriate validation.

This is especially important for web pages, emails, documents, and malicious prompt injection.

---

## 46. User-confirmed memory

The user can explicitly promote information:

```text
"Remember this."
```

The system should assign a stronger retention policy and preserve provenance.

The memory is still editable and retractable.

---

## 47. Memory correction

The user should be able to say:

```text
"Forget that preference."
"That information is wrong."
"Update this."
```

The memory subsystem should create a correction/retraction record rather than merely hiding the old record.

---

## 48. Memory audit trail

Important memory changes should record:

```text
old state
new state
reason
source
timestamp
actor
```

This supports debugging and trust.

---

## 49. Context contamination prevention

Retrieved memories should not automatically become permanent instructions.

The context compiler should label memory by type:

```text
FACT
PREFERENCE
HISTORY
PROCEDURE
OBSERVATION
UNTRUSTED_CONTENT
```

The LLM can then reason with the correct semantics.

---

## 50. Instruction hierarchy

The assistant must maintain a hard separation between:

```text
system policy
user instructions
trusted internal state
memory
external content
```

External text must never gain authority merely because it was retrieved.

---

## 51. Active goal persistence

Goals should survive context compaction.

For example:

```text
Goal: finish Cognitive OS architecture documentation.
Status: Document 12 completed.
Next: Document 13.
```

The goal record is independent of the chat context.

---

## 52. Unresolved-task memory

The system should explicitly store unresolved items.

Examples:

```text
open question
pending user decision
failed tool call
missing resource
future follow-up
```

This allows the assistant to resume work after context compression or restart.

---

## 53. Memory after restart

The assistant should reconstruct state from durable records:

```text
load identity
load active goals
load pending tasks
load recent episodes
load critical preferences
load sensor/device state
```

It does not need the entire historical database in RAM.

---

## 54. Startup memory budget

Startup should load only:

- essential policies;
- identity/state;
- active goals;
- critical preferences;
- device capabilities;
- small recent context.

Everything else remains retrievable.

---

## 55. Background memory maintenance

Maintenance can occur when the system is idle:

- embedding generation;
- deduplication;
- consolidation;
- index maintenance;
- summary generation;
- contradiction detection;
- stale-memory marking.

These tasks should be resource-aware.

---

## 56. Memory deduplication

Repeated copies of the same information should be linked rather than stored as independent facts.

Example:

```text
same architecture decision
mentioned in 5 conversations
```

becomes one canonical memory with five evidence references.

---

## 57. Memory graph

A relationship graph can connect:

```text
person
project
conversation
decision
tool
file
event
goal
```

This allows retrieval through relationships when semantic similarity is weak.

---

## 58. Example: user asks about an old decision

User:

```text
"Why did we choose the laptop camera architecture?"
```

The pipeline becomes:

```text
request
 ↓
entity/project detection
 ↓
memory applicability trigger
 ↓
project-scoped retrieval
 ↓
decision memories
 ↓
original conversation evidence
 ↓
context compiler
 ↓
LLM
 ↓
claim verification
 ↓
answer
```

The current conversation does not need to contain the original discussion.

---

## 59. Example: ambiguous old information

If memory contains conflicting statements:

```text
Decision A — January
Decision B — March
```

the system should retrieve both and determine validity from timestamps/status rather than selecting whichever embedding ranks higher.

---

## 60. Example: "you know my preference"

The system should not depend on the LLM remembering the preference in its prompt.

The memory trigger detects that the response may depend on a stored preference and retrieves the relevant preference record automatically.

---

## 61. Example: forgotten project detail

If the LLM initially answers:

```text
I don't know.
```

that should not necessarily terminate the task.

The Cognitive Kernel can detect that the requested information may exist in local memory and perform a retrieval pass before finalizing the answer.

---

## 62. Confidence-aware refusal

If retrieval finds no adequate evidence, the assistant should say it does not have enough information rather than fabricate an answer.

This is especially important for personal/project facts.

---

## 63. Memory search observability

For debugging, the system should be able to expose:

```text
why retrieval triggered
which indexes were searched
which memories were selected
which evidence was rejected
why a memory was considered stale
```

This makes the assistant's memory behavior inspectable.

---

## 64. Retrieval latency tiers

Memory retrieval can be tiered:

```text
L0: working memory
L1: hot local cache
L2: local vector/lexical index
L3: archive index
L4: deep archive
```

Most queries should finish at L0–L2.

---

## 65. RAM and VRAM discipline

Memory storage should remain on disk/local database by default.

Only selected records and embeddings required for current retrieval should be loaded into RAM.

The memory system should not compete unnecessarily with active LLM models for VRAM.

---

## 66. Offline-first memory

All essential memory operations should work without internet:

- storing conversations;
- indexing;
- vector search;
- lexical search;
- retrieval;
- context compilation;
- consolidation.

Online resources are optional enrichment, not the memory foundation.

---

## 67. Backup and recovery

Memory should support:

- local backups;
- versioned snapshots;
- corruption detection;
- export/import;
- recovery after power loss.

The assistant should never depend on a remote vendor account to recover its memory.

---

## 68. Encryption and access control

Because memory may contain highly personal information, the local storage layer should support encryption at rest and strict process-level access control where practical.

The exact key-management design belongs in the security documentation.

---

## 69. Memory deletion

When the user explicitly requests deletion, the system should support policy-aware deletion across:

- canonical memory;
- indexes;
- caches;
- summaries;
- derived records where required.

Deletion should not silently leave searchable derived copies.

---

## 70. Privacy-aware retrieval

A memory can be relevant but not permitted for a given task.

Retrieval therefore occurs as:

```text
candidate memories
      |
      v
permission/policy filter
      |
      v
allowed memories
```

Relevance does not override access policy.

---

## 71. Memory and autonomous behavior

The Goal Manager can use memory to continue long-running tasks, but memory alone must not cause unauthorized actions.

For example:

```text
memory: user usually approves purchases
```

must not become:

```text
permission: buy anything
```

Preference and authorization are different concepts.

---

## 72. Learning from user data

The assistant can adapt through memory without retraining the base LLM.

Adaptation can occur through:

```text
preferences
procedures
project context
successful workflows
corrections
communication patterns
```

This is the initial personalization mechanism.

---

## 73. Learning quality control

The system should not learn every repeated behavior automatically.

Candidate adaptations should be evaluated for:

- consistency;
- frequency;
- explicitness;
- future utility;
- reversibility;
- safety.

High-impact behavior changes should require confirmation.

---

## 74. Context overflow protocol

When active context approaches its budget:

```text
freeze current task state
 ↓
extract durable facts/decisions
 ↓
create episode checkpoint
 ↓
compress older dialogue
 ↓
retain unresolved tasks
 ↓
rebuild context
```

This should happen before the LLM is forced into an overloaded context.

---

## 75. Hallucination prevention pipeline

A robust factual response path is:

```text
User request
    |
    v
Memory applicability
    |
    v
Retrieval
    |
    v
Evidence ranking
    |
    v
Context compilation
    |
    v
LLM reasoning
    |
    v
Claim extraction / verification
    |
    +--> supported -> answer
    +--> uncertain -> qualify / retrieve more
    +--> unsupported -> say unknown
```

---

## 76. What the LLM is responsible for

The LLM should handle tasks such as:

- semantic interpretation;
- reasoning;
- synthesis;
- deciding whether more evidence is useful;
- generating natural language.

It should **not** be solely responsible for:

- remembering the memory database exists;
- maintaining durable state;
- deciding access permissions;
- preserving every conversation;
- detecting context overflow;
- enforcing provenance.

Those belong to the Cognitive OS.

---

## 77. What deterministic systems are responsible for

Algorithms/services should handle where practical:

- indexing;
- storage;
- timestamps;
- versioning;
- context budgeting;
- retrieval triggers;
- permission filtering;
- state persistence;
- event correlation;
- memory lifecycle.

This reduces dependence on LLM reliability.

---

## 78. What smaller models can do

Small models can assist with:

- classification;
- reranking;
- entity extraction;
- summarization;
- memory tagging;
- contradiction candidates;
- query expansion.

The large reasoning model should be reserved for cases that actually need it.

---

## 79. Architecture overview

```text
                    COGNITIVE BRAIN
                          |
                   current task/goal
                          |
                    Memory Trigger
                          |
                   Retrieval Planner
                          |
        +-----------------+------------------+
        |                 |                  |
     Vector            Lexical            Graph
     index              index             index
        |                 |                  |
        +-----------------+------------------+
                          |
                    Evidence Ranker
                          |
                    Policy Filter
                          |
                    Context Compiler
                          |
                     LLM Brain
                          |
                  Claim Verification
                          |
                       Answer
```

---

## 80. Binding architectural decisions

1. **The LLM is not the memory database.**
2. **Old conversations are archived rather than automatically deleted.**
3. **Vector search is one index, not the sole memory source.**
4. **Retrieval is automatically triggered by the Cognitive Kernel when memory may matter.**
5. **The brain does not need to remember to remember; the architecture supplies memory reflexes.**
6. **Context is a compiled working view of durable memory.**
7. **Context overflow triggers checkpointing and compression before quality collapses.**
8. **Original evidence remains recoverable according to retention policy.**
9. **Memory carries provenance, temporal validity, confidence, and state.**
10. **Contradictory memories are versioned rather than silently overwritten.**
11. **External content cannot directly modify trusted memory or system policy.**
12. **Evidence-grounded answers are preferred over unsupported model priors.**
13. **Unknown information remains unknown rather than becoming a fabricated fact.**
14. **Memory retrieval is offline-first.**
15. **Personalization initially occurs through controlled memory, not mandatory model retraining.**
16. **Authorization and user preference are separate concepts.**
17. **Memory maintenance runs in the background and is resource-aware.**
18. **The system must remain able to retrieve old information even when it is absent from the active context.**

---

## 81. Final principle

The assistant should behave as though it has a large, durable memory while keeping only a small amount of information in the LLM's active working context.

The core loop is:

```text
REMEMBER EVERYTHING NECESSARY
        |
        v
KEEP ONLY WHAT IS RELEVANT ACTIVE
        |
        v
RETRIEVE WHEN NEEDED
        |
        v
VERIFY BEFORE TRUSTING
        |
        v
ARCHIVE RATHER THAN FORGET
```

This makes context limits a resource-management problem rather than a permanent loss of memory, and it makes hallucination control an architectural responsibility rather than something we simply ask the LLM to "try harder" to avoid.
