# Cognitive OS — Hippocampus / Memory Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

Memory is the assistant's durable knowledge and experience system. It must solve a central problem:

> **Context-window management must never be confused with deletion of memory.**

The active LLM context is a temporary working set. Long-term information lives outside the model context and is retrieved when needed.

## 2. Core principle

```text
Current conversation != entire memory

Context window = temporary workspace
Memory store = durable knowledge
Retrieval = controlled bridge between them
```

The LLM should not receive the whole database by default.

## 3. Why a memory architecture is required

A long-running assistant will accumulate:

- conversations;
- user preferences;
- projects;
- facts;
- documents;
- observations;
- decisions;
- successful and failed actions;
- routines;
- relationships between concepts;
- system experiences.

Putting all of this into every prompt would be inefficient and eventually impossible.

## 4. Memory layers

The architecture uses multiple memory types:

```text
Sensory / event buffer
        ↓
Working memory
        ↓
Episodic memory
        ↓
Semantic memory
        ↓
Procedural memory
        ↓
User preference / identity memory
        ↓
Knowledge and document memory
```

These layers have different purposes and retention policies.

## 5. Sensory/event buffer

Short-lived raw or lightly processed observations can be held temporarily:

- audio events;
- visual observations;
- application events;
- notifications;
- transient system state.

Most should expire unless promoted because they are relevant.

## 6. Working memory

Working memory contains what is needed for the current cognitive operation:

```text
current user request
active goal
relevant recent turns
retrieved memories
current plan
important evidence
pending tool results
```

It is deliberately small.

## 7. Working memory is not permanent memory

When an item leaves working memory, it may still exist in long-term stores.

Therefore:

```text
context compression
≠
memory deletion
```

## 8. Episodic memory

Episodic memory stores experiences and events:

```text
what happened
when
where/context
participants
outcome
source
confidence
```

Examples:

- a previous conversation;
- a completed project milestone;
- a tool failure;
- an important user decision.

## 9. Semantic memory

Semantic memory stores generalized knowledge:

```text
concept
fact
relationship
source
confidence
validity
```

It should not require replaying the original conversation to use a learned fact.

## 10. Procedural memory

Procedural memory represents learned ways of accomplishing tasks:

- workflows;
- tool usage patterns;
- validated procedures;
- user-approved routines.

Procedures should be versioned because they can become obsolete.

## 11. Preference memory

Preferences represent stable user choices such as:

- communication preferences;
- recurring workflow preferences;
- approved autonomy levels;
- project conventions.

Preferences should include confidence and provenance.

## 12. Knowledge/document memory

Documents can remain available as durable source material.

Instead of storing only embeddings, retain the original document or an appropriate local representation when possible.

Vectors are an index, not a replacement for source truth.

## 13. Vector database role

A vector database is useful for semantic retrieval.

It should not be treated as the entire memory architecture.

Recommended separation:

```text
source records
   ↓
metadata/index
   ↓
vector representation
```

## 14. Why vectors alone are insufficient

Embeddings can help answer:

> "What memories are semantically similar?"

They are less suitable as the sole authority for:

- exact dates;
- exact values;
- permissions;
- current state;
- source provenance;
- deterministic relationships.

Those should remain structured or source-backed.

## 15. Hybrid memory

The recommended design is:

```text
SQL/document store
      +
vector index
      +
keyword/index search
      +
relationship graph where useful
```

The retrieval layer combines these sources.

## 16. Memory object

A durable memory can conceptually contain:

```text
id
memory_type
content
summary
embedding
source
created_at
updated_at
valid_from
valid_until
confidence
importance
sensitivity
access_count
last_accessed
relationships
provenance
```

## 17. Provenance

Every important memory should identify where it came from:

```text
user statement
conversation
file
tool result
sensor
system observation
inference
```

This helps distinguish facts from assumptions.

## 18. Fact versus inference

The system should represent these separately.

```text
FACT
User explicitly stated X.

INFERENCE
The system believes X based on evidence.
```

Inferences should carry confidence and should not silently become facts.

## 19. Memory confidence

Confidence can be influenced by:

- source reliability;
- explicitness;
- repetition;
- corroboration;
- recency;
- contradiction.

Confidence is not certainty.

## 20. Contradictory memories

If new evidence conflicts with an old memory:

```text
old memory
   ↓
conflict detected
   ↓
retain provenance
   ↓
mark uncertainty
   ↓
resolve or ask user when consequential
```

Do not simply overwrite history.

## 21. Temporal validity

Facts can change.

For example:

```text
Project status = active
valid until: date
```

Later:

```text
Project status = completed
```

Both can remain historically valid for different times.

## 22. Current-state layer

Time-sensitive state should have a clearly identifiable current representation.

The assistant should not retrieve an old embedding and treat it as today's state.

## 23. Retrieval is a reasoning operation

The assistant should not blindly retrieve the nearest five vectors.

Retrieval should consider:

```text
semantic relevance
keyword relevance
recency
importance
confidence
source quality
temporal validity
goal relevance
user relevance
```

## 24. Retrieval trigger

Memory retrieval can be triggered by:

- explicit user question;
- active goal;
- unresolved reference;
- missing information;
- plan dependency;
- detected personalization need;
- contradiction resolution;
- capability/tool selection.

## 25. Retrieval should not depend entirely on LLM memory

A key design rule:

> The LLM does not need to remember that the database exists in every prompt.

The architecture itself should expose memory retrieval as a capability of the Brain.

## 26. Preventing "forgetting to search memory"

This directly addresses the concern:

> What if the LLM forgets that it should search the database?

The answer is **not** to rely on model instructions alone.

The Brain runtime should have deterministic retrieval gates for situations where memory is expected to matter.

## 27. Memory-aware query pipeline

```text
user input
   ↓
request analysis
   ↓
memory relevance detector
   ↓
retrieve if relevant
   ↓
construct evidence bundle
   ↓
LLM reasoning
```

The model can still request additional retrieval, but the architecture provides the first safety net.

## 28. Memory relevance detector

A lightweight classifier/rules engine can identify likely memory-dependent queries:

```text
"what did I decide last time?"
"continue my project"
"as we discussed"
"what are my preferences?"
"use the document I gave you"
```

It should also recognize implicit references, not only literal phrases.

## 29. Query decomposition

A complex request can generate multiple retrieval queries:

```text
current task
   ├── relevant project history
   ├── user preferences
   ├── previous decisions
   └── required technical facts
```

## 30. Retrieval planner

The Brain can decide which memory sources to query:

```text
structured DB
vector search
keyword search
document store
relationship graph
recent events
```

The retrieval planner should select the cheapest sufficient source first.

## 31. Retrieval escalation

```text
cheap structured lookup
      ↓
keyword/vector retrieval
      ↓
hybrid retrieval
      ↓
relationship traversal
      ↓
deeper multi-hop retrieval
```

This saves compute.

## 32. Memory evidence bundle

The LLM should receive a compact evidence bundle rather than a database dump.

Conceptually:

```text
Relevant memories
Sources
Confidence
Dates
Conflicts
Why retrieved
```

## 33. Evidence budget

Every reasoning task gets a memory budget.

Too much retrieved context can be as harmful as too little.

## 34. Retrieval diversity

The system should avoid returning ten nearly identical memories.

It should prefer useful diversity:

- recent event;
- older decision;
- relevant preference;
- source document.

## 35. Retrieval redundancy

Important conclusions should ideally have multiple supporting sources when available.

## 36. Source hierarchy

When sources disagree, authority can be ranked.

For example:

```text
current explicit user statement
      ↓
trusted current source
      ↓
recent validated system state
      ↓
older memory
      ↓
inference
```

The exact hierarchy is configurable by domain.

## 37. Memory write policy

Not every conversation sentence should become permanent memory.

Memory writes should be filtered by:

```text
importance
future usefulness
stability
explicit user intent
privacy/sensitivity
redundancy
```

## 38. Candidate memory

The system can first create a candidate:

```text
candidate memory
   ↓
quality/relevance check
   ↓
store or discard
```

## 39. Explicit memory request

If the user explicitly asks the assistant to remember something, that should receive high priority for storage, subject to safety/privacy constraints.

## 40. Automatic memory formation

Repeated stable information may become durable memory if policy allows.

However, automatic learning should be conservative.

## 41. Memory promotion

```text
conversation
   ↓
working memory
   ↓
candidate
   ↓
episodic record
   ↓
semantic abstraction if useful
```

## 42. Abstraction

Long histories can be summarized into higher-level semantic memories while preserving links to the underlying episodes.

Example:

```text
100 project conversations
        ↓
project history summary
        ↓
links to source episodes
```

## 43. Compression without irreversible loss

Compression should preserve a path back to source material where retention policy permits.

This allows the assistant to recover details later.

## 44. Hierarchical memory

A useful structure:

```text
raw episode
   ↓
summary
   ↓
chapter/project summary
   ↓
long-term semantic abstraction
```

## 45. Retrieval from compressed memory

If a high-level summary is insufficient, retrieval can descend:

```text
semantic summary
   ↓
project summary
   ↓
episode
   ↓
original source
```

## 46. Conversation archive

Past conversations can be retained as structured archives rather than kept in the active prompt.

This directly answers the concern about old conversations being needed years later.

## 47. Conversation indexing

Each conversation can be indexed by:

- timestamp;
- topics;
- projects;
- participants;
- decisions;
- entities;
- outcomes;
- embeddings.

## 48. Conversation summarization

Summaries should capture:

```text
what was discussed
what was decided
what remains unresolved
important facts
user preferences expressed
next steps
```

## 49. Summary provenance

A summary should link to the source conversation/segments from which it was derived.

## 50. Summary confidence

Summarization is an interpretation and can contain mistakes.

Important summaries should retain source references and confidence.

## 51. Never trust summaries blindly for exact details

When an exact historical detail matters, the system can retrieve the original source segment.

## 52. Memory decay

Some information becomes less useful over time.

Decay should normally reduce retrieval priority, not necessarily delete the memory.

## 53. Importance versus recency

A decade-old important architectural decision may be more relevant than yesterday's trivial conversation.

Therefore memory ranking should not be recency-only.

## 54. Memory retention classes

Conceptually:

```text
critical / permanent
long-term
project-lived
temporary
ephemeral
```

Retention can be user-configurable.

## 55. Forgetting

Forgetting can mean:

1. remove from working context;
2. reduce retrieval priority;
3. archive;
4. delete the source.

These are distinct operations.

## 56. User deletion

If the user asks the assistant to forget something, the system must identify all relevant representations:

```text
source
summary
embedding
derived memories
indexes
cached copies
```

and apply the configured deletion semantics.

## 57. Derived-memory deletion

Deleting a source does not automatically guarantee that every derived inference is gone unless the architecture maintains provenance links.

Therefore provenance is essential.

## 58. Memory graph

A relationship graph can connect:

```text
person
project
conversation
document
decision
goal
skill
fact
```

This is useful for multi-hop retrieval.

## 59. When a graph is useful

Graphs are especially useful for questions such as:

> "Which decisions affected the project after we changed X?"

## 60. Do not use a graph for everything

A graph introduces complexity.

Use it where relationships provide measurable retrieval value.

## 61. Entity resolution

The memory system should recognize that different references may point to the same entity.

Example:

```text
"the project"
"that assistant project"
"our OS"
```

Entity resolution should remain confidence-aware.

## 62. Temporal reasoning

Memory retrieval should support queries such as:

```text
what is true now?
what was true then?
what changed?
when did we decide this?
```

## 63. Memory-triggered retrieval

Memory can also be proactively retrieved when an active goal reaches a relevant checkpoint.

## 64. Memory and attention

Attention events can become episodic memories when they are important.

Example:

```text
important incoming email
   ↓
attention escalation
   ↓
user informed
   ↓
event recorded
```

## 65. Memory and goals

Active goals should reference relevant memories rather than copying them permanently into every context.

## 66. Memory and planning

Plans can query historical execution:

```text
Have we done this before?
What worked?
What failed?
What tools were required?
```

## 67. Learning from failures

Tool failures and unsuccessful plans can become procedural memories when they are likely to prevent repeated mistakes.

## 68. Failure memory

A failure record should include:

```text
attempt
context
failure
cause if known
resolution
confidence
```

## 69. Memory and capability acquisition

When the Brain discovers a missing skill, memory can record:

- capability gap;
- previous attempts;
- discovered solution;
- validation status.

This prevents repeatedly rediscovering the same capability.

## 70. Memory and self-knowledge

The assistant needs a separate model of its own capabilities:

```text
known capability
unknown capability
unverified capability
failed capability
```

Memory can store the history, while the capability registry stores current truth.

## 71. Memory consistency

Important current state should have a canonical source.

For example:

```text
installed skill -> capability registry
historical experience -> memory
```

Do not use an old memory to determine whether a currently installed tool exists.

## 72. Cache versus memory

Caches are disposable performance structures.

Memory is semantically meaningful durable state.

Do not confuse them.

## 73. Memory caching

Frequently accessed memories can be cached for speed.

Cache invalidation should follow source updates.

## 74. Memory security

Memory can contain highly private material.

The architecture should support:

- encryption at rest where appropriate;
- access control;
- local-only storage;
- sensitivity labels;
- audit logs;
- selective deletion.

## 75. Data minimization

Store only what is useful and permitted.

The goal is not to collect an exhaustive recording of the user's life.

## 76. Sensitive memory

Sensitive information should have stricter retention and retrieval rules.

The system should not automatically surface sensitive memories merely because they are semantically similar.

## 77. Memory access control

A memory can carry an access class:

```text
normal
restricted
private
system-only
```

The exact taxonomy is configurable.

## 78. Cross-user isolation

If the assistant supports multiple users, memory namespaces must be isolated.

No retrieval should cross user boundaries accidentally.

## 79. Local-first architecture

For the offline assistant, memory should primarily be local.

Internet access should not be required for ordinary retrieval.

## 80. Offline retrieval

When disconnected, the assistant should still be able to:

- retrieve conversations;
- retrieve preferences;
- retrieve local documents;
- access local semantic indexes;
- continue local goals.

## 81. Online augmentation

When internet access exists, external information can be added as a separate source.

The system should distinguish:

```text
local memory
external current information
```

## 82. External knowledge should not silently become personal memory

A web result should not automatically become a user fact.

It should retain its external source and validity.

## 83. Memory update after online research

If online information is useful, store it as:

```text
external knowledge record
source URL/domain
retrieval date
confidence
```

rather than as an unexplained permanent fact.

## 84. Hallucination prevention through memory

Retrieved evidence should be explicitly labeled.

The Brain can require evidence for claims where appropriate.

## 85. Evidence-required mode

For high-consequence tasks, the Brain can require:

```text
claim
→ supporting memory/source
→ confidence
```

before producing an answer.

## 86. Memory-aware uncertainty

If retrieval returns conflicting or weak evidence, the assistant should preserve uncertainty instead of inventing a resolution.

## 87. Retrieval failure

If expected memory cannot be found:

```text
not found
   ↓
try alternate retrieval strategy
   ↓
check archives/source records
   ↓
if still unavailable -> say uncertain
```

## 88. No-result honesty

The system must never interpret:

> "memory search returned nothing"

as:

> "the event never happened."

## 89. Memory search diagnostics

For debugging, the system can record:

```text
query
sources searched
results
ranking
filters
why selected
```

Sensitive content should be handled according to privacy policy.

## 90. Retrieval loops

The Brain should avoid repeatedly querying the same memory store without new information.

A retrieval budget and query deduplication mechanism should exist.

## 91. Memory context construction

A context builder should assemble:

```text
user request
active goal state
recent conversation
retrieved memories
tool results
constraints
```

in a predictable structure.

## 92. Context prioritization

Not all retrieved memories deserve equal prompt space.

Rank by:

```text
direct relevance
confidence
authority
recency when relevant
importance
```

## 93. Context compression

If the evidence bundle is too large:

```text
rank
↓
remove redundancy
↓
summarize lower-priority evidence
↓
retain citations/provenance
```

## 94. Context budget ownership

The Memory subsystem should provide an evidence budget to the Brain rather than allowing retrieval to consume the entire context window.

## 95. Context-window overflow

If context becomes full:

```text
working context
   ↓
compress low-priority history
   ↓
retain active goal + critical evidence
   ↓
archive conversation segment
   ↓
continue
```

The archived information remains retrievable.

## 96. Conversation continuation

When a conversation spans many sessions, a session summary plus historical archive allows continuity without injecting every previous message.

## 97. Session boundaries

At the end of a session, the system can create:

```text
session summary
important decisions
open tasks
new memories
```

## 98. Restart recovery

After power loss or restart, the assistant should restore:

- active goals;
- pending actions;
- checkpoints;
- important recent context;
- scheduled tasks;
- memory indexes.

## 99. Transactional writes

Critical memory and goal updates should be persisted atomically where possible.

A power cut should not leave half-written state.

## 100. Memory indexing lifecycle

```text
write record
   ↓
validate
   ↓
index
   ↓
embed if useful
   ↓
relationship extraction if useful
```

## 101. Embedding strategy

Embeddings can be generated locally when possible.

If an external embedding service is used, privacy and offline fallback must be considered.

## 102. Model-independent memory

Memory representation should not depend on one particular LLM.

The assistant should be able to replace the Brain model without losing its accumulated memory.

## 103. Versioning

Memory schemas should be versioned.

Model-generated summaries should record the generation model/version where useful.

## 104. Re-embedding

If the embedding model changes, memories can be re-embedded in the background.

The original source representation remains authoritative.

## 105. Memory migration

Schema migrations should preserve provenance and identifiers.

## 106. Retrieval model independence

A future retrieval model should be able to operate over existing structured memories and rebuild indexes.

## 107. Memory health

The system should monitor:

- index health;
- corruption;
- stale embeddings;
- orphaned memories;
- duplicate memories;
- failed writes;
- storage growth.

## 108. Deduplication

Repeated identical or near-identical memories should be merged or linked when appropriate.

Never deduplicate away meaningful temporal differences.

## 109. Memory consolidation

During low-resource periods, the system can consolidate:

```text
episodes
 ↓
patterns
 ↓
semantic knowledge
```

This is analogous to offline consolidation rather than active-context reasoning.

## 110. Consolidation scheduling

Consolidation should be:

- low priority;
- cancellable;
- resource bounded;
- preferably performed when the user is not actively interacting.

## 111. Sleep-like maintenance

The architecture may include scheduled maintenance windows where it:

- summarizes old sessions;
- detects contradictions;
- rebuilds indexes;
- cleans stale caches;
- checks memory integrity.

This is an engineering analogy, not a claim of biological equivalence.

## 112. Memory quality scoring

Memories can be scored using:

```text
importance
confidence
future usefulness
source quality
retrieval value
redundancy
```

## 113. Forgetting candidate selection

Low-value memories may be archived or deleted according to policy when storage limits require it.

## 114. Storage tiers

A practical implementation can use:

```text
hot storage
warm storage
cold archive
```

## 115. Hot memory

Frequently used current memories live in fast local storage/cache.

## 116. Warm memory

Project and long-term memories remain locally indexed but need retrieval.

## 117. Cold archive

Older raw conversations/documents can move to lower-cost local storage while remaining recoverable.

## 118. Memory budget

Storage limits should trigger consolidation and tiering before destructive deletion.

## 119. User inspection

The user should eventually be able to ask:

```text
What do you remember about X?
Why do you believe X?
Where did you learn X?
Forget X.
```

The system should answer from structured memory metadata.

## 120. Memory correction

The user can correct a memory:

```text
Old: preference X
New: preference Y
```

The system should retain provenance/history as appropriate.

## 121. Memory auditability

Important memory changes should have an audit trail:

```text
created
updated
superseded
deleted
source
actor
```

## 122. Avoiding self-reinforcing hallucinations

A generated answer must not automatically become memory merely because the assistant said it.

Self-generated claims require stronger provenance before promotion.

## 123. Tool-result memory

Tool results can be stored when they have future value.

Examples:

- installed package state;
- discovered API behavior;
- validated file locations.

Current machine state should still be checked through the authoritative tool when necessary.

## 124. Memory of external actions

When the assistant performs an action, store the outcome:

```text
action
when
resource
result
confirmation/status
```

## 125. Memory and self-correction

When the assistant discovers that an old belief was wrong, it should:

```text
identify source
mark old belief obsolete
store correction
retain provenance
```

## 126. Confidence recalibration

Repeated successful predictions can increase confidence in learned procedural patterns, but confidence should never become absolute merely from repetition.

## 127. Memory-triggered personalization

When a user asks for something related to an existing project, the retrieval system can automatically bring in:

- relevant decisions;
- preferred conventions;
- previous implementation constraints;
- known failures.

## 128. Memory should support creativity

Retrieval should not only search exact facts.

It can also retrieve related ideas, prior designs, patterns and experiments when the user asks for creative or hypothetical work.

## 129. Memory and design work

For the assistant's ability to design systems, memory can supply:

```text
past architecture decisions
user preferences
known constraints
previous failed designs
validated components
```

This allows new designs to build on prior reasoning without copying everything into context.

## 130. Memory and autonomous initiative

The Goal Manager can query memory before creating proactive goals:

```text
Has this already been done?
Was it rejected before?
Is this a known recurring task?
Did the user explicitly dislike this behavior?
```

## 131. Memory and habit learning

Habit inference should query historical behavior rather than rely only on the current session.

## 132. Memory and attention

Historical relevance can increase the salience of a new event.

Example:

```text
new email about active project
      ↓
memory recognizes project importance
      ↓
attention score increases
```

## 133. Cross-modal memory

A single event may combine:

```text
audio
visual
text
system metadata
```

The memory system can store one episode with links to multiple modalities.

## 134. Example cross-modal episode

```text
Episode
  timestamp
  user speech transcript
  visual observation
  application state
  assistant action
  outcome
```

## 135. Raw media retention

Raw audio/video should not necessarily be stored forever.

Retention can be shorter than derived textual/semantic memories, subject to user policy.

## 136. Sensor-derived memory

Derived observations should retain their confidence and sensor source.

## 137. Memory of "who said what"

Speaker attribution should be stored when reliable.

If uncertain, represent uncertainty rather than assigning an identity incorrectly.

## 138. Memory query examples

```text
"What did we decide about the architecture?"
```

→ episodic + semantic retrieval.

```text
"What are my preferences for the assistant?"
```

→ preference memory.

```text
"Continue the project."
```

→ active goal + project history + recent decisions.

```text
"What did that email say last month?"
```

→ event/document archive + temporal filtering.

## 139. Retrieval failure escalation

For a high-value historical question:

```text
semantic retrieval
↓
keyword search
↓
temporal filtering
↓
archive search
↓
source inspection
```

## 140. Memory and model hierarchy

Small models can perform:

- classification;
- memory relevance detection;
- summarization of simple segments;
- duplicate detection.

Larger models can perform:

- complex abstraction;
- contradiction reasoning;
- multi-hop retrieval planning;
- difficult semantic consolidation.

## 141. Resource optimization

Memory operations should be mostly deterministic and local.

The expensive Brain should only be invoked when semantic reasoning is actually required.

## 142. Memory write batching

Embedding/index operations can be batched during idle periods.

## 143. Memory retrieval caching

Frequently used project context can be cached, but cache entries must have invalidation rules.

## 144. Memory consistency versus speed

For current-state questions, correctness should take precedence over cache speed.

## 145. Memory transaction boundaries

Goal state, action outcome and critical memory updates can be committed together when they represent one logical event.

## 146. Disaster recovery

The memory subsystem should support:

- backups;
- integrity checks;
- export;
- restore;
- versioned schema migration.

## 147. Local-first backup

Backups should preferably remain local unless the user explicitly configures external storage.

## 148. Exportability

The user's memories should not be trapped inside one LLM provider.

Use portable structured formats where practical.

## 149. Model replacement

Changing:

- Brain LLM;
- embedding model;
- summarization model;
- retrieval model

must not require losing the user's accumulated history.

## 150. Final architecture

```text
                         MEMORY SYSTEM
                              |
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
   WORKING MEMORY       LONG-TERM MEMORY      SOURCE ARCHIVE
          |                   |                   |
          |        +----------+----------+        |
          |        |          |          |        |
          |        v          v          v        |
          |     EPISODIC   SEMANTIC  PROCEDURAL   |
          |        |          |          |         |
          |        +----------+----------+         |
          |                   |                    |
          |              PREFERENCE               |
          |                   |                    |
          +-------------------+--------------------+
                              |
                       RETRIEVAL ENGINE
                              |
          +-------------------+-------------------+
          |                   |                   |
      structured          keyword             vector
        search             search             search
          |                   |                   |
          +-------------------+-------------------+
                              |
                       RANK / FILTER
                              |
                  provenance + confidence
                              |
                       evidence budget
                              |
                              v
                     CONTEXT CONSTRUCTOR
                              |
                              v
                         BRAIN / LLM
```

## 151. Final principles

1. **The context window is not memory.**
2. **Removing information from active context does not imply deleting it.**
3. **Old conversations can remain in a searchable archive for years.**
4. **Vector search is an index, not the sole source of truth.**
5. **Structured state and source documents remain authoritative where exactness matters.**
6. **Every important memory should have provenance.**
7. **Facts and inferences must be distinguishable.**
8. **Current state must not be inferred from stale memories when an authoritative source exists.**
9. **Memory retrieval should be partly architectural/deterministic so the LLM cannot simply forget to use memory.**
10. **Retrieval should be relevance-driven and budgeted.**
11. **Compression should preserve paths back to source information when retention permits.**
12. **Memory decay should normally affect retrieval priority before deletion.**
13. **User deletion must account for derived representations and provenance.**
14. **Self-generated hallucinations must not automatically become memories.**
15. **Memory must survive LLM replacement.**
16. **Offline memory retrieval remains available without internet.**
17. **Memory is durable state; cache is disposable acceleration.**
18. **The assistant should be able to recover forgotten details without flooding its active context.**

## 152. Key architectural answer

The assistant does **not** need to remember everything in its active mind.

It needs a reliable mechanism for knowing when memory may matter, retrieving the appropriate evidence, checking its provenance and confidence, and placing only the necessary information into working context.

That gives the system a much closer computational analogue to human memory:

```text
Experience
   ↓
Encoding
   ↓
Consolidation
   ↓
Long-term storage
   ↓
Retrieval when relevant
   ↓
Working memory
   ↓
Reasoning
   ↓
Updated experience
```

The critical difference is that our architecture should make this process **observable, deterministic where possible, recoverable, and user-controlled** rather than relying on an LLM to remember that it should remember.