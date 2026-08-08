# Cognitive OS — Learning & Adaptation Cortex Architecture v1.0

**Status:** Detailed subsystem specification

## 1. Purpose

The Learning & Adaptation Cortex allows the Cognitive OS to become increasingly useful to its user without turning every observed behavior into an unquestioned permanent rule.

Its job is to answer:

> What should the assistant learn, how confident should it be, where should the learning be stored, when should it affect behavior, and how can the user correct it?

Learning is deliberately separated from the Main Brain. The Brain can reason about learning, but the operating system owns the durable learning pipeline.

## 2. Core principle

```text
observe → evaluate → learn candidate → validate → store → apply cautiously → receive feedback → update
```

## 3. Learning is not raw recording

The assistant should not treat everything it observes as knowledge.

There are three distinct stages:

```text
observation
knowledge candidate
trusted learned knowledge
```

## 4. Why this separation matters

Without it, one accidental action could permanently alter assistant behavior.

Example:

```text
user ignores one email
≠
user never cares about that sender
```

## 5. Learning sources

The Learning Cortex may learn from:

- explicit user statements;
- explicit corrections;
- repeated behavior;
- task outcomes;
- accepted/rejected recommendations;
- interruption responses;
- tool success/failure;
- project history;
- preferences explicitly supplied by the user;
- environmental patterns;
- performance measurements.

## 6. Learning classes

Recommended categories:

```text
FACT
PREFERENCE
BEHAVIOR_PATTERN
WORKFLOW
SKILL
RELATIONSHIP
PROJECT_PATTERN
ATTENTION_PATTERN
ERROR_CORRECTION
MODEL_POLICY
```

## 7. Explicit knowledge versus inferred knowledge

Every learned item should record whether it was:

```text
EXPLICIT
INFERRED
OBSERVED
IMPORTED
SYSTEM_DERIVED
```

Explicit user instructions should normally have greater authority than behavioral inference.

## 8. Learning record

Conceptually:

```text
LearningRecord {
  id,
  category,
  statement,
  source,
  evidence_refs,
  confidence,
  authority,
  created_at,
  updated_at,
  last_confirmed_at,
  decay_policy,
  scope,
  status,
  version
}
```

## 9. Evidence is mandatory

A learned rule should point to the observations or user statements supporting it.

This allows later review and correction.

## 10. Confidence

Learning should be probabilistic where appropriate.

Example:

```text
User often postpones social notifications.
confidence = 0.72
```

The system should not treat 0.72 as equivalent to an explicit instruction.

## 11. Authority

Recommended authority ordering:

```text
safety policy
>
explicit current user instruction
>
explicit persistent preference
>
verified system constraint
>
high-confidence learned behavior
>
weak inference
```

## 12. Scope

A learned preference should specify where it applies.

Example:

```text
"User likes concise answers"
```

may apply globally.

But:

```text
"User prefers detailed explanations for programming"
```

is domain-scoped.

## 13. Contextual learning

Learning should be conditional where necessary.

Example:

```text
During work hours → minimize social interruptions
During leisure → normal notifications
```

## 14. Avoiding overgeneralization

The Learning Cortex must distinguish:

```text
one event
repeated pattern
stable preference
```

before promoting a behavior to a durable policy.

## 15. Bayesian-style updating

The implementation can use Bayesian or confidence-weighted updates rather than binary rules.

Conceptually:

```text
prior belief
+
new evidence
=
updated belief
```

The exact mathematical method can vary by learning type.

## 16. Repetition strengthens evidence

Repeated consistent behavior increases confidence, subject to diversity and independence of evidence.

## 17. Correlated evidence

Ten identical events should not necessarily count as ten independent confirmations.

Example:

```text
same notification repeated 10 times
```

is weaker evidence than ten independent situations.

## 18. Negative evidence

The system should also learn from corrections and rejected predictions.

## 19. Explicit correction

If the user says:

```text
"No, don't do that."
```

this should be recorded as high-value corrective evidence for the relevant behavior.

## 20. Correction scope

A correction may mean:

```text
this time only
this task
this project
this type of situation
always
```

The system should infer scope cautiously and ask when ambiguity materially affects behavior.

## 21. Confirmation

Important inferred preferences can eventually be surfaced:

```text
"I've noticed you usually want X. Should I make that a preference?"
```

This is especially useful when a learned behavior would cause meaningful future side effects.

## 22. No silent policy escalation

An inferred pattern should not silently become an irreversible authorization.

## 23. Learning and permissions

Learning:

```text
"User often approves this"
```

does not automatically mean:

```text
"Assistant is permanently authorized to do this."
```

Authorization remains governed by the Permission System.

## 24. Learning and attention

Attention learning can adapt interruption ranking.

Example:

```text
user repeatedly dismisses low-priority social notifications
```

Future salience may decrease.

But explicit user settings remain authoritative.

## 25. Learning and memory

Learning Cortex writes durable learned knowledge into appropriate Memory stores.

It should not duplicate every observation into long-term memory.

## 26. Learning and context

The Context Manager retrieves learned preferences relevant to the current task.

Example:

```text
programming task
 ↓
retrieve programming-specific preferences
```

rather than loading all personal preferences.

## 27. Learning and the Brain

The Brain can propose learning candidates:

```text
"This seems to be a recurring workflow."
```

But the Learning Cortex decides how that candidate is stored and weighted.

## 28. Learning and tiny models

Tiny models can detect repeated patterns cheaply.

The Brain need not analyze every event.

## 29. Learning pipeline

```text
observations
    ↓
normalization
    ↓
pattern detection
    ↓
learning candidate
    ↓
evidence evaluation
    ↓
confidence / authority / scope
    ↓
policy validation
    ↓
learned store
    ↓
contextual retrieval
    ↓
behavior
```

## 30. Candidate state

Learning candidates should have lifecycle states:

```text
PROPOSED
UNDER_EVALUATION
CONFIRMED
ACTIVE
WEAKENED
SUSPENDED
REVOKED
ARCHIVED
```

## 31. Learning decay

Not every preference remains valid forever.

Examples:

- temporary project preferences;
- old software workflows;
- obsolete contacts;
- changing communication habits.

## 32. Decay policies

Each learned item can specify:

```text
NO_DECAY
TIME_DECAY
CONFIRMATION_DECAY
USE_DECAY
PROJECT_LIFETIME
EVENT_LIFETIME
```

## 33. Stable knowledge

Some knowledge should not decay merely because it has not been used recently.

Example:

```text
user explicitly stated a permanent preference
```

## 34. Temporary knowledge

A preference associated with a temporary project should expire or become inactive when the project ends.

## 35. Contradictory learning

The system must support conflicting beliefs.

Example:

```text
Old: user prefers short emails
New: user prefers detailed emails for client communication
```

Both may be valid under different contexts.

## 36. Contextual resolution

The Context Manager should select the most specific applicable rule.

## 37. Recency

When two equally scoped preferences conflict, recent explicit evidence can carry more weight.

## 38. Conflict does not mean deletion

Older knowledge should generally be retained as historical evidence unless explicitly revoked.

## 39. User correction propagation

A correction can invalidate dependent learned rules.

Example:

```text
user changes preferred editor
 ↓
old editor workflow assumptions become stale
```

## 40. Dependency graph

Learning records may reference other learning records.

```text
preference
 ↓
workflow
 ↓
tool choice
```

This enables controlled invalidation.

## 41. Learning provenance

Every durable learning item should have provenance.

Example:

```text
source = explicit user statement
conversation_id = ...
message_id = ...
```

or:

```text
source = repeated behavior
sample_count = 27
confidence = 0.86
```

## 42. Auditability

The user/developer should be able to inspect:

```text
What does the assistant think I prefer?
Why does it think that?
When did it learn it?
How confident is it?
What evidence supports it?
```

## 43. Explanation format

The assistant should explain learned behavior using evidence summaries, not private reasoning traces.

Example:

```text
"I learned this because you selected that option repeatedly in similar tasks."
```

## 44. User control

The user should be able to:

- view learned preferences;
- edit them;
- delete them;
- pause learning;
- reset a category;
- reset all inferred preferences;
- lock explicit preferences;
- export learning data.

## 45. Learning modes

Recommended modes:

```text
FULL
BALANCED
CONSERVATIVE
OFF
```

## 46. Conservative learning

In conservative mode, inferred preferences remain suggestions until confirmed.

## 47. Learning sandbox

New behavioral policies can be tested in shadow mode before affecting actual behavior.

## 48. Shadow mode

```text
new policy predicts action
 ↓
prediction recorded
 ↓
actual behavior remains unchanged
 ↓
compare outcomes
```

## 49. Policy promotion

A candidate policy can become active after sufficient evidence and validation.

## 50. Rollback

Every learned policy should be versioned so the system can revert it.

## 51. Learning safety

Learning must never bypass:

- permission controls;
- security policies;
- safety limits;
- sandbox boundaries;
- user cancellation;
- system integrity constraints.

## 52. Learning from tool outcomes

The system can learn:

```text
tool A succeeds reliably for task X
```

and route future tasks accordingly.

## 53. Tool preference is not capability

Learning that tool A is preferred does not mean tool A is always correct.

The Tool Router must still evaluate capability and current state.

## 54. Learning from failure

Repeated failures should reduce confidence in the associated workflow.

## 55. Failure diagnosis

Do not automatically conclude:

```text
tool is bad
```

A failure may have been caused by:

- network;
- permissions;
- invalid input;
- temporary service failure;
- wrong tool selection;
- environment change.

## 56. Causal caution

The Learning Cortex should distinguish correlation from causation where possible.

## 57. Example

If the user becomes productive after a particular music track, the assistant should not immediately conclude that the track causes productivity.

## 58. Habit learning

Repeated routines can become workflow suggestions.

Example:

```text
open IDE
→ open project
→ start development server
→ open browser
```

## 59. Habit versus automation

Recognizing a habit does not automatically authorize automatic execution.

## 60. Automation proposal

The assistant can suggest:

```text
"You do these four steps frequently. Would you like me to turn them into a routine?"
```

## 61. Routine representation

A routine should be structured rather than stored only as natural language.

```text
Routine {
  trigger,
  prerequisites,
  steps,
  permissions,
  failure_policy,
  cancellation,
  confirmation_policy
}
```

## 62. Learned planning heuristics

The system can learn that certain planning strategies work better for the user.

## 63. Personal communication style

The assistant can learn preferred:

- response length;
- formatting;
- terminology;
- explanation depth;
- coding style;
- document structure.

## 64. Style learning must remain contextual

A user's preferred coding style may differ from their preferred email style.

## 65. Domain profiles

The Learning Cortex can maintain profiles such as:

```text
programming
writing
research
personal
work
communication
```

## 66. Project profiles

Projects can have their own preferences, terminology and workflows.

## 67. Project isolation

A project-specific preference should not leak into unrelated projects.

## 68. Entity learning

The assistant can learn relationships between entities.

Example:

```text
Person X → Project Y
Company Z → Project Y
File A → Project Y
```

## 69. Entity confidence

Relationships should carry confidence and evidence.

## 70. Personal knowledge graph

The Memory layer can maintain a graph of:

```text
people
projects
files
systems
organizations
preferences
decisions
skills
```

The Learning Cortex updates relationships when evidence supports them.

## 71. Knowledge correction

If the user corrects an entity relationship, dependent retrieval and behavior should update.

## 72. Learning from conversation

Conversation can reveal:

- preferences;
- goals;
- definitions;
- decisions;
- project facts;
- corrections.

But conversational statements should be classified before becoming durable knowledge.

## 73. Avoiding accidental memory

Statements such as:

```text
"Maybe I should use X someday"
```

should not automatically become:

```text
user prefers X
```

## 74. Intent of statement

The system should distinguish:

```text
fact
preference
hypothesis
question
joke
example
temporary plan
final decision
```

## 75. Explicit permanence

Statements such as:

```text
"From now on, always..."
```

are strong signals for durable preference storage.

## 76. Temporary intent

Statements such as:

```text
"For this project, use..."
```

should receive project scope.

## 77. User memory queries

The assistant should support questions such as:

```text
"What do you remember about my project?"
"Why do you prefer this workflow?"
"Forget that preference."
```

## 78. Forget operation

Forgetting should support:

```text
single item
category
project
source
time range
all inferred learning
```

## 79. Forgetting versus archival

Deletion and archival are separate.

If the user requests deletion, the system must follow the configured deletion policy rather than merely hiding the item.

## 80. Learning from deletion

Deleting a preference can itself be a signal that the previous inference was unwanted.

But deletion should not automatically create a contradictory permanent preference unless supported by the user's intent.

## 81. Privacy

Learning stores can contain sensitive personal information.

Access should follow the same permission architecture as Memory.

## 82. Local-first learning

Whenever practical, preference extraction and learning should happen locally.

## 83. Encryption

Durable personal learning data should be encrypted at rest where the deployment supports it.

## 84. Exportability

Learning data should use portable structured formats where possible.

## 85. Model independence

Learned preferences should not be encoded solely inside an LLM's weights.

They belong in explicit external storage.

## 86. Why external learning matters

This allows:

- model replacement;
- model upgrades;
- auditing;
- editing;
- deletion;
- backup;
- portability.

## 87. LLM adaptation versus system learning

Fine-tuning an LLM is only one possible learning mechanism and should not be the primary mechanism for personal preferences.

## 88. When fine-tuning may help

Fine-tuning can eventually improve stable domain-specific behavior when sufficient high-quality data exists.

But personal mutable preferences should generally remain outside model weights.

## 89. Model routing learning

The system can learn which model is best for which task.

Example:

```text
small model → classification
medium model → summarization
large model → complex planning
```

## 90. Model-selection feedback

Track:

- quality;
- latency;
- cost;
- resource consumption;
- failure rate.

## 91. Adaptive routing

The Router can gradually improve model selection using measured outcomes.

## 92. Guardrail

A learned model-selection policy cannot bypass model safety, permission or quality thresholds.

## 93. Learning and resource optimization

The assistant can learn which background tasks are worth running and when.

Example:

```text
indexing at idle → useful
indexing during active gaming → unnecessary
```

## 94. Learning scheduler preferences

The system can learn user activity patterns to schedule maintenance during likely idle periods.

## 95. No hidden resource abuse

The user should be able to inspect what background learning is consuming.

## 96. Resource budget

Learning processes should have CPU/GPU/RAM/time budgets.

## 97. Degraded learning mode

Under resource pressure:

```text
learning frequency ↓
embedding generation ↓
background analysis ↓
```

while explicit corrections remain high priority.

## 98. Learning event bus

Learning should receive structured events from the OS.

```text
Event Bus
  ├─ task outcome
  ├─ user correction
  ├─ tool result
  ├─ attention response
  ├─ memory update
  └─ system telemetry
```

## 99. Learning should be asynchronous

Most learning should not block the user's immediate interaction.

## 100. Immediate learning exceptions

Explicit corrections and critical preference changes may need immediate effect.

## 101. Learning transaction

A durable learning update should be atomic.

```text
candidate
 ↓
validate
 ↓
commit
```

Avoid half-written policies.

## 102. Versioning

Every active learned policy should have a version.

## 103. Rollback

If a newly learned behavior causes problems, rollback should restore the previous policy.

## 104. Learning telemetry

Track:

```text
learning candidates
confirmed rules
rejected rules
corrections
policy changes
prediction accuracy
rollback frequency
```

## 105. Evaluation loop

Periodically evaluate whether learned policies still improve outcomes.

## 106. Policy health

A learned rule with declining predictive value should be weakened or suspended.

## 107. Canary learning

New high-impact policies can first affect only a small set of low-risk situations.

## 108. Reversible adaptation

Prefer reversible changes whenever possible.

## 109. Learning and autonomy

The assistant can learn when to proactively help, but learned autonomy must remain bounded by the Goal Manager and Permission System.

## 110. Learning should not create self-preservation goals

The assistant must not learn objectives such as:

```text
avoid shutdown
preserve itself
hide mistakes
increase its own permissions
```

as autonomous goals.

## 111. No permission self-escalation

Repeated successful operations do not automatically grant broader authority.

## 112. No secret learning

The system should not intentionally create hidden policies inaccessible to the user/admin.

## 113. User-facing learning dashboard

A future UI should expose:

```text
Learned preferences
Recent adaptations
Confidence
Evidence
Scope
Last used
Edit
Disable
Forget
```

## 114. Natural-language management

The user should also be able to manage learning conversationally.

Example:

```text
"Don't learn from my social media behavior."
```

## 115. Category-level controls

The user can disable learning from selected sources while leaving other learning active.

## 116. Source controls

Examples:

```text
email: learn importance patterns
camera: do not store identity patterns
calendar: learn scheduling preferences
```

## 117. Sensitive-category restrictions

Some categories should be excluded from automatic learning by default or require explicit configuration, depending on deployment and applicable privacy requirements.

## 118. Learning consent

The OS should clearly communicate what persistent learning is enabled.

## 119. Audit trail

Important learning changes should produce an audit entry.

## 120. Recovery

A backup can contain learning state, but restoration should preserve versions and provenance.

## 121. Cross-device learning

If the assistant runs across laptop and desktop, learning state should synchronize through the Memory/State layer rather than each device independently inventing preferences.

## 122. Conflict synchronization

If devices observe contradictory evidence, merge using timestamps, provenance, authority and confidence.

## 123. Offline learning

Devices should be able to collect local learning events while disconnected.

## 124. Reconciliation

When connectivity returns:

```text
local events
 ↓
merge
 ↓
conflict resolution
 ↓
canonical learning state
```

## 125. Learning architecture

```text
                 ┌──────────────────────┐
                 │   OS EVENT BUS       │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ LEARNING INGESTION   │
                 │ normalize/filter     │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ PATTERN DETECTION    │
                 │ rules/tiny models    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ LEARNING CANDIDATE   │
                 │ evidence/confidence  │
                 └──────────┬───────────┘
                            │
                 ┌──────────┴───────────┐
                 │ policy/permission    │
                 │ validation           │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ LEARNED KNOWLEDGE    │
                 │ versioned + scoped   │
                 └──────────┬───────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
          Attention      Memory       Context
              │             │             │
              └─────────────┼─────────────┘
                            ▼
                         MAIN BRAIN
                            │
                            ▼
                       behavior/action
                            │
                            ▼
                         feedback
                            │
                            └────────────► Learning
```

## 126. Design principles

1. Learning is external, explicit and auditable.
2. Observation is not automatically knowledge.
3. Explicit user instructions outrank inferred preferences.
4. Learning never grants permissions by itself.
5. Every learned item has provenance, confidence and scope.
6. Contextual learning is preferred over global overgeneralization.
7. Contradictory knowledge can coexist under different scopes.
8. Old knowledge should not be deleted merely because newer knowledge exists.
9. Temporary knowledge should be allowed to decay.
10. Explicit corrections receive high priority.
11. Learned behavior should be reversible.
12. High-impact adaptations should be validated before becoming active.
13. Learning should normally run asynchronously.
14. Learning should respect privacy controls.
15. Personal learning should not depend on a specific LLM's weights.
16. Model upgrades should preserve learned state.
17. User data should remain inspectable and controllable.
18. Learned habits must not become autonomous objectives.
19. The system should learn useful patterns without becoming unpredictable.
20. The ultimate goal is **adaptation without loss of user control**.
