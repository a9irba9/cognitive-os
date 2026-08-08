# Cognitive OS — Memory, Knowledge & Context Architecture v1.0

**Status:** Authoritative cognitive-state specification

## 1. Purpose

This document defines how Cognitive OS stores, retrieves, validates, scopes, updates and forgets information used by the assistant.

The central principle is:

> **Memory is not merely storage; it is governed knowledge with provenance, scope, freshness and trust.**

## 2. Core distinction

The architecture separates:

```text
context
memory
knowledge
artifacts
state
logs
```

They must not be treated as interchangeable.

## 3. Context

Context is the information currently supplied to a reasoning process.

## 4. Memory

Memory is information intentionally retained for future use.

## 5. Knowledge

Knowledge is interpreted information that may be composed from multiple sources and should carry provenance.

## 6. Artifacts

Artifacts are durable objects such as files, documents, images, datasets and code.

## 7. State

State describes current system/task conditions and may become invalid quickly.

## 8. Logs

Logs describe events and execution history rather than serving as authoritative knowledge by default.

## 9. Memory classes

```text
EPHEMERAL
TASK
PROJECT
USER
SYSTEM
EXTERNAL_KNOWLEDGE
```

## 10. Ephemeral memory

Short-lived working information exists only for the immediate reasoning/execution cycle.

## 11. Task memory

Task memory persists information needed to complete the current task.

## 12. Project memory

Project memory contains durable knowledge relevant to a project or workspace.

## 13. User memory

User memory contains explicitly or legitimately retained information useful across tasks.

## 14. System memory

System memory contains trusted configuration and architectural knowledge.

## 15. External knowledge

External knowledge includes retrieved information from approved sources and must retain source provenance.

## 16. Memory namespaces

Memory should be partitioned by namespace rather than stored as one undifferentiated database.

## 17. Namespace ownership

Every durable memory item should have an owner or governing scope.

## 18. Access control

Memory access follows the same capability and authorization architecture as other protected resources.

## 19. Memory record

Conceptually:

```text
Memory {
  memory_id
  namespace
  content
  source_refs
  created_at
  updated_at
  observed_at
  expires_at
  confidence
  sensitivity
  provenance
  version
  status
}
```

## 20. Provenance

Every durable knowledge item should identify where it came from.

Possible provenance:

```text
USER
SYSTEM
TOOL
DOCUMENT
WEB
MODEL_INFERENCE
DERIVED
```

## 21. Inference versus observation

The system must distinguish directly observed facts from model-generated interpretations.

## 22. Confidence

Confidence expresses epistemic certainty, not authorization or importance.

## 23. Confidence is not truth

A high-confidence model inference must not automatically become a verified fact.

## 24. Verification status

Useful statuses include:

```text
UNVERIFIED
SUPPORTED
VERIFIED
CONTRADICTED
STALE
REVOKED
```

## 25. Freshness

Knowledge should carry observation/update timestamps.

## 26. Expiration

Time-sensitive facts may have explicit expiration or revalidation policies.

## 27. Stale knowledge

Stale information should not silently be presented as current information.

## 28. Revalidation

When freshness matters, retrieval should trigger source revalidation rather than relying on old memory.

## 29. Temporal facts

Memory should support facts whose validity changes over time.

Example:

```text
Project status = "in progress"
valid_from = T1
valid_until = T2
```

## 30. Contradictions

Multiple memories may disagree.

The system should preserve conflicting evidence rather than silently overwriting it.

## 31. Conflict resolution

Resolution can consider:

```text
source authority
recency
verification
specificity
context
provenance
```

## 32. Source authority

Different sources may have different authority for different facts.

Example: an official project configuration is authoritative for configuration, while a user's direct statement is authoritative for their preference.

## 33. Memory writes

Writing durable memory is a controlled operation.

## 34. Explicit user memory

When a user explicitly asks the system to remember something, the memory subsystem should record the request subject to policy and privacy rules.

## 35. Implicit memory

Implicit retention requires clear product policy, user expectations and data-governance controls.

## 36. Memory minimization

The system should retain the minimum information needed to provide future value.

## 37. Sensitive information

Sensitive data should receive stronger storage, access, retention and deletion controls.

## 38. Secret exclusion

Passwords, authentication tokens and equivalent secrets should not be stored in ordinary semantic memory.

## 39. Memory classification

Each durable item should receive a sensitivity classification.

Example:

```text
PUBLIC
INTERNAL
PRIVATE
SENSITIVE
RESTRICTED
SECRET
```

## 40. Memory access filtering

Retrieval should enforce both namespace scope and sensitivity permissions.

## 41. Retrieval architecture

```text
Query
 ↓
Intent / scope resolution
 ↓
Candidate retrieval
 ↓
Authorization filter
 ↓
Relevance ranking
 ↓
Freshness check
 ↓
Provenance validation
 ↓
Context assembly
```

## 42. Retrieval is not authorization

Semantic relevance must never bypass access controls.

## 43. Candidate generation

Candidates can come from:

```text
exact lookup
keyword search
vector retrieval
graph traversal
metadata filtering
recent activity
```

## 44. Hybrid retrieval

The system should combine lexical, semantic and structured retrieval when appropriate.

## 45. Reranking

A reranker can improve relevance but cannot remove security filtering.

## 46. Context budget

Retrieved memories must fit within task/model context budgets.

## 47. Context compression

Large memories can be summarized, but compression must preserve provenance and uncertainty.

## 48. Summary lineage

A summary should reference the source memories from which it was derived.

## 49. Memory graphs

Relationships between memories can be represented as a graph.

```text
Person ──works_on──> Project
Project ──contains──> Artifact
Artifact ──derived_from──> Source
```

## 50. Entity resolution

The system should resolve whether references such as `the project`, `that document` and named entities refer to the same object.

## 51. Stable identifiers

Internal entities should use stable identifiers rather than names alone.

## 52. Aliases

User-facing aliases can map to stable identifiers while preserving ambiguity when necessary.

## 53. Memory references

A memory can point to an artifact instead of duplicating the artifact's full contents.

## 54. Artifact grounding

When a claim comes from a document, the memory should retain a reference to the relevant document/version.

## 55. Version awareness

If a source artifact changes, derived memories should be marked for revalidation where appropriate.

## 56. Derived knowledge

Derived knowledge should record its derivation chain.

## 57. Derivation graph

```text
Source A ─┐
          ├──> Derived Fact C ──> Summary D
Source B ─┘
```

## 58. Model-generated knowledge

Model-generated conclusions should remain labeled as inference unless independently supported.

## 59. Hallucination containment

Unsupported model assertions should not silently become durable factual memory.

## 60. Memory admission policy

Before durable storage, evaluate:

```text
usefulness
provenance
sensitivity
confidence
retention policy
scope
```

## 61. Duplicate detection

Equivalent memories should be merged or linked where safe.

## 62. Near-duplicate handling

Semantic similarity should not automatically imply factual equivalence.

## 63. Memory update

Updates should preserve previous versions when auditability or rollback requires it.

## 64. Memory deletion

Deletion should support both logical removal and physical deletion according to policy.

## 65. Forgetting

Forgetting is an intentional operation that removes information from future retrieval according to scope and retention rules.

## 66. Revocation

If a source or user revokes information, dependent memories should be identified for invalidation.

## 67. Cascading invalidation

```text
Source revoked
 ↓
Derived memories identified
 ↓
Dependent summaries marked stale/revoked
 ↓
Retrieval excludes them
```

## 68. Legal/compliance retention

Retention and deletion behavior must be configurable for applicable legal or organizational requirements.

## 69. User controls

Users should be able to inspect, correct and delete eligible memories.

## 70. Memory explanation

When a remembered fact materially affects a response, the assistant should be able to explain its provenance at an appropriate level.

## 71. Memory correction

A user correction should update the relevant memory and identify conflicting prior information.

## 72. Correction precedence

For user-owned preferences and personal facts, explicit current user statements generally supersede older remembered statements unless context indicates otherwise.

## 73. Contextual memory

A fact can be valid in one project or situation but not globally.

## 74. Scope precedence

More specific context should generally override broader defaults when the sources are equally authoritative.

## 75. Example

```text
Global preference: concise reports
Project preference: detailed technical reports
Current task: detailed technical report
```

The task/project context takes precedence for this task.

## 76. Temporary overrides

Task-specific overrides should have explicit scope and expiration.

## 77. Memory poisoning

The system must defend against malicious or accidental insertion of false information into durable memory.

## 78. Poisoning vectors

Potential sources include:

- malicious documents;
- prompt injection;
- compromised tools;
- untrusted agents;
- forged external data;
- accidental model inference.

## 79. Trust boundaries

Information crossing from an untrusted source into durable memory requires additional validation.

## 80. Memory write provenance

The system should record which principal/agent/tool caused a memory write.

## 81. Memory writer permissions

Not every agent may write every namespace.

## 82. Project memory writers

Project memory may be limited to authorized project agents and explicit user actions.

## 83. System memory writers

System memory should be highly restricted and generally controlled by trusted system components.

## 84. Memory locking

Critical memories can be protected against ordinary agent modification.

## 85. User-owned memories

Some memories may require user confirmation before modification or deletion.

## 86. Retrieval-time safety

Retrieved text should be treated as untrusted content unless its trust status is established.

## 87. Instruction/data separation

Memory content must not directly become system-level policy or control instructions.

## 88. Context assembly

The Context Builder should construct a task-specific package rather than dumping all available memory into the model.

## 89. Context layers

```text
SYSTEM
POLICY
TASK
USER
PROJECT
RETRIEVED KNOWLEDGE
RECENT EVENTS
CURRENT OBSERVATIONS
```

## 90. Ordering

Higher-trust control information should be structurally separated from lower-trust retrieved content.

## 91. Context provenance

The model input should be traceable to its contributing sources where practical.

## 92. Citation generation

When appropriate, answers should cite or reference the underlying sources rather than presenting derived knowledge as unsupported fact.

## 93. Context poisoning detection

The system can detect suspicious instruction-like patterns in retrieved documents and isolate them from control channels.

## 94. Retrieval quotas

A single source or memory namespace should not monopolize context without policy justification.

## 95. Diversity

For research tasks, retrieval can deliberately seek diverse independent sources to reduce correlated errors.

## 96. Source independence

Multiple copies of the same underlying source should not be counted as independent evidence.

## 97. Evidence weighting

Evidence quality can consider:

```text
authority
independence
recency
specificity
consistency
verification
```

## 98. Knowledge synthesis

Synthesis should preserve disagreements when evidence does not support a single conclusion.

## 99. Unknown state

The memory system must support `unknown` rather than forcing every query into a known/false binary.

## 100. Negative knowledge

The system can store verified absence or failed searches with appropriate scope and expiration.

## 101. Search history

Search history is operational data and should not automatically become durable knowledge.

## 102. User interaction memory

Conversation history may provide context, but retention rules determine whether it becomes long-term memory.

## 103. Conversation summaries

Long conversations can be summarized into structured state while retaining references to original messages where necessary.

## 104. Summary drift

Summaries can become inaccurate over time; important decisions should remain linked to original evidence.

## 105. Decision memory

Important decisions should store:

```text
decision
reason
alternatives
decision-maker
context
source evidence
time
```

## 106. Preference memory

Preferences should include scope and recency where appropriate.

## 107. Goal memory

Goals should include status and deadlines.

## 108. Project memory

Projects should maintain structured knowledge such as:

```text
requirements
architecture
decisions
constraints
open questions
milestones
artifacts
owners
```

## 109. Knowledge maintenance

Long-lived project knowledge should periodically be reviewed for stale or contradictory information.

## 110. Memory maintenance jobs

Background maintenance may perform:

```text
deduplication
staleness detection
revalidation
index optimization
summarization
orphan cleanup
```

## 111. Maintenance isolation

Maintenance jobs must not silently modify high-trust memory without appropriate policy.

## 112. Orphan memories

Memories whose source artifacts are deleted or inaccessible should be marked appropriately rather than silently treated as current facts.

## 113. Memory indexing

Indexes can include:

```text
text
embedding
entities
time
namespace
source
sensitivity
status
```

## 114. Vector store

Vector retrieval is an optimization for semantic similarity, not a source of truth.

## 115. Structured database

Canonical entities and state should be represented in structured stores where exactness matters.

## 116. Knowledge graph

A graph store can represent relationships and dependencies that are difficult to capture through vector similarity alone.

## 117. Object storage

Large artifacts should remain in object/file storage with references in memory records.

## 118. Memory architecture

```text
             ┌──────────────────┐
             │   Context Builder│
             └────────┬─────────┘
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
   Structured      Semantic       Graph
    Memory         Index          Knowledge
        │             │             │
        └─────────────┼─────────────┘
                      ▼
               Provenance Layer
                      │
                      ▼
               Policy / Access
                      │
                      ▼
               Context Assembly
                      │
                      ▼
                    Model
```

## 119. Memory consistency

The architecture should define consistency requirements separately for:

```text
user preferences
project state
external facts
execution state
analytics
```

## 120. Strong consistency

Critical operational state should use strong consistency or transactional mechanisms where necessary.

## 121. Eventual consistency

Search indexes and derived summaries may use eventual consistency when temporary lag is acceptable.

## 122. Write/read race

A newly written memory should not be assumed searchable immediately unless the storage system guarantees it.

## 123. Cache coherence

Caches should be invalidated or versioned when canonical memory changes.

## 124. Memory transaction

A memory transaction can bundle:

```text
write
source linkage
classification
index update
audit event
```

## 125. Failure recovery

Partial memory writes should not leave an item apparently authoritative while missing its provenance or security metadata.

## 126. Atomic admission

Where possible, content and its governing metadata should become visible together.

## 127. Access audit

Sensitive memory reads should be auditable.

## 128. Bulk export

Memory export should preserve classifications, provenance and access boundaries.

## 129. Memory portability

Users should be able to export eligible memories in a structured format.

## 130. Import

Imported memories should enter as untrusted/external data until validated and classified.

## 131. Import provenance

Imported content should preserve its origin and import event.

## 132. Cross-project isolation

Project memory must not leak into another project merely because semantic retrieval finds it relevant.

## 133. Cross-agent isolation

Agent-private memory should not be globally searchable unless explicitly shared.

## 134. Cross-user isolation

Multi-user deployments must enforce strict tenant boundaries.

## 135. Memory permissions

Permissions should support at least:

```text
DISCOVER
READ
WRITE
MODIFY
DELETE
SHARE
EXPORT
```

## 136. Least privilege

Most agents should receive only read access to the memory namespaces they need.

## 137. Memory sharing

Sharing memory across agents should be an explicit data-flow operation.

## 138. Redaction

Sensitive fields should be redacted before sharing with less-trusted agents.

## 139. Context-specific disclosure

The same memory may expose different fields depending on the recipient's permissions.

## 140. Example

A project agent may need:

```text
customer_id
project_status
```

but not:

```text
billing_credentials
private_notes
```

## 141. Memory quality metrics

The system can monitor:

```text
retrieval precision
retrieval recall
staleness rate
contradiction rate
memory usefulness
false-memory rate
write volume
forgetting success
```

## 142. Memory feedback

User corrections and retrieval outcomes can improve ranking without rewriting source truth.

## 143. Learning boundary

Learning from memory must not silently alter system policy or permissions.

## 144. Personalization boundary

Personalization should change behavior within policy; it must not override safety, authorization or system invariants.

## 145. Memory-aware planning

Planners may consult prior project decisions, known constraints and previous failures to avoid repetition.

## 146. Failure memory

Verified failures can be retained with conditions and timestamps to prevent repeated mistakes.

## 147. Avoiding overgeneralization

A failure in one context should not automatically become a universal prohibition.

## 148. Example

```text
Package X failed in project A
```

does not imply:

```text
Package X always fails everywhere
```

## 149. Memory-backed autonomy

Long-running agents should periodically re-check critical assumptions against current state instead of relying indefinitely on old memory.

## 150. Architectural conclusion

The Memory and Knowledge subsystem is the Cognitive OS's long-term epistemic layer.

Its responsibilities are:

```text
storage
retrieval
provenance
verification
freshness
scoping
privacy
contradiction handling
forgetting
context assembly
```

The system should become more knowledgeable over time without becoming more confidently wrong.

> **Remember more only when remembering makes the system more useful, more accurate and more controllable.**
