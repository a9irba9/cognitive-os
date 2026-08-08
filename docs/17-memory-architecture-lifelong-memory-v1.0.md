# Cognitive OS — Memory Architecture & Lifelong Memory v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

Memory is the Cognitive OS subsystem responsible for retaining, compressing, indexing, retrieving, consolidating and forgetting information over time.

The central rule is:

> **The context window is working space, not the assistant's entire memory.**

When conversational context becomes too large, old material is not simply deleted. Relevant information is transformed into durable memory representations, indexed, linked to evidence, and retrieved only when useful.

```text
Experience
   |
   v
Working Memory
   |
   +--> immediate response
   |
   v
Memory Formation
   |
   +--> Episodic Memory
   +--> Semantic Memory
   +--> Procedural Memory
   +--> Preference Memory
   +--> Event Memory
   |
   v
Compression / Consolidation
   |
   v
Long-Term Store + Vector Index + Structured DB
   |
   v
Retrieval
   |
   v
Brain Context
```

## 2. Memory is not one database

The assistant should use several complementary representations.

Recommended conceptual stores:

```text
Working Memory
Episodic Memory
Semantic Memory
Procedural Memory
Preference Memory
Event/Timeline Store
Entity Store
Vector Index
Evidence Store
Memory Metadata / Graph
```

A vector database alone is not sufficient for reliable lifelong memory.

## 3. Working Memory

Working Memory is the active cognitive workspace.

It contains only information currently needed for reasoning:

- current conversation;
- active goal;
- current plan;
- relevant tool results;
- recent perception events;
- retrieved memories;
- current constraints;
- unresolved questions.

Working Memory is temporary and aggressively managed.

## 4. Context window versus Working Memory

The model's context window is a physical limit.

Working Memory is a logical management layer inside that limit.

```text
Long-term memory
      |
 retrieval
      v
Working Memory
      |
 relevance filtering
      v
LLM context
```

The LLM never needs the entire memory database in its prompt.

## 5. Episodic Memory

Episodic Memory stores events and experiences.

Examples:

- a previous conversation;
- a project decision;
- a completed task;
- an important event observed by the assistant;
- a prior failure and its resolution.

It should retain temporal information and provenance.

## 6. Semantic Memory

Semantic Memory stores generalized knowledge extracted from experiences.

Example:

Repeated conversations may establish:

```text
User prefers concise technical explanations.
```

The semantic fact should not require replaying every old conversation.

## 7. Procedural Memory

Procedural Memory stores how to perform recurring tasks.

Examples:

```text
how the user organizes project files
how a recurring report is generated
how a preferred workflow is performed
```

Procedural memories should reference the underlying capability/skill when possible.

## 8. Preference Memory

Preferences describe stable user-specific choices.

Examples:

- preferred output format;
- preferred software;
- preferred notification behavior;
- preferred communication style.

A preference should have confidence, provenance and recency rather than being treated as absolute forever.

## 9. Event Memory

Event Memory stores important chronological facts.

Example:

```text
2026-08-08
Project architecture decision approved.
```

This enables temporal queries such as:

> "When did we decide this?"

## 10. Entity Memory

Entities represent persistent objects:

```text
person
project
company
device
document
tool
skill
location
```

Entity records can connect episodic, semantic and procedural memories.

## 11. Memory graph

A lightweight graph should connect memories.

```text
User
 |
 +--> Project A
       |
       +--> Decision
       +--> Document
       +--> Tool
       +--> Conversation
```

This gives retrieval structural context that pure vector similarity cannot provide.

## 12. Vector memory

Vector embeddings are useful for semantic retrieval.

They can answer:

> "Which old conversations are semantically related to this question?"

But vector similarity must not be the only retrieval mechanism.

## 13. Hybrid retrieval

Recommended retrieval pipeline:

```text
query
 |
 +--> keyword / exact search
 +--> vector search
 +--> metadata filters
 +--> temporal search
 +--> graph/entity traversal
 |
 v
candidate memories
 |
 v
reranking
 |
 v
selected memories
```

## 14. Why vector-only memory is insufficient

Vector similarity can fail for:

- exact names;
- dates;
- identifiers;
- negations;
- recent changes;
- contradictory facts;
- relationships between entities.

Therefore structured metadata and exact search remain necessary.

## 15. Memory record

A durable memory record should conceptually contain:

```text
memory_id
type
content
embedding
created_at
observed_at
updated_at
source
provenance
confidence
importance
relevance
entities
tags
privacy class
retention policy
supersedes
superseded_by
contradictions
access_count
last_accessed
```

## 16. Provenance

Every important memory should answer:

> "Where did this information come from?"

Possible sources:

```text
user statement
conversation
tool result
document
sensor observation
assistant inference
external source
```

## 17. Fact versus inference

The memory system must distinguish:

```text
FACT
INFERENCE
PREFERENCE
HYPOTHESIS
PROCEDURE
```

Example:

```text
Fact: user explicitly selected local offline operation.
Inference: user probably values privacy highly.
```

The second must not be stored as an unquestionable fact.

## 18. Confidence

Memories should have confidence that can change over time.

Confidence can increase when independently confirmed and decrease when contradicted.

## 19. Contradictions

Lifelong assistants inevitably receive changing information.

Example:

```text
Old preference: prefers X
New explicit preference: prefers Y
```

The old record should not simply be deleted.

Instead:

```text
old fact -> superseded by -> new fact
```

This preserves historical accuracy.

## 20. Temporal validity

Some memories are time-dependent.

Represent:

```text
valid_from
valid_until
```

This prevents outdated information from contaminating current reasoning.

## 21. Explicit user statements outrank weak inference

Memory confidence hierarchy should generally favor:

```text
current explicit user instruction
      >
recent explicit user preference
      >
confirmed historical fact
      >
repeated inferred pattern
      >
weak inference
```

Exact priority can be configured by memory type.

## 22. Memory formation

Not every interaction becomes durable memory.

The Memory Manager evaluates candidate information based on:

- future usefulness;
- user importance;
- repetition;
- explicit save request;
- task relevance;
- stability;
- novelty;
- emotional/significance signals where appropriate;
- operational necessity.

## 23. Memory candidate pipeline

```text
experience
  |
  v
candidate extraction
  |
  v
importance / usefulness evaluation
  |
  +--> discard
  |
  +--> short-term memory
  |
  +--> durable memory
```

## 24. Explicit memory commands

The user should be able to say things such as:

```text
remember this
forget this
never remember this
what do you remember about X?
change that memory
```

These commands should map to memory operations through the Brain and Policy system.

## 25. User memory control

The user should be able to inspect and manage memories.

Recommended actions:

```text
view
edit
forget
export
lock
mark sensitive
change retention
```

## 26. Memory scopes

Memory should support scopes such as:

```text
conversation
session
project
user
system
skill
```

A project-specific fact should not automatically become a global user preference.

## 27. Namespace isolation

Different projects can have separate memory namespaces.

Example:

```text
Project A memory
Project B memory
Personal preferences
System memory
```

Cross-project retrieval should require relevance and policy justification.

## 28. Sensitive memory

Sensitive information should have stronger access controls and retention policies.

The LLM should not automatically retrieve sensitive memories merely because they are semantically similar.

## 29. Memory access control

Memory retrieval should be policy-aware.

```text
Brain requests memory
       |
       v
Memory Policy
       |
       v
allowed memory scope
       |
       v
retrieval
```

## 30. Retrieval trigger

The Brain should not need to remember to search memory manually every time.

A **Memory Relevance Detector** should evaluate whether the current task likely requires historical context.

This is one of the critical components that prevents the assistant from forgetting that its database exists.

## 31. Memory retrieval hints

Before reasoning, the system can generate retrieval hints from structured state:

```text
entities mentioned
current project
current goal
recent decisions
known preferences
explicit temporal references
```

These hints trigger the Memory Manager.

## 32. Automatic retrieval policy

The system should retrieve memory when there is evidence such as:

- user references a previous conversation;
- current task concerns an existing project;
- a known preference affects the answer;
- an unresolved task is relevant;
- a decision history matters;
- the user says "again", "as before", "we discussed", etc.;
- current facts conflict with stored facts;
- a tool workflow depends on prior state.

## 33. Retrieval is not all-or-nothing

Memory retrieval should have levels:

```text
LEVEL 0: no retrieval
LEVEL 1: lightweight profile/context
LEVEL 2: relevant semantic memories
LEVEL 3: episodic timeline
LEVEL 4: source evidence / original conversation
```

The system escalates only when needed.

## 34. Retrieval budget

Every Brain invocation receives a bounded memory budget.

This prevents memory retrieval itself from filling the context window.

## 35. Memory ranking

Candidates can be ranked using:

```text
semantic relevance
exact match
entity match
recency
importance
confidence
current goal relevance
temporal validity
source reliability
access history
```

Length must not be used as a proxy for complexity or relevance.

## 36. Retrieval reranking

Initial vector/keyword retrieval should produce candidates.

A lightweight reranker can then select the strongest memories.

An expensive LLM should not be required for every memory lookup.

## 37. Context packing

Selected memories should be transformed into compact context packets.

Example:

```text
Project: Cognitive OS
Known decision:
- Memory uses hybrid vector + structured storage.
- Old conversations remain retrievable.
Source: architecture discussion, date X.
Confidence: high.
```

This is much more efficient than inserting entire old conversations.

## 38. Evidence-on-demand

If the Brain needs exact wording or full context:

```text
memory summary
   |
   v
request source evidence
   |
   v
original conversation/document
```

The full source is retrieved only when necessary.

## 39. Conversation compression

When a conversation grows large, the Memory Manager should create layered representations:

```text
raw conversation
      |
      +--> message-level records
      |
      +--> episode summary
      |
      +--> extracted facts
      |
      +--> decisions
      |
      +--> unresolved tasks
      |
      +--> entities
      |
      +--> embeddings
```

The raw conversation can remain archived according to retention policy.

## 40. Lossy versus lossless memory

Memory should use multiple compression levels.

```text
Level A: raw source
Level B: structured extraction
Level C: semantic summary
Level D: tiny retrieval index
```

The assistant can use Level D first and recover A/B/C when required.

## 41. Do not compress away provenance

A compressed memory must retain a pointer to its source.

Otherwise hallucination risk increases because the system cannot verify where the summary originated.

## 42. Memory consolidation

During idle periods, the system can consolidate memories.

Tasks include:

- merging duplicates;
- extracting stable facts;
- updating entities;
- detecting contradictions;
- updating embeddings;
- generating summaries;
- linking related episodes;
- identifying obsolete information.

## 43. Consolidation should be background work

Memory consolidation should not block interactive conversation.

It runs through the Execution Coordinator with a low priority/resource budget.

## 44. Sleep-like consolidation

The assistant can use idle periods similarly to a consolidation phase:

```text
active interaction
 -> capture memories
 -> idle
 -> consolidate
 -> return to standby
```

This is a useful analogy, but the implementation remains algorithmic/software-based.

## 45. Memory decay

Not all information deserves equal retrieval priority forever.

Memory should use decay for ranking, not necessarily deletion.

An old memory can still be retrieved if it matches strongly or is historically important.

## 46. Importance versus recency

A highly important old memory should outrank a trivial recent event.

Therefore:

```text
retrieval score != recency alone
```

## 47. Access reinforcement

Repeated legitimate use of a memory can increase its retrieval priority.

However, access frequency must not make incorrect information permanently dominant.

## 48. Memory verification

Important memories can be periodically checked against newer evidence.

Example:

```text
stored preference
   |
recent contradictory statement
   |
   v
verification / supersession
```

## 49. Forgetting

Forgetting should be explicit and policy-controlled.

There are several types:

```text
forget from active retrieval
archive
soft delete
hard delete
forget source
forget derived memories
```

## 50. Cascading deletion

If a user requests deletion of a source memory, derived memories may need to be located.

Example:

```text
conversation
  |
  +--> summary
  +--> extracted preference
  +--> semantic fact
```

The Memory Graph allows these dependencies to be identified.

## 51. Memory provenance graph

A provenance graph can represent:

```text
source -> extraction -> summary -> derived fact
```

This is important for deletion, correction and auditing.

## 52. Correction propagation

When a source is corrected, dependent memories can be marked for re-evaluation.

```text
source corrected
      |
      v
dependent memories
      |
      v
revalidate / supersede
```

## 53. Hallucination prevention through memory

Memory should reduce hallucination, not create a larger hallucination database.

Therefore the Brain should receive:

```text
claim
source
confidence
validity
```

rather than unsupported summaries.

## 54. Retrieval grounding

When the Brain uses a memory in an important response, it should be able to identify the memory/source internally.

For user-facing factual claims, the UI can optionally expose provenance.

## 55. Memory and context overflow

When context approaches its limit:

```text
active context
    |
    v
importance analysis
    |
    +--> retain directly
    +--> summarize
    +--> externalize to working state
    +--> store durable memory
    +--> discard redundant text
```

This should happen before the model is forced into degraded context behavior.

## 56. Context pressure monitoring

A Context Manager should monitor:

```text
token usage
retrieval payload
tool results
conversation length
reserved response space
```

It should begin compression before the hard context limit.

## 57. Reserved context budget

Never fill 100% of the context with retrieved material.

Reserve space for:

- Brain response;
- tool calls;
- new user input;
- unexpected events;
- system instructions.

## 58. Memory retrieval failure

If retrieval fails:

```text
Memory unavailable
```

is preferable to inventing a remembered fact.

The Brain should be informed that historical context could not be verified.

## 59. Database failure

Memory storage must not crash the Brain.

The system can continue with current-session working memory while marking durable memory as temporarily unavailable.

## 60. Vector database failure

If vector retrieval fails, fallback retrieval can use:

- structured database;
- keyword index;
- recent conversation cache;
- entity graph.

## 61. Offline operation

The entire memory stack should work locally:

```text
local database
local vector index
local embedding model
local reranker
local storage
```

No cloud memory service is required.

## 62. Embedding model

The embedding model should be separate from the main reasoning LLM.

Its job is representation, not general reasoning.

This allows a small efficient model to run continuously or in batches.

## 63. Embedding versioning

Embeddings must record their model/version.

When changing embedding models, the system can re-index gradually rather than invalidating all memory at once.

## 64. Quantized/local indexes

For large personal memory collections, local approximate-nearest-neighbor indexes can reduce RAM and latency.

The exact vector database/index implementation is a later engineering choice.

## 65. Structured database

A relational or document-oriented local database should store authoritative metadata.

The vector index should be treated as a retrieval accelerator, not the canonical source of truth.

## 66. Memory graph storage

The relationship graph can initially be implemented using ordinary database tables rather than introducing a dedicated graph database.

Only scale or query complexity should justify a separate graph engine.

## 67. Memory cache

Frequently used memories can be cached in RAM.

The cache must respect invalidation when memories change.

## 68. Memory retrieval cache

Repeated identical retrieval queries can use a short-lived cache.

The cache should expire when relevant memories are updated.

## 69. Memory priority classes

Useful conceptual classes:

```text
CORE
IMPORTANT
NORMAL
EPHEMERAL
ARCHIVED
```

Core memories should be retrieved conservatively and protected from accidental overwriting.

## 70. Memory safety boundary

The Memory Manager must not silently execute actions because a memory says an action was previously authorized.

Authorization is always evaluated in the current context.

## 71. Memory is evidence, not permission

This distinction is mandatory:

```text
Memory: user previously allowed X.

Policy question: is X allowed now?
```

The current Policy system decides the second question.

## 72. Memory and skills

Procedural memories can point to skills.

Example:

```text
User's preferred document workflow
       |
       v
Skill: document_pipeline_v3
```

If the skill changes, the memory should not pretend the old implementation remains active.

## 73. Memory and goals

Active goals can reference memories.

```text
Goal
 |
 +--> prior decisions
 +--> relevant documents
 +--> preferences
 +--> previous attempts
```

This allows the Goal Manager to resume long-running projects.

## 74. Memory and perception

Perception events can become episodic memories when important.

Most raw perception should expire.

## 75. Memory and execution

Execution receipts can become episodic/procedural memories.

Example:

```text
task failed because tool X lacked permission
```

This can become a useful procedural warning for future planning.

## 76. Memory and autonomous initiative

Before initiating a proactive task, the Brain can retrieve relevant history:

```text
previous attempt
previous failure
user preference
current goal
```

This prevents repeating mistakes.

## 77. Memory and contradiction detection

Before adopting a new inferred preference, the system should search for existing conflicting memories.

```text
candidate preference
      |
      v
retrieve related preferences
      |
      v
conflict?
  +---+---+
 no      yes
 |        |
store   reconcile
```

## 78. Memory and user identity

Identity-specific information should be separated from general knowledge.

The system should know whether a statement is:

```text
world fact
user-specific fact
project fact
session fact
```

## 79. Memory namespace resolution

The retrieval query should determine the appropriate namespace before broad retrieval.

This reduces irrelevant memory injection.

## 80. Retrieval self-check

After memory retrieval, the Brain can receive a compact metadata block:

```text
Retrieved because:
- current project match
- entity match
- prior decision reference
```

This helps the reasoning process understand why the memory is present.

## 81. Retrieval miss handling

If the user asks:

> "What did we decide last month?"

and no matching memory is found, the assistant should not fabricate an answer.

It can widen the search:

```text
exact date
 -> project timeline
 -> semantic search
 -> archived conversation
 -> report unavailable
```

## 82. Progressive retrieval

Retrieval should escalate:

```text
cheap query
 -> candidate memories
 -> rerank
 -> deeper search
 -> original source
```

This minimizes system load.

## 83. Memory compression formats

Different representations can be maintained simultaneously:

```text
raw text
structured JSON-like record
summary
embedding
entity links
```

No single representation is expected to answer every future query.

## 84. Long-term archive

Old conversations can be archived locally instead of deleted.

The archive may be compressed on disk while metadata and embeddings remain available for retrieval.

## 85. Cold storage

Very old/rarely accessed material can move to lower-cost storage.

Retrieval latency may be higher, but the information remains available.

## 86. Hot/warm/cold memory tiers

```text
HOT  -> RAM/cache/current context
WARM -> local database/vector index
COLD -> compressed archive
```

The Memory Manager promotes/demotes information based on use and importance.

## 87. Memory budget

Memory has its own resource budget:

- RAM cache;
- disk storage;
- embedding computation;
- retrieval latency;
- consolidation CPU/GPU time.

## 88. Memory cleanup

Cleanup should remove redundancy before useful historical information.

Possible targets:

```text
duplicate embeddings
duplicate summaries
expired raw buffers
superseded low-value records
orphaned temporary memories
```

## 89. Memory health monitoring

Track:

```text
memory count
index size
retrieval latency
cache hit rate
embedding backlog
consolidation backlog
contradiction count
orphaned records
storage use
```

## 90. Memory quality metrics

Useful evaluation metrics include:

- retrieval precision;
- retrieval recall;
- source-grounding rate;
- stale-memory rate;
- contradiction resolution rate;
- unnecessary retrieval rate;
- context overhead;
- user correction frequency.

## 91. Memory hallucination tests

The system should be tested with:

```text
unknown history
contradictory history
similar but unrelated conversations
outdated preferences
missing records
false memories inserted into retrieval
```

The Brain must prefer uncertainty over invention.

## 92. Memory poisoning defense

Imported documents, tool results and generated content should not automatically become trusted memories.

Potentially untrusted sources should carry source reliability metadata.

## 93. External information

Online search results can be stored temporarily for the current task.

Long-term storage requires a separate memory-formation decision.

This prevents transient web information from becoming permanent personal knowledge accidentally.

## 94. Memory deduplication

Semantically duplicate memories can be merged while preserving source provenance.

```text
memory A
memory B
memory C
   |
   v
canonical memory
   |
   +--> sources A/B/C
```

## 95. Memory versioning

Important memories should be versioned rather than overwritten destructively.

This enables historical questions and debugging.

## 96. Memory rollback

If a consolidation process produces a bad merge, previous memory versions should be recoverable.

## 97. Memory export

The user should be able to export their memory store in a portable format.

This is important for ownership and migration.

## 98. Memory import

Imported memories should enter a quarantine/validation stage before becoming trusted.

Potential duplicate and contradiction checks should run first.

## 99. No hidden cloud dependency

The default architecture assumes:

```text
memory database -> local
vector index -> local
embedding -> local
retrieval -> local
consolidation -> local
archive -> local
```

Online resources are optional and should be treated as external evidence, not as required memory infrastructure.

## 100. Final memory loop

```text
                 EXPERIENCE
                     |
                     v
              +-------------+
              |   WORKING   |
              |   MEMORY    |
              +------+------+
                     |
             memory candidates
                     |
                     v
              +-------------+
              |   MEMORY    |
              |   MANAGER   |
              +------+------+ 
                     |
        +------------+------------+
        |            |            |
        v            v            v
    EPISODIC     SEMANTIC     PROCEDURAL
        |            |            |
        +------------+------------+
                     |
                     v
             HYBRID INDEX
       DB + VECTOR + GRAPH
                     |
                     v
              CONSOLIDATION
                     |
                     v
             LONG-TERM ARCHIVE
                     |
                     v
                 RETRIEVAL
                     |
                     v
              CONTEXT PACKING
                     |
                     v
                    BRAIN
```

## 101. Binding architectural decisions

1. **The LLM context window is not the assistant's memory.**
2. **Old conversations are not automatically discarded when context fills.**
3. **Long-term memory uses hybrid structured + vector + relationship storage.**
4. **The structured database is authoritative; vectors accelerate semantic retrieval.**
5. **Memory records retain provenance.**
6. **Facts, inferences, preferences, hypotheses and procedures are represented separately.**
7. **Memories have confidence and temporal validity.**
8. **Contradictions create version/supersession relationships rather than silent overwrites.**
9. **The Memory Relevance Detector automatically identifies when historical retrieval may be necessary.**
10. **Retrieval is progressive and budgeted.**
11. **Full source conversations are retrieved only when summaries/evidence are insufficient.**
12. **Context compression begins before the hard context limit.**
13. **Memory is evidence, not authorization.**
14. **Sensitive memory has stronger access controls.**
15. **Memory can operate fully offline.**
16. **Consolidation is background work and must not block interactive reasoning.**
17. **Forgetting supports archival, soft deletion and hard deletion according to policy.**
18. **Deletion/correction propagates through provenance relationships.**
19. **Memory failure must not crash the Brain.**
20. **The system must prefer 'I don't have verified history' over fabricated recollection.**

## 102. Final principle

The Cognitive OS should not try to make the Brain remember everything.

It should make the Brain **know when to remember, know where to look, retrieve the right evidence, understand how trustworthy that evidence is, and keep the full historical record available without flooding the context window**.

That is the difference between a long prompt and a real memory system.
