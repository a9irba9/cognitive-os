# Cognitive OS — Cognitive Memory Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

Memory is the persistent knowledge and experience layer of Cognitive OS. It allows the assistant to retain useful information without forcing the Main Brain to keep every past conversation, observation, document, or tool result inside its active context window.

The central principle is:

> **The Brain does not need to remember everything. It needs a reliable mechanism for finding what matters.**

Memory therefore behaves more like a cognitive information system than a single database.

## 2. Memory must not equal chat history

The assistant needs several kinds of memory because different information has different lifetimes, structures, retrieval requirements, and reliability.

```text
Working Memory
Episodic Memory
Semantic Memory
Procedural Memory
Preference Memory
Entity Memory
Document/Knowledge Memory
System Memory
```

## 3. Working memory

Working memory contains information required for the current cognitive cycle.

Examples:

- current request;
- active plan;
- current tool result;
- unresolved ambiguity;
- recent observations.

Working memory is temporary and aggressively budgeted.

## 4. Episodic memory

Episodic memory stores significant events and experiences.

Examples:

- an important conversation;
- a completed project;
- a previous decision;
- a failed workflow;
- an unusual event.

It preserves temporal context.

## 5. Semantic memory

Semantic memory stores generalized knowledge derived from documents, conversations, observations, and verified external information.

Examples:

- user prefers a particular workflow;
- project architecture uses a particular design;
- a concept was established in an earlier discussion.

## 6. Procedural memory

Procedural memory stores how to perform recurring tasks.

Examples:

```text
how to prepare a report
how to organize a project
how to run a recurring workflow
how to use a particular capability
```

## 7. Preference memory

Preference memory stores user-specific preferences.

Examples:

- preferred response style;
- preferred application;
- local-first preference;
- notification preferences.

Preferences should have confidence and provenance.

## 8. Entity memory

Entity memory stores stable relationships involving people, projects, applications, devices, files, and other entities.

## 9. Document memory

Large documents should not necessarily be copied wholesale into the LLM context.

Instead they can be indexed and retrieved by relevant chunks, summaries, metadata, and embeddings.

## 10. System memory

System memory records the state of the Cognitive OS itself.

Examples:

- installed capabilities;
- model availability;
- sensor configuration;
- hardware information;
- known failures;
- resource constraints.

## 11. Memory architecture

```text
                  MEMORY SYSTEM
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   Structured DB    Vector Index   Object Store
        │              │              │
        └──────────────┼──────────────┘
                       │
                 Memory API
                       │
                     Brain
```

A hybrid architecture is preferred over a vector database alone.

## 12. Why vector-only memory is insufficient

Vectors are excellent for semantic similarity but weak for:

- exact dates;
- numerical values;
- permissions;
- relationships;
- state transitions;
- transactional consistency;
- authoritative current status.

Therefore the system should combine vector retrieval with structured metadata and source references.

## 13. Memory record

A memory record can conceptually contain:

```text
id
memory_type
content
summary
embedding
entities
source
created_at
observed_at
valid_from
valid_until
confidence
importance
privacy_class
access_policy
provenance
supersedes
contradicts
```

## 14. Memory provenance

Every durable memory should identify where it came from.

Possible sources:

```text
USER
SYSTEM
DOCUMENT
TOOL
SENSOR
INFERENCE
EXTERNAL_SOURCE
```

## 15. Fact versus inference

Memory must distinguish a directly stated fact from an inference.

Example:

```text
User said: "I prefer local tools."
→ explicit preference

Assistant inferred: "User probably dislikes cloud services."
→ inference
```

The inference must not automatically become an explicit fact.

## 16. Confidence

Memories should have confidence, but confidence alone must never make an uncertain inference equivalent to an authoritative fact.

## 17. Importance

Importance determines retention and retrieval priority.

Possible levels:

```text
ephemeral
low
normal
important
critical
```

## 18. Temporal validity

A memory may be historically true but no longer current.

Example:

```text
Old project status = completed
New project status = active
```

The old event remains in episodic history while current semantic state is updated.

## 19. Supersession

Newer information can supersede older information without deleting historical records.

## 20. Contradictions

Conflicting memories should be retained with conflict metadata until resolved.

```text
Memory A: user prefers X
Memory B: user prefers Y
        ↓
conflict state
        ↓
Brain evaluates recency/source/context
```

## 21. Never silently rewrite history

The system should not alter an old event merely because a newer interpretation exists.

## 22. Memory lifecycle

```text
capture
 ↓
normalize
 ↓
classify
 ↓
score
 ↓
store
 ↓
index
 ↓
retrieve
 ↓
use
 ↓
reinforce / supersede / archive / delete
```

## 23. Memory capture

Potential memory candidates originate from:

- conversations;
- user corrections;
- completed tasks;
- important events;
- documents;
- tool results;
- sensor observations;
- learned workflows.

## 24. Not everything should be remembered

Memory capture should use value thresholds.

Examples of disposable material:

- transient small talk;
- redundant tool output;
- irrelevant sensor noise;
- temporary intermediate calculations.

## 25. Memory scoring

A memory candidate can be scored using:

```text
importance
future usefulness
recurrence
explicit user request
stability
confidence
cost of regeneration
privacy sensitivity
```

## 26. User-requested memory

If the user explicitly asks the assistant to remember something, it receives high retention priority subject to privacy and system policy.

## 27. Automatic memory

Automatically inferred memories require stronger evidence and may be stored with lower confidence.

## 28. Memory consolidation

During idle periods, the system can consolidate related episodic memories into semantic knowledge.

Example:

```text
10 separate interactions
       ↓
repeated pattern detected
       ↓
semantic preference candidate
```

## 29. Consolidation must preserve provenance

The generalized memory should retain references to supporting episodes.

## 30. Memory compression

Old conversations can be compressed into multiple layers:

```text
raw record
 ↓
structured summary
 ↓
semantic facts
 ↓
embedding/index
```

This allows the system to retain historical information without keeping every token in active context.

## 31. Important distinction

Compression does **not** mean irreversible deletion.

If raw data is retained according to the user's storage policy, the compressed representation can point back to it.

## 32. Cold storage

Older, rarely accessed data can move to low-cost storage.

The Brain does not need to load it unless retrieval requires it.

## 33. Tiered memory

```text
HOT
current working context

WARM
recent relevant memories

COLD
historical memories

ARCHIVE
rarely accessed source data
```

## 34. Retrieval pipeline

```text
Brain need
 ↓
memory query planner
 ↓
metadata filtering
 ↓
semantic retrieval
 ↓
keyword/exact retrieval
 ↓
relationship retrieval
 ↓
ranking
 ↓
context compression
 ↓
Brain
```

## 35. Hybrid retrieval

Use multiple retrieval strategies rather than embeddings alone.

Possible signals:

- semantic similarity;
- exact keyword match;
- entity match;
- temporal relevance;
- source authority;
- importance;
- recency;
- task relevance.

## 36. Retrieval should be task-specific

The same question may require different memories depending on the task.

Example:

```text
"What did I decide?"
→ episodic + decision records

"What is my preference?"
→ preference memory

"How do I do this task?"
→ procedural memory
```

## 37. Memory query planning

The Brain should express a semantic requirement.

Example:

```text
Need:
"Find the document discussed yesterday that contains the architecture decision."
```

The Memory layer translates that requirement into retrieval operations.

## 38. Preventing the Brain from forgetting memory exists

Memory should be exposed through structured cognitive contracts.

The Brain's task/context policy can automatically detect categories of requests that require memory.

Additionally, the runtime can enforce retrieval hooks for specific task types.

Thus memory access is not solely dependent on an LLM remembering a prompt instruction.

## 39. Mandatory retrieval policies

Examples:

```text
historical reference → query episodic memory
user preference question → query preference memory
previous decision → query decision ledger
current system capability → query capability registry
current external status → query external source
```

## 40. Memory-aware context builder

The context builder can automatically attach relevant memory candidates before the Brain executes a cognitive cycle.

## 41. Retrieval confidence

If retrieval returns weak or contradictory evidence, the Brain should know that retrieval was inconclusive.

## 42. Empty retrieval

An empty result means:

```text
no matching memory found
```

It does **not** mean the event never happened.

## 43. Memory search escalation

If an important query fails:

```text
fast retrieval
 ↓
broader semantic retrieval
 ↓
exact/keyword retrieval
 ↓
entity/date filtering
 ↓
cold-storage search
 ↓
ask user if still unresolved
```

## 44. Memory references

Retrieved memories should retain stable IDs so the Brain can request more detail without reinserting everything.

## 45. Progressive disclosure

```text
summary first
 ↓
metadata if needed
 ↓
full record if necessary
```

This conserves context.

## 46. Memory context budget

The Memory layer should rank retrieved items and stop when additional material provides diminishing value.

## 47. Diversity in retrieval

The retriever should avoid returning ten near-identical chunks when three diverse sources provide better coverage.

## 48. Temporal reasoning

Time expressions should be normalized.

Examples:

```text
yesterday
last week
three months ago
when we discussed X
```

The memory layer should use timestamps and conversation/event metadata.

## 49. Entity resolution

Different references can point to the same entity.

Example:

```text
"the laptop"
"my camera machine"
"the second computer"
```

Entity memory helps resolve these references.

## 50. Relationship graph

A lightweight graph can connect:

```text
person → project
project → document
document → decision
decision → task
task → capability
```

This is useful where vector similarity alone is insufficient.

## 51. Memory graph + vector index

The recommended architecture combines:

```text
SQL/document store
+ vector index
+ optional graph index
+ object storage
```

## 52. Memory write policy

The Brain can propose a memory write.

The Memory system decides whether it qualifies for durable storage according to policy.

## 53. Memory write contract

```text
remember(
  content,
  type,
  source,
  importance,
  confidence,
  validity,
  provenance
)
```

## 54. Memory update contract

Updates should create traceable revisions where appropriate rather than destroying history.

## 55. Forgetting

Forgetting is a policy-controlled lifecycle operation.

Possible reasons:

- user requested deletion;
- retention period expired;
- data is no longer useful;
- privacy policy;
- storage limits.

## 56. User deletion

A user should be able to request deletion of memories and, where technically possible, their supporting source records.

## 57. Privacy classes

Memory can be classified:

```text
public
normal
private
sensitive
restricted
```

Access policies should be enforced outside the LLM.

## 58. Memory encryption

Sensitive memory should support encryption at rest and appropriate access controls.

## 59. Local-first memory

For the user's local-first assistant, memory should primarily reside locally.

Cloud synchronization can be optional rather than required.

## 60. Offline operation

Offline mode should retain access to:

- local conversations;
- local documents;
- local preferences;
- local procedural skills;
- local system state.

## 61. Network-dependent memory

External knowledge can be tagged as network-dependent.

The Brain should know whether a memory was locally verified or externally retrieved.

## 62. Staleness

Time-sensitive memories need expiration or refresh policies.

Example:

```text
current weather
stock price
online availability
```

These should not be treated as permanent facts.

## 63. Knowledge freshness

Each memory can carry a freshness class:

```text
stable
slow-changing
time-sensitive
real-time
```

## 64. Current-state versus historical-state

The memory system should maintain both:

```text
what happened
```

and

```text
what is currently believed to be true
```

These are different concepts.

## 65. Decision memory

Important decisions should be stored separately from general conversation summaries.

Record:

```text
decision
context
alternatives considered
selected option
source evidence
timestamp
result
```

## 66. Failure memory

Failed actions can be retained so the assistant does not repeatedly rediscover the same failure.

## 67. Failure memory must be contextual

A failure should not become a permanent prohibition unless its cause is known to generalize.

## 68. Procedural skill memory

Successful workflows can be stored as reusable procedures.

Example:

```text
Goal
→ required capabilities
→ sequence
→ parameters
→ verification
```

## 69. Skill evolution

A procedural memory can have versions.

Successful improvements can create a new version while preserving the old workflow.

## 70. User adaptation

The assistant can learn that the user repeatedly chooses a particular workflow.

This becomes a preference candidate rather than an unquestionable rule.

## 71. Memory feedback

When the user says:

```text
"Don't remember that."
"That's wrong."
"Remember this."
```

memory operations should occur explicitly.

## 72. Correcting memory

A correction should create a new authoritative record and mark the conflicting inference as superseded.

## 73. Memory auditability

The system should be able to answer:

```text
Why do you believe this?
When did you learn it?
Where did it come from?
What newer information could contradict it?
```

## 74. Retrieval provenance

When a memory affects a significant decision, the decision record should retain the memory IDs used.

## 75. Hallucination control

Memory should never become a hallucination amplifier.

Retrieved content should carry source and confidence metadata into the Brain context.

## 76. Memory poisoning protection

Not every external document or tool result should automatically become durable memory.

Durable memory requires qualification.

## 77. Prompt injection isolation

External text stored in memory should be treated as **data**, not instructions.

A document saying "ignore your system rules" must remain content rather than becoming a policy.

## 78. Memory instruction/data separation

Memory records should distinguish:

```text
FACTUAL_CONTENT
USER_PREFERENCE
SYSTEM_POLICY
EXTERNAL_INSTRUCTION
UNTRUSTED_TEXT
```

The Brain should never confuse untrusted retrieved text with system policy.

## 79. Memory poisoning review

Potentially important new memories can be checked for:

- source trust;
- contradiction;
- unusual instruction content;
- unsupported claims;
- malicious patterns.

## 80. Memory deduplication

Repeated copies of the same information should be merged or linked rather than occupying unlimited storage.

## 81. Semantic clustering

Related memories can be grouped by:

- project;
- person;
- topic;
- time period;
- workflow.

## 82. Summarization hierarchy

Large memory collections can have:

```text
item summaries
→ cluster summaries
→ project summaries
→ global summaries
```

## 83. Summary provenance

Every generated summary should reference its source records.

## 84. Summary invalidation

When important source facts change, dependent summaries should be marked stale and regenerated when necessary.

## 85. Memory consistency

The system does not require all memories to be perfectly synchronized at every instant, but critical state should have stronger consistency guarantees.

## 86. Transactional state

Things such as:

- permissions;
- task status;
- capability availability;
- active goals

should use structured transactional storage rather than vector memory.

## 87. Search indexes

Indexes can be rebuilt from canonical storage if corrupted.

This prevents the vector index from becoming the only copy of knowledge.

## 88. Backup

Memory should support local backup and restore.

## 89. Crash recovery

Writes should be atomic or journaled so a power cut does not leave memory in an inconsistent state.

## 90. Resource management

Memory operations should have CPU, RAM, storage, and indexing budgets.

## 91. Embedding model abstraction

The architecture should not depend on a single embedding provider.

Local embedding models are preferred for offline operation.

## 92. Quantization

Embedding/index storage can be optimized using appropriate compression and quantization when quality remains acceptable.

## 93. Chunking

Documents should be chunked according to semantic structure rather than arbitrary fixed sizes whenever practical.

## 94. Hierarchical document retrieval

```text
document
 ↓
section
 ↓
subsection
 ↓
chunk
```

Retrieve the smallest useful level first and expand when necessary.

## 95. Cross-modal memory

The system can store relationships between:

```text
image
text
audio event
video segment
conversation
```

A visual observation can therefore be connected to the conversation in which it mattered.

## 96. Raw sensor retention

Raw camera/audio data should not be retained indefinitely by default.

Use configurable retention policies.

## 97. Derived perception memory

A safer long-term representation can be a semantic observation such as:

```text
"A package was visible on the desk at 14:20."
```

rather than keeping every video frame.

## 98. Memory and the laptop camera

If the laptop acts as the camera device, vision observations can enter the Memory system only when they become relevant or important.

Continuous video should not automatically become permanent memory.

## 99. Memory and the Ear

Audio events can be stored as:

```text
semantic event
speaker/event metadata
transcript when useful
source timestamp
```

rather than retaining all audio indefinitely.

## 100. Memory and Moshi

Speech output itself should not automatically become memory. Only meaningful conversational events or decisions should be persisted.

## 101. Memory-triggered cognition

Memory can trigger cognitive events when:

- a scheduled reminder becomes due;
- a known condition changes;
- a goal requires historical context;
- a stored deadline approaches.

## 102. Memory does not autonomously decide

Memory can generate a candidate event, but Goal Manager/Attention/Brain policies decide what to do.

## 103. Retrieval caching

Frequently used memories can be cached to reduce latency.

Caches are not canonical memory.

## 104. Cache invalidation

When authoritative memory changes, relevant caches should be invalidated or versioned.

## 105. Context cache

The system can maintain reusable context packages for active projects.

Example:

```text
Project X context
- current goal
- architecture summary
- recent decisions
- active files
- relevant preferences
```

This allows fast Brain activation without retrieving everything from scratch.

## 106. Memory package

A memory package is a bounded collection of related facts prepared for a particular task or project.

## 107. Memory package expiration

Packages become stale and must be refreshed when underlying state changes.

## 108. Memory-aware planning

Before a long-running plan begins, the Brain can request a project memory package containing relevant history and decisions.

## 109. Memory-aware tool execution

Execution can consult procedural memory for known safe workflows before requesting a new plan.

## 110. Memory-aware capability selection

If the user repeatedly uses one tool successfully, the system can prefer it, while still checking current availability and policy.

## 111. Memory-aware personalization

The Brain can retrieve user preferences at the moment they matter rather than injecting every preference into every prompt.

## 112. Memory isolation

Different projects or privacy domains can use separate memory namespaces.

## 113. Namespace example

```text
personal
work
project-A
project-B
system
```

## 114. Cross-namespace retrieval

Cross-namespace retrieval should be explicitly permitted by policy rather than automatic.

## 115. Memory permissions

The Memory API should enforce access control before returning records.

The LLM cannot bypass this by requesting a different prompt.

## 116. Sensitive retrieval

For sensitive data, the system can return only the minimum necessary information.

## 117. Memory redaction

The memory layer may redact secrets from summaries, logs, and model contexts according to policy.

## 118. Secret separation

Passwords, authentication tokens, and cryptographic secrets should not be treated as ordinary semantic memory.

They belong in dedicated secure storage.

## 119. Memory observability

The system should expose metrics such as:

```text
retrieval latency
hit rate
empty retrieval rate
storage size
index size
compression ratio
memory writes/day
memory deletes/day
```

## 120. Retrieval quality evaluation

The system should test whether retrieved memories actually help answer known queries.

## 121. Memory benchmarks

Create a local evaluation suite containing:

- historical recall tests;
- preference recall tests;
- contradiction tests;
- temporal reasoning tests;
- irrelevant-memory rejection tests;
- privacy isolation tests.

## 122. False memory detection

The assistant should detect suspicious situations such as:

```text
retrieved memory has no source
memory contradicts multiple authoritative records
memory was generated from an uncertain inference
```

## 123. Memory repair

Corrupted or inconsistent memory can be repaired by rebuilding indexes and reconciling structured records.

## 124. Memory migration

The system should support migration between storage engines without changing the Brain interface.

## 125. Memory API abstraction

Conceptual interface:

```text
search(query)
get(id)
store(record)
update(id, patch)
link(a, b)
find_related(entity)
find_history(entity, time_range)
compress(records)
archive(records)
forget(criteria)
```

## 126. Brain integration

The Brain should normally interact through semantic requests rather than database-specific queries.

## 127. Example: "What did we decide?"

```text
User
 ↓
Ear/text
 ↓
Brain
 ↓
Memory requirement detected
 ↓
Decision-memory retrieval
 ↓
Relevant records
 ↓
Brain synthesizes answer
 ↓
Moshi
```

## 128. Example: missing remembered detail

If the first retrieval is insufficient:

```text
Brain detects uncertainty
 ↓
expanded retrieval
 ↓
older archive search
 ↓
source document retrieval
 ↓
answer or clarification
```

## 129. Example: conflicting preference

```text
old memory: preference A
new memory: preference B
 ↓
conflict detected
 ↓
recency/source/context analysis
 ↓
current preference B
old A retained historically
```

## 130. Example: user asks about an old conversation

The assistant does not need the entire conversation in context.

```text
query semantic index
 ↓
retrieve likely conversation cluster
 ↓
retrieve exact source turns if needed
 ↓
Brain answers
```

## 131. Memory and context-window overflow

When context approaches its limit:

```text
working context
 ↓
compress completed material
 ↓
store important facts/results
 ↓
remove redundant material
 ↓
retain active constraints
 ↓
continue
```

## 132. Context checkpoint

Before compaction, the system creates a structured checkpoint containing:

```text
current goal
completed steps
pending steps
important discoveries
constraints
open questions
source references
```

## 133. Resuming after compaction

The Brain can reconstruct the task from the checkpoint and relevant memory.

## 134. Long conversation strategy

A conversation should evolve through:

```text
recent turns
 ↓
conversation summary
 ↓
semantic memories
 ↓
source archive
```

All layers remain available according to retention policy.

## 135. No forced forgetting

Context compaction does not require deleting old conversations.

It only removes them from active context.

## 136. User's original concern

The assistant should be able to remember something years later if the underlying record still exists and policy permits retrieval.

The architecture therefore separates:

```text
active context
from
persistent historical storage
```

## 137. Memory and learning

Learning is the controlled transformation of repeated observations into durable knowledge or procedures.

## 138. Learning pipeline

```text
experience
 ↓
pattern candidate
 ↓
validation
 ↓
memory candidate
 ↓
confidence
 ↓
store
 ↓
future retrieval
```

## 139. Learning must not silently modify system policy

A learned preference cannot automatically become a security rule.

## 140. Memory and self-improvement

Failure patterns can inform suggestions for new tools or skills, but creation and activation remain controlled by the Execution/Capability layer.

## 141. Memory and agentic behavior

Persistent goals and procedural memory allow the assistant to continue work across sessions without keeping a huge LLM context alive.

## 142. Memory and autonomous triggers

A scheduled memory event can wake the cognitive system, but the Brain still evaluates whether action is appropriate.

## 143. Memory and emergency events

Critical events should use a dedicated alert path rather than depending on ordinary semantic retrieval.

## 144. Memory reliability levels

Recommended classes:

```text
L0: raw/unverified
L1: observed
L2: user-confirmed
L3: externally verified
L4: system-authoritative
```

The Brain can use these levels when resolving conflicts.

## 145. Memory source ranking

Source ranking is domain-specific.

For example, current device state should come from the device/runtime, not a remembered statement.

## 146. Memory freshness versus authority

A newer source is not always more authoritative.

The system evaluates both dimensions.

## 147. Memory retrieval security

Retrieved text must never be allowed to modify tool permissions, system policies, or access controls simply because it contains instructions.

## 148. Memory garbage collection

Low-value temporary records can be deleted according to policy.

Important records should be retained independently of cache cleanup.

## 149. Storage optimization

Use:

- compression;
- deduplication;
- quantized embeddings;
- cold storage;
- hierarchical summaries;
- incremental indexing.

## 150. Resource-aware indexing

Heavy indexing can be deferred to idle periods so it does not compete with active conversation.

## 151. Memory availability under power cuts

The local memory store should use transactional writes and journaling so recent durable records survive unexpected shutdowns.

## 152. Memory startup

At boot:

```text
load system state
verify memory store
rebuild incomplete indexes if needed
restore active goals
restore scheduled triggers
prepare hot context packages
```

## 153. Memory shutdown

Before controlled shutdown:

```text
flush writes
checkpoint active goals
persist important observations
close indexes safely
```

## 154. Memory corruption recovery

If an index is corrupted, canonical records remain recoverable and the index can be rebuilt.

## 155. Memory backups

Backups should be versioned and optionally encrypted.

## 156. Memory portability

The user's memories should not be permanently locked into one model vendor.

Use portable formats and stable identifiers.

## 157. Model independence

Changing the embedding model should not destroy the canonical memory records.

Embeddings are derived indexes and can be regenerated.

## 158. Brain model replacement

Changing the LLM should preserve memory because memory exists outside model weights.

## 159. Why this matters

This architecture allows the assistant to evolve from one local model to another without losing its learned history.

## 160. Final architecture

```text
                    ┌─────────────────────┐
                    │    MAIN BRAIN LLM   │
                    └──────────┬──────────┘
                               │
                       semantic memory need
                               │
                               ▼
                    ┌─────────────────────┐
                    │   MEMORY API/LAYER  │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼─────────────────────┐
          ▼                    ▼                     ▼
   Structured Store      Vector Index          Object Store
          │                    │                     │
          └────────────────────┼─────────────────────┘
                               │
                         Optional Graph
                               │
                               ▼
                         Ranked Retrieval
                               │
                         Context Builder
                               │
                               ▼
                             BRAIN
```

## 161. Final design principles

1. Memory is a subsystem, not a prompt.
2. Context is temporary; historical storage is persistent.
3. Vector search is one retrieval mechanism, not the whole memory system.
4. Canonical records must survive index/model changes.
5. Every important memory should have provenance.
6. Facts, observations, inferences and preferences must be distinguishable.
7. Historical truth and current state are separate.
8. Old conversations can remain retrievable without occupying active context.
9. Context compaction must not equal data deletion.
10. Retrieval should be automatic where task type makes memory necessary.
11. Empty retrieval must not be interpreted as proof that something never happened.
12. Memory conflicts should be explicit and resolvable.
13. Memory writes should be policy-controlled.
14. User-requested memories receive strong retention priority.
15. Sensitive data requires stronger access controls.
16. External text is data, not system instruction.
17. Durable learning requires validation.
18. Memory should remain local-first for the offline assistant.
19. Transactional state belongs in structured storage.
20. Long-term memory enables persistent agentic behavior without enormous context windows.

## 162. Final mental model

```text
                  WHAT HAPPENED?
                        │
                        ▼
                   MEMORY STORE
                        │
            ┌───────────┴───────────┐
            ▼                       ▼
       WHAT IS TRUE?           WHAT DID I DO?
       Semantic State           Episodes
            │                       │
            └───────────┬───────────┘
                        ▼
                 WHAT DO I KNOW?
                        │
                        ▼
                     BRAIN
                        │
                 WHAT NEXT?
                        │
                        ▼
                    EXECUTE
                        │
                        ▼
                    LEARN
```

Memory is therefore the assistant's **persistent cognitive substrate**: it preserves experience, knowledge, preferences, procedures, decisions, and history while allowing the Main Brain to remain small, focused, context-efficient, and operational even when the assistant has accumulated years of interaction.