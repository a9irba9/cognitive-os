# Cognitive OS — Memory Cortex & Context Management Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Memory Cortex is the Cognitive OS subsystem responsible for storing, organizing, retrieving, consolidating, validating, and forgetting information without forcing the main Brain to carry the user's entire history inside its active context.

The central design principle is:

> **Context is working memory. Memory is the external knowledge store.**

The Brain should receive only the information required for the current reasoning task, while older information remains recoverable through structured and semantic retrieval.

## 2. The context problem

A large language model has a finite context window. As a conversation grows, blindly appending everything causes:

- increasing inference cost;
- weaker attention over older material;
- irrelevant information competing with relevant information;
- contradictory stale facts;
- accidental omission of important facts;
- higher hallucination risk;
- slower responses.

Therefore the Cognitive OS must manage context outside the LLM.

## 3. Memory is not one database

The assistant should use several complementary memory systems.

Recommended layers:

```text
working memory
conversation memory
semantic memory
episodic memory
procedural memory
user preference memory
project memory
entity memory
decision memory
system memory
raw archive
```

## 4. Working memory

Working memory contains what the Brain currently needs.

Examples:

- current user request;
- active task;
- recent relevant turns;
- active goals;
- current tool results;
- important constraints;
- retrieved memories.

It should be small, curated, and disposable.

## 5. Conversation memory

Conversation memory stores structured summaries and references to previous interactions.

It should not require the entire historical conversation to remain in the active prompt.

## 6. Semantic memory

Semantic memory stores stable knowledge extracted from interactions.

Examples:

- facts;
- concepts;
- project information;
- definitions;
- relationships;
- recurring preferences.

## 7. Episodic memory

Episodic memory stores meaningful events.

Example:

```text
On 2026-08-08, user decided to use a separate laptop camera for the Eye subsystem.
```

The exact storage representation can include a compact summary plus source references.

## 8. Procedural memory

Procedural memory stores how the assistant should perform recurring tasks.

Examples:

- preferred workflow;
- tool sequence;
- formatting procedure;
- project build process;
- learned task patterns.

## 9. Preference memory

Stores user preferences that affect future behavior.

Examples:

- preferred response format;
- notification behavior;
- project conventions;
- tool preferences.

Explicit preferences should be distinguishable from inferred preferences.

## 10. Project memory

Each major project can have its own memory namespace.

For Cognitive OS this can include:

```text
architecture decisions
components
interfaces
constraints
open questions
implementation status
experiments
benchmarks
```

## 11. Entity memory

Entities such as people, applications, projects, devices, files, and organizations can have dedicated records.

## 12. Decision memory

Important decisions should be stored separately because they are often more useful than raw conversation history.

Example:

```text
Decision: use hierarchical attention instead of sending all sensor data to the Brain.
Reason: reduce compute and context pollution.
Status: accepted.
```

## 13. Raw archive

Historical raw data should not necessarily be deleted simply because it is no longer in active context.

The system can maintain a compressed/indexed archive subject to storage and privacy policy.

## 14. Vector database role

A vector database is useful but should not be the only memory system.

Recommended architecture:

```text
vector index
+
structured database
+
full-text index
+
object/raw archive
```

## 15. Why vector-only memory is insufficient

Embeddings are excellent for semantic similarity but weak for some exact operations.

Examples:

- exact date lookup;
- numeric comparison;
- permission state;
- current task status;
- version number;
- authoritative preference;
- chronological ordering.

Structured storage should handle these.

## 16. Hybrid retrieval

A memory query can combine:

```text
semantic similarity
+ keyword search
+ metadata filtering
+ entity matching
+ temporal filtering
+ importance
+ recency
```

## 17. Memory record

Conceptually:

```text
Memory {
  id,
  type,
  summary,
  content_reference,
  embedding,
  entities,
  topics,
  timestamp,
  source,
  confidence,
  importance,
  sensitivity,
  provenance,
  supersedes,
  superseded_by
}
```

## 18. Provenance

Every important memory should retain where it came from.

Possible sources:

```text
USER_EXPLICIT
USER_CONVERSATION
SYSTEM_OBSERVATION
TOOL_RESULT
EXTERNAL_SOURCE
INFERENCE
```

## 19. Fact confidence

The system should distinguish:

```text
verified fact
user assertion
inferred fact
uncertain hypothesis
stale fact
```

The Brain should not treat all retrieved memories as equally authoritative.

## 20. Source priority

A practical precedence model is:

```text
current explicit user statement
>
verified current tool/system state
>
explicit stored preference
>
recent reliable memory
>
inferred memory
>
old uncertain memory
```

This prevents stale memory from overriding new information.

## 21. Memory contradiction

When new information conflicts with old information, do not silently overwrite the old record.

Instead:

```text
old fact
 ↓
new contradictory fact
 ↓
create new version
 ↓
mark old as superseded/stale
```

## 22. Example

```text
Old: preferred editor = X
New: user says "I switched to Y"
```

The new explicit statement becomes authoritative.

The old preference remains in history as superseded information.

## 23. Temporal memory

Memory must understand time.

A fact can be:

```text
true now
true previously
scheduled
expired
unknown
```

## 24. Current-state memory

Dynamic information should have an expiration or refresh policy.

Example:

```text
current battery level
```

should not be treated as a permanent memory.

## 25. Stable memory

Stable information can persist longer.

Example:

```text
user prefers Markdown documentation
```

## 26. Memory importance

Not every sentence deserves permanent storage.

Importance can depend on:

- user explicitness;
- future utility;
- recurrence;
- task relevance;
- decision significance;
- emotional/significance signals where appropriate;
- project importance;
- rarity.

## 27. Explicit memory requests

If the user says:

```text
remember this
```

that should strongly increase retention priority.

## 28. Memory candidates

During interaction, the Memory Manager identifies candidate information without immediately committing every token to long-term memory.

## 29. Candidate pipeline

```text
conversation/event
 ↓
extract candidate
 ↓
classify memory type
 ↓
score value
 ↓
validate
 ↓
store
```

## 30. Avoiding memory pollution

The assistant should not permanently store:

- transient filler;
- accidental wording;
- speculative statements;
- irrelevant small talk;
- temporary tool output with no future value.

## 31. Compression

Historical conversations can be compressed into:

```text
summary
+ key facts
+ decisions
+ entities
+ embeddings
+ source references
```

This is more useful than repeatedly feeding raw transcripts to the Brain.

## 32. Lossy versus lossless compression

Not all memories should be compressed equally.

### Lossy

Routine conversation can be summarized.

### Lossless

Important artifacts, source documents, exact commands, and authoritative records should preserve their original content.

## 33. Compression policy

```text
high-value source → retain original
medium-value → summary + source reference
low-value → embedding/index only or expire
```

## 34. The user's concern about old chats

Old conversations should not simply disappear when removed from the active context.

They can remain in a compressed, searchable memory/archive layer.

If a future task needs them:

```text
new query
 ↓
retrieval
 ↓
relevant historical material
 ↓
Brain context
```

## 35. Retrieval should be automatic

A major design rule is:

> The Brain must not need to remember that a memory database exists before memory retrieval can happen.

The runtime should automatically perform retrieval when configured conditions suggest historical context may matter.

## 36. Retrieval triggers

Examples:

```text
person mentioned
project mentioned
file referenced
past decision referenced
"we discussed"
recurring task detected
contradiction detected
missing required fact
```

## 37. Query planner

The Memory Manager should convert the current task into retrieval queries.

It can generate multiple retrieval dimensions:

```text
semantic query
entity query
temporal query
project query
decision query
```

## 38. Retrieval is iterative

One search is not always enough.

```text
initial query
 ↓
results
 ↓
identify missing context
 ↓
refined query
 ↓
additional results
```

The number of iterations should be bounded.

## 39. Retrieval budget

Memory retrieval must have a compute and context budget.

The Brain should not receive hundreds of unrelated memories.

## 40. Retrieval ranking

Rank candidates by:

```text
relevance
+ authority
+ freshness
+ task match
+ entity match
+ temporal compatibility
+ confidence
+ importance
```

## 41. Diversity

Top-k retrieval should avoid returning ten near-duplicate memories.

The system should prefer complementary evidence.

## 42. Context assembly

The Context Manager assembles the final Brain context from:

```text
system policy
+ current user input
+ active goal
+ recent conversation
+ selected memories
+ tool state
+ relevant sensor evidence
```

## 43. Context budget allocation

Context should have explicit partitions.

Example:

```text
current request       10%
active conversation   20%
active goal            10%
retrieved memory       25%
tool/evidence           20%
system/task policy      15%
```

These percentages are configurable examples, not fixed values.

## 44. Dynamic context allocation

If the task is memory-heavy:

```text
memory allocation ↑
```

If the task is interactive:

```text
recent conversation ↑
```

## 45. Context compiler

The Context Manager should behave like a compiler:

```text
raw world state
 ↓
select relevant information
 ↓
normalize
 ↓
compress
 ↓
order
 ↓
validate
 ↓
Brain-ready context
```

## 46. Context provenance

Every injected memory should have an internal reference.

The Brain can therefore distinguish:

```text
current user statement
retrieved memory
tool result
model inference
```

## 47. Preventing hallucinations

Hallucination prevention begins before generation.

The system should avoid presenting uncertain memories as facts.

## 48. Evidence labels

Retrieved information can be marked:

```text
[CURRENT]
[VERIFIED]
[MEMORY]
[INFERRED]
[UNCERTAIN]
[STALE]
```

The exact syntax can remain internal.

## 49. Answer grounding

When a response depends on a stored fact, the Brain should have access to the relevant evidence reference.

## 50. Missing evidence

If the system cannot retrieve sufficient evidence, it should preserve uncertainty.

The desired behavior is:

```text
"I don't have enough reliable information to say."
```

rather than fabricated completion.

## 51. Memory-aware planning

Before beginning a complex task, the Brain can request:

```text
retrieve relevant decisions
retrieve project state
retrieve user preferences
retrieve previous attempts
```

## 52. Automatic retrieval hooks

Some task classes should invoke retrieval automatically.

Examples:

```text
coding task → repository/project memory
writing task → style/preferences memory
planning task → previous plans
personal task → relevant preference/entity memory
```

## 53. Memory namespaces

Separate namespaces reduce accidental cross-contamination.

Example:

```text
user
project:cognitive-os
project:other
system
device
```

## 54. Permission-aware memory

Memory retrieval must respect access control.

A memory existing in the database does not mean every process may read it.

## 55. Sensitive memory

Sensitive information should have stronger access policies, encryption, and retention controls.

## 56. Process-level permissions

Different subsystems should receive only what they need.

For example:

```text
Attention → metadata
Brain → relevant semantic memory
Tool → only required operational data
```

## 57. Memory write authorization

Not every subsystem should be able to create permanent user memories.

The Memory Manager validates writes.

## 58. User control

The user should be able to:

- inspect memory;
- correct memory;
- delete memory;
- lock memory;
- export memory;
- disable categories;
- mark information private.

## 59. Memory deletion

Deletion should support both:

```text
logical deletion
physical deletion
```

according to privacy requirements.

## 60. Memory correction

A corrected memory should preserve provenance and version history where appropriate.

## 61. Forgetting

Forgetting should be deliberate rather than simply caused by context overflow.

Possible mechanisms:

- expiration;
- low-value decay;
- user deletion;
- privacy policy;
- project archival;
- storage pressure.

## 62. Importance decay

Some memories can become less important with time.

However, explicit user memories should not silently decay without policy allowing it.

## 63. Reinforcement

Repeatedly useful memories can gain importance.

## 64. Memory consolidation

Idle time can be used to consolidate raw interactions into higher-level memories.

```text
raw conversations
 ↓
extract facts
 ↓
merge duplicates
 ↓
resolve contradictions
 ↓
create summaries
 ↓
update indexes
```

## 65. Consolidation must not rewrite history

The original source should remain available where retention policy permits.

Consolidation creates derived knowledge; it should not pretend the summary was the original statement.

## 66. Memory graph

A graph layer can represent relationships:

```text
Person → works_on → Project
Project → uses → Tool
Decision → affects → Component
Event → occurred_at → Time
```

## 67. Why graph + vector

Vector search answers:

```text
"what is semantically similar?"
```

Graph/structured queries answer:

```text
"what is connected to this entity?"
```

Both are useful.

## 68. Full-text search

Exact terms remain important for:

- filenames;
- identifiers;
- code symbols;
- email addresses;
- commands;
- dates;
- product names.

## 69. Three-way retrieval

Recommended:

```text
vector
+
full-text
+
structured/graph
```

## 70. Retrieval fusion

The system merges candidate results and reranks them.

## 71. Memory reranker

A small model can rerank candidate memories before expensive Brain reasoning.

## 72. LLM usage in memory

LLMs are useful for:

- extracting semantic facts;
- summarizing conversations;
- resolving ambiguous references;
- creating retrieval queries;
- consolidating related memories.

They are not necessary for:

- database lookup;
- timestamp filtering;
- exact matching;
- vector similarity;
- storage;
- indexing.

## 73. Algorithm-first principle

Use deterministic algorithms wherever the problem is deterministic.

Use LLMs only where semantic reasoning provides value.

## 74. Memory failure modes

Possible failures:

```text
wrong retrieval
missing retrieval
stale retrieval
conflicting retrieval
memory pollution
memory duplication
context overflow
```

Each should have explicit handling.

## 75. Retrieval failure

If no useful memory is found, the Brain should know that retrieval was attempted.

## 76. Stale retrieval

Old information should be labelled and downgraded when appropriate.

## 77. Conflicting retrieval

The Context Manager should present both conflicting records with provenance instead of silently choosing one when authority is unclear.

## 78. Context overflow

If selected information exceeds the Brain budget:

```text
rank
 ↓
compress
 ↓
remove redundancy
 ↓
retain high-authority evidence
```

## 79. Progressive disclosure

The Brain should receive enough information to reason initially and be able to request deeper evidence.

## 80. Memory-on-demand

Instead of placing an entire document into context:

```text
document summary
 ↓
Brain identifies missing detail
 ↓
request relevant section
```

## 81. Document memory

Large documents should be chunked, indexed, and linked to source files.

## 82. Chunking

Chunk boundaries should respect semantic structure where possible.

Examples:

- sections;
- paragraphs;
- code functions;
- table regions;
- slide objects.

## 83. Chunk metadata

Each chunk should preserve:

```text
source
location
section
timestamp
version
permissions
```

## 84. Version-aware retrieval

If a project has multiple document versions, retrieval should prefer the current authoritative version unless the user asks for history.

## 85. Memory snapshots

Major project states can be captured as snapshots.

Example:

```text
Cognitive OS architecture snapshot v0.9
```

This helps recover historical decisions.

## 86. Task memory

Every complex task can maintain a temporary task memory.

```text
TaskMemory {
  objective,
  constraints,
  decisions,
  attempts,
  failures,
  pending_actions,
  evidence
}
```

## 87. Task memory lifetime

Task memory remains active until completion or explicit archival.

## 88. Failed attempts

The assistant should remember failed approaches during the current task so it does not repeatedly make the same mistake.

## 89. Cross-task learning

A failed attempt should only become long-term procedural memory if it has general future value.

## 90. User feedback

Corrections from the user should have high memory priority.

Example:

```text
User: "Don't do it that way; always use X."
```

This can become an explicit procedural/preference memory after validation.

## 91. Learned behavior versus explicit instruction

The architecture must distinguish:

```text
user explicitly requested X
```

from:

```text
assistant inferred user likes X
```

Explicit instructions have higher authority.

## 92. Memory confidence updates

Confidence can change when new evidence appears.

## 93. Memory validation

Important memories can be periodically checked against current sources.

## 94. Dynamic world facts

Facts that can change should preferably be refreshed through tools rather than relying indefinitely on memory.

## 95. Example

Current weather, software version, account balance, and current system state should be queried from authoritative sources when needed.

## 96. Memory should not impersonate live state

A stored observation from yesterday should not be represented as the current system state.

## 97. Memory query examples

### User asks:

```text
"What did we decide about the Eye architecture?"
```

Retrieval should search:

```text
project:cognitive-os
entity:Eye
memory_type:decision
```

### User asks:

```text
"What camera did I say I'd use?"
```

Search:

```text
entity:camera
project:cognitive-os
episodic + preference memory
```

## 98. Context refresh

Long-running tasks should periodically rebuild context rather than continuously appending messages.

## 99. Context checkpoint

At natural boundaries:

```text
current state
 ↓
summary
 ↓
store task memory
 ↓
rebuild compact context
```

## 100. Context reset without memory loss

A context reset should mean:

```text
working memory cleared/rebuilt
```

not:

```text
historical memory deleted
```

## 101. Brain restart recovery

If the LLM process crashes, the OS can reconstruct the active task from:

```text
goal state
+
task memory
+
recent conversation
+
active tools
+
relevant memories
```

## 102. Session persistence

The assistant should be able to resume an interrupted session.

## 103. Memory transaction model

Important multi-step memory updates should be transactional where possible.

Example:

```text
create new decision
update project state
supersede old decision
```

should either complete consistently or be recoverable.

## 104. Idempotent memory writes

Repeated event processing should not create duplicate memories.

## 105. Duplicate detection

Use identifiers, hashes, semantic similarity, and source references to identify duplicates.

## 106. Memory indexing lifecycle

```text
write
 ↓
normalize
 ↓
index
 ↓
embed
 ↓
link
 ↓
available for retrieval
```

## 107. Background indexing

Embedding and consolidation can happen asynchronously.

The interactive path should not wait for every index update.

## 108. Priority indexing

Important memories should be indexed first.

## 109. Storage tiers

A practical system can use:

```text
hot memory   → fast local DB/cache
warm memory  → vector/full-text store
cold archive → compressed files/object storage
```

## 110. Resource optimization

Do not embed every byte repeatedly.

Use:

- content hashes;
- incremental indexing;
- cached embeddings;
- batch embedding;
- asynchronous processing.

## 111. Local-first storage

For a personal assistant, sensitive memory should preferably remain local unless the user explicitly permits remote processing.

## 112. Encryption

Sensitive memory at rest should be encrypted.

## 113. Memory process isolation

The Memory service should be isolated from arbitrary tools to reduce accidental data exposure.

## 114. Audit trail

Memory reads/writes involving sensitive information should be auditable.

## 115. Retrieval observability

The system should expose:

```text
query
candidate count
selected memories
relevance scores
latency
context contribution
```

## 116. Measuring retrieval quality

Metrics include:

```text
retrieval precision
retrieval recall
context usefulness
irrelevant-memory rate
stale-memory rate
missing-memory rate
```

## 117. Hallucination evaluation

Test whether the Brain:

- uses retrieved facts correctly;
- distinguishes uncertainty;
- respects current state;
- avoids inventing missing memories;
- handles contradictions.

## 118. Memory adversarial tests

Examples:

```text
old preference vs new explicit preference
similar project names
same person with different contexts
contradictory documents
stale tool state
missing memory
```

## 119. Context quality score

The Context Manager can estimate:

```text
coverage
relevance
authority
freshness
redundancy
```

## 120. Brain context contract

Before calling the Brain, the runtime should know:

```text
what information was included
why it was included
where it came from
what is uncertain
what was intentionally excluded
```

## 121. Memory feedback loop

After the Brain completes a task, useful new knowledge can be extracted back into Memory.

```text
Brain reasoning
 ↓
new decision/fact/procedure
 ↓
Memory candidate
 ↓
validation
 ↓
store
```

## 122. Avoid storing chain-of-thought

The Memory system should store useful conclusions, facts, decisions, and evidence—not private chain-of-thought.

## 123. Memory and autonomous behavior

Memory can influence autonomous actions only through the same policy and permission layers as explicit user requests.

Stored preference does not equal unlimited authorization.

## 124. Example

Memory says:

```text
user likes automatic email organization
```

This does not automatically authorize sending, deleting, or forwarding emails.

## 125. Memory and permissions

Permission state should live in the authorization subsystem, not merely in semantic memory.

## 126. Memory and attention

Attention can request memory retrieval when an incoming event matches stored entities, goals, or patterns.

## 127. Memory and Eye/Ear

Sensor events can create episodic memories when they are meaningful.

Example:

```text
Eye detects important document
 ↓
OCR
 ↓
semantic extraction
 ↓
Memory candidate
```

## 128. Memory and Cerebellum

Execution results can update task memory.

Example:

```text
tool failed
 ↓
TaskMemory records failure
 ↓
Brain avoids repeating same attempt
```

## 129. Memory and Goal Manager

Goals can reference memory IDs rather than copying entire historical context.

## 130. Memory and Skill Manager

New skills can store:

- capability description;
- usage conditions;
- known limitations;
- test results;
- version history.

## 131. Memory and Tool Router

Tool usage history can help select appropriate capabilities, but tool availability remains authoritative in the capability registry.

## 132. Memory architecture diagram

```text
                         ┌─────────────────────┐
                         │   CURRENT WORLD     │
                         │ user / sensors / OS │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   CONTEXT MANAGER   │
                         │ select / compress   │
                         │ validate / assemble │
                         └──────────┬──────────┘
                                    │
                          retrieve  │
                                    ▼
                    ┌────────────────────────────┐
                    │       MEMORY CORTEX        │
                    │                            │
                    │ semantic  episodic         │
                    │ procedural preference     │
                    │ project   decision        │
                    │ entity    task            │
                    └──────┬─────────┬───────────┘
                           │         │
             vector/full  │         │ structured/graph
             text index   │         │ database
                           ▼         ▼
                    ┌──────────┐  ┌────────────┐
                    │ Vector / │  │ Structured │
                    │ Search   │  │ DB / Graph │
                    └────┬─────┘  └─────┬──────┘
                         │              │
                         └──────┬───────┘
                                ▼
                         ┌───────────────┐
                         │ Reranker /    │
                         │ Query Planner │
                         └───────┬───────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │ BRAIN CONTEXT │
                         │ compact +     │
                         │ provenance    │
                         └───────┬───────┘
                                 │
                                 ▼
                           ┌───────────┐
                           │   BRAIN   │
                           └─────┬─────┘
                                 │
                                 ▼
                        new facts / decisions
                                 │
                                 ▼
                         Memory consolidation
```

## 133. Core invariants

1. Context overflow must never imply historical memory deletion.
2. Memory retrieval must not depend solely on the LLM remembering to retrieve.
3. Current authoritative state outranks stale memory.
4. Explicit user corrections outrank inferred preferences.
5. Vector search is complementary, not the entire memory architecture.
6. Important source material should retain provenance.
7. Raw historical data can remain recoverable according to retention policy.
8. Working context should remain compact.
9. Retrieval should be bounded by relevance and resource budgets.
10. Memory should distinguish fact, inference, uncertainty, and history.
11. Dynamic facts should be refreshed from authoritative sources when needed.
12. Memory does not grant permissions.
13. Memory does not automatically authorize side effects.
14. Long-running tasks should checkpoint state outside the LLM context.
15. Brain restarts must be recoverable from durable task state.
16. Memory writes should be validated and deduplicated.
17. Sensitive memory requires access control and auditing.
18. Consolidation creates derived knowledge without rewriting source history.
19. The Brain receives selected evidence, not the entire database.
20. The Memory Cortex is the assistant's long-term knowledge system; the Context Manager is its working-memory compiler.
