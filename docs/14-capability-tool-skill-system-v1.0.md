# Cognitive OS — Capability, Tool, Skill & Dynamic Skill Factory v1.0

**Status:** Detailed subsystem specification  
**Purpose:** Define how the assistant discovers capabilities, selects tools, detects missing capabilities, safely creates or acquires skills, tests them, registers them at runtime, versions them, and rolls them back without restarting the Cognitive OS.

---

## 1. Core principle

The LLM should never be the only place where capabilities are stored or selected.

The architecture separates:

```text
Capability = what the system can do
Tool       = executable interface for doing it
Skill      = reusable procedure/workflow
Model      = reasoning/perception/generation engine
Policy     = what is permitted
```

This prevents the brain from confusing knowledge of an action with actual ability to perform it.

---

## 2. Capability Registry

The Capability Registry is the canonical inventory of what the Cognitive OS can currently do.

It should contain entries such as:

```text
capability_id
name
description
input_schema
output_schema
required_tools
required_models
permissions
risk_class
resource_profile
offline_support
version
status
health
owner/source
```

The registry is machine-readable and queryable.

---

## 3. Tool Registry

The Tool Registry describes executable operations.

Examples:

```text
filesystem.read
filesystem.write
email.read
email.send
browser.search
ocr.extract
calendar.create
shell.execute
```

The list is not the permission system. Each invocation is still evaluated by policy.

---

## 4. Skill Registry

A Skill is a reusable procedure that may call multiple tools.

Example:

```text
Skill: research_topic
  -> search
  -> retrieve sources
  -> deduplicate
  -> summarize
  -> verify
```

Skills should have explicit dependencies and contracts.

---

## 5. Capability graph

Capabilities should be represented as a graph rather than a flat list.

```text
research_topic
   |
   +--> web_search
   +--> document_reader
   +--> summarizer
   +--> citation_validator
```

This lets the planner determine whether an objective can be composed from existing primitives.

---

## 6. Capability matching

When the user asks for something, the Brain produces an objective.

The Capability Planner then asks:

```text
What capability is required?
Can an existing capability satisfy it?
Can existing capabilities be composed?
Is a new capability required?
```

The LLM proposes semantic mappings; deterministic registry lookups validate availability.

---

## 7. Capability ≠ tool

One capability can use many tools.

Example:

```text
Capability: communicate_with_user

Possible tools:
- local TTS
- display notification
- chat UI
```

Likewise, one tool can support many capabilities.

---

## 8. Capability ≠ permission

A tool being registered does not mean the assistant may use it freely.

```text
Capability exists
      !=
Action authorized
```

Authorization is evaluated by the Policy Engine for each operation.

---

## 9. Capability ≠ model

A model is an implementation component.

For example:

```text
Capability: speech recognition

Possible implementation:
Whisper-family local model
```

The architecture should permit model replacement without rewriting the capability contract.

---

## 10. Tool contract

Every tool should expose a contract containing:

```text
name
purpose
input schema
output schema
side effects
permissions required
risk metadata
resource requirements
latency expectations
failure modes
offline availability
version
health check
```

The Brain should not need to guess these properties.

---

## 11. Tool invocation pipeline

```text
Brain proposes action
        |
        v
Capability Planner
        |
        v
Tool Resolver
        |
        v
Schema validation
        |
        v
Policy Engine
        |
        v
Resource Manager
        |
        v
Sandbox / executor
        |
        v
Result validator
        |
        v
Brain
```

The LLM cannot directly bypass the pipeline.

---

## 12. Semantic tool selection

The system should not rely on hard-coded phrases such as:

```text
if user says "search" -> browser
```

Instead it derives an action intent:

```text
objective = obtain current external information
```

Then the Capability Planner finds tools satisfying that objective.

---

## 13. Tool ranking

Candidate tools can be ranked using:

```text
capability match
availability
accuracy
latency
resource cost
offline availability
permission compatibility
health
user preference
```

The ranking algorithm can be deterministic, while an LLM can help resolve semantic ambiguity.

---

## 14. Offline-first resolution

When connectivity is unavailable:

```text
candidate tools
   |
   +--> local tool -> available
   +--> online tool -> unavailable/blocked
```

The planner should automatically prefer a local implementation when it satisfies the requirement adequately.

---

## 15. Tool fallback chains

Capabilities may define fallback implementations.

Example:

```text
speech synthesis
  |
  +--> preferred local voice
  +--> secondary local voice
  +--> alternative local engine
```

Online fallback is optional and policy-controlled.

---

## 16. Graceful degradation

If no complete capability exists, the planner should determine whether a degraded result is possible.

Example:

```text
online research unavailable
      |
      v
local knowledge + local documents
      |
      v
partial answer with limitation
```

The assistant must communicate important limitations rather than fabricate completeness.

---

## 17. Missing capability detection

A missing skill is detected when:

```text
objective
  |
  v
capability decomposition
  |
  v
registry lookup
  |
  v
no valid implementation
```

This becomes a first-class system state:

```text
CAPABILITY_MISSING
```

---

## 18. Capability gap analysis

The system should distinguish:

```text
missing tool
missing model
missing dependency
missing permission
missing data
missing credentials
unsupported environment
```

These require different solutions.

---

## 19. Capability request to user

If a missing capability cannot safely be acquired automatically, the assistant should explain:

```text
what capability is missing
why it is needed
possible ways to obtain it
what permissions/resources it would require
whether it can work offline
```

The language model generates the explanation, but the registry provides the factual state.

---

## 20. Skill composition before skill creation

Before creating a new skill, the system should attempt composition.

```text
Need X
 |
 +--> existing skill satisfies -> use
 |
 +--> compose existing tools -> use composition
 |
 +--> create new skill only if needed
```

This avoids unnecessary proliferation of skills.

---

## 21. Skill specification

A new skill begins as a specification, not executable code.

It should define:

```text
objective
inputs
outputs
preconditions
steps
required capabilities
failure handling
permission requirements
success criteria
resource budget
```

---

## 22. Skill generation

If approved, the Skill Factory can generate an implementation using the available development model/tooling.

The generated skill must remain within a sandbox until validated.

---

## 23. Skill Factory pipeline

```text
Capability gap
     |
     v
Skill specification
     |
     v
implementation plan
     |
     v
code / workflow generation
     |
     v
static validation
     |
     v
sandbox tests
     |
     v
security/policy validation
     |
     v
integration tests
     |
     v
registry staging
     |
     v
activation
```

---

## 24. Why self-generated tools are dangerous

A model-generated tool can contain:

- bugs;
- unsafe commands;
- unexpected network access;
- privilege escalation;
- data leakage;
- infinite loops;
- destructive operations.

Therefore the LLM that creates a tool must not be trusted to approve its own output.

---

## 25. Independent validation

The Skill Factory should use separate validation layers:

```text
Generator
   |
   v
Static validator
   |
   v
Sandbox
   |
   v
Policy scanner
   |
   v
Test suite
```

For high-risk skills, human approval should remain mandatory.

---

## 26. Sandboxed execution

New skills should initially run in a restricted environment with:

- limited filesystem access;
- no unrestricted shell;
- restricted network;
- limited CPU/RAM/time;
- temporary storage;
- explicit tool permissions.

The sandbox is a containment boundary, not merely a testing convenience.

---

## 27. Capability trust levels

Suggested lifecycle:

```text
DISCOVERED
DRAFT
SANDBOXED
VALIDATED
STAGED
APPROVED
ACTIVE
DEPRECATED
QUARANTINED
REVOKED
```

Only appropriate states should be callable by normal execution.

---

## 28. Hot loading

Approved capabilities should be attachable without restarting the Cognitive OS.

Conceptually:

```text
Skill package
   |
   v
Registry update
   |
   v
dependency load
   |
   v
health check
   |
   v
activate
```

The core scheduler, memory, and Brain remain running.

---

## 29. Atomic activation

A new capability should become visible atomically.

The system should avoid states where half of the capability is registered and half is unavailable.

```text
staged -> validate -> activate
```

---

## 30. Versioning

Every capability and skill should have a version.

Example:

```text
research_topic@1.2.0
```

Version metadata should include compatibility information.

---

## 31. Dependency management

Skills should declare dependencies.

```text
Skill A
  -> Tool B
  -> Model C
  -> Library D
```

The dependency manager verifies that required components exist and are compatible.

---

## 32. Dependency isolation

Where practical, skill dependencies should be isolated so one skill cannot silently alter the environment used by another.

---

## 33. Health checks

Active tools should expose health information such as:

```text
AVAILABLE
DEGRADED
BUSY
OFFLINE
FAILED
QUARANTINED
```

The resolver can avoid unhealthy implementations.

---

## 34. Capability benchmarking

A new implementation should be tested against its contract.

Metrics may include:

- correctness;
- latency;
- resource use;
- failure rate;
- offline behavior;
- output schema compliance.

---

## 35. Regression protection

Before replacing an existing skill:

```text
old version
   |
   v
regression suite
   |
new version
   |
   v
compare
```

A degraded implementation should not automatically replace a stable one.

---

## 36. Canary activation

A new capability can initially serve a limited subset of calls.

```text
new version -> small traffic -> monitor -> promote / rollback
```

This is especially useful for autonomous tool generation.

---

## 37. Rollback

Every activation should be reversible.

```text
current v2
   |
failure
   v
rollback v1
```

The previous known-good version remains available until explicitly retired.

---

## 38. Quarantine

A capability showing suspicious behavior should automatically enter quarantine.

Possible triggers:

- unexpected network access;
- schema violations;
- repeated crashes;
- policy violations;
- resource abuse;
- abnormal side effects.

---

## 39. Capability provenance

The registry should record where a capability came from:

```text
BUILT_IN
USER_PROVIDED
OPEN_SOURCE
GENERATED
IMPORTED
PLUGIN
```

This supports trust evaluation and auditing.

---

## 40. Capability signatures

Where practical, packages should have integrity metadata such as hashes/signatures.

This helps detect accidental or malicious modification.

---

## 41. Tool output validation

Tool results should not automatically become trusted facts.

The Result Validator checks:

```text
schema
completeness
error state
provenance
freshness
consistency
```

The Brain then decides how to use the result.

---

## 42. Tool errors as structured data

Instead of returning arbitrary text:

```text
Tool failed.
```

return a structured state conceptually containing:

```text
error_code
message
retryable
cause
suggested_recovery
partial_result
```

This improves reasoning and recovery.

---

## 43. Tool timeout policy

Every tool call should have a timeout appropriate to its operation.

Long-running tools should report progress rather than blocking the entire Brain.

---

## 44. Cancellation

Tool execution should support cancellation whenever technically possible.

This is required for:

- user cancellation;
- goal preemption;
- deadline expiration;
- emergency events;
- resource pressure.

---

## 45. Idempotency

Tools that may be retried should declare whether they are idempotent.

Example:

```text
read_file -> generally idempotent
send_email -> not inherently idempotent
```

The scheduler must not blindly retry side-effecting operations.

---

## 46. Dry-run mode

Where possible, tools should support dry-run execution.

This lets the Brain inspect:

```text
what would happen
which resources would change
which permissions are needed
```

before committing a side effect.

---

## 47. Transactional actions

For multi-step side effects, use transactional or compensating mechanisms where possible.

```text
prepare
  |
commit
  |
verify
```

If commit fails, execute a defined recovery strategy.

---

## 48. Capability discovery by the Brain

The Brain does not need the entire registry in its context window.

Instead:

```text
objective
  |
  v
Capability Search
  |
  v
small candidate set
  |
  v
Brain reasoning
```

This follows the same principle used for memory retrieval.

---

## 49. Capability embeddings

Capabilities can have semantic representations for retrieval.

Example:

```text
"find current information online"
```

can retrieve:

```text
web_search
news_search
website_reader
```

This should supplement, not replace, structured metadata.

---

## 50. Capability tags

Structured tags can include:

```text
LOCAL
ONLINE
READ
WRITE
SENSITIVE
REVERSIBLE
IRREVERSIBLE
CPU
GPU
LOW_LATENCY
LONG_RUNNING
```

Tags make deterministic filtering easier.

---

## 51. Model-aware capabilities

A capability may specify compatible models.

Example:

```text
complex_reasoning
 -> large local reasoning model
 -> online model fallback
```

The Model Router chooses an implementation based on the current request and resource state.

---

## 52. Multi-model skill execution

A skill may deliberately use multiple models.

Example:

```text
document analysis
  -> OCR model
  -> small classifier
  -> large reasoning model
  -> verifier
```

The Skill specification defines these stages.

---

## 53. No hard-coded command explosion

The system should not contain thousands of rules such as:

```text
"if user says X, call tool Y"
```

Instead use:

```text
language understanding
        +
capability graph
        +
structured tool contracts
        +
policy
        +
resource scheduling
```

This scales to new tools.

---

## 54. Skill planning

A complex skill can be represented as a workflow graph.

```text
START
  |
  v
retrieve
  |
  v
analyze
  |
  +--> insufficient -> research
  |
  v
verify
  |
  v
respond
```

The Brain can dynamically select branches where permitted.

---

## 55. Skill learning

The system can improve a skill using execution history.

It may learn:

- which tools are reliable;
- which sequence is efficient;
- common failure points;
- preferred fallback paths.

Hard safety constraints remain outside learned behavior.

---

## 56. Skill telemetry

Execution records should capture:

```text
skill version
tools used
latency
resource consumption
success/failure
failure reason
user outcome
```

This supports optimization.

---

## 57. Skill retirement

Unused or unreliable skills should be marked deprecated rather than silently deleted.

Dependencies can then be migrated safely.

---

## 58. Skill replacement

A replacement candidate should be evaluated against:

```text
functional compatibility
performance
resource cost
security
reliability
offline capability
```

Only then should it become the preferred implementation.

---

## 59. User-provided tools

The user should be able to add a local tool manually.

The registration process should still inspect:

- contract;
- permissions;
- dependencies;
- risk;
- health.

---

## 60. Plugin compatibility

The architecture can support plugin-like extensions.

A plugin should expose a capability contract rather than directly manipulating the Brain.

This makes systems similar in spirit to OpenClaw-style tool/agent ecosystems possible without giving plugins unrestricted control.

---

## 61. Plugin isolation

Third-party extensions should run with least privilege.

A plugin should receive only the resources required for its declared capability.

---

## 62. Runtime capability revocation

A capability can be disabled while the OS remains running.

```text
ACTIVE
  |
  v
REVOKED
```

The scheduler stops new calls and handles active calls according to policy.

---

## 63. Emergency shutdown

The system should support a global capability kill switch.

For example:

```text
Disable all external side effects.
```

This is implemented by the Policy/Execution layer, not by asking the LLM to obey a prompt.

---

## 64. Tool permission descriptors

Every operation should describe its intended effects.

Conceptually:

```text
resource: email
operation: send
scope: selected account
side_effect: external communication
reversible: no
sensitivity: high
```

The Policy Engine uses these properties to make decisions.

---

## 65. Dynamic permission evaluation

This solves the infinite-command problem.

The system evaluates the properties of the requested operation rather than attempting to enumerate every possible natural-language command.

---

## 66. Capability negotiation

When a user asks for something complex, the Brain can negotiate a feasible plan:

```text
desired outcome
  |
  v
available capabilities
  |
  v
constraints
  |
  v
best achievable plan
```

If the exact objective is impossible, the system can offer the closest safe alternative.

---

## 67. Tool discovery loop

```text
Need detected
   |
Capability search
   |
Candidate tools
   |
Contract validation
   |
Policy filtering
   |
Health/resource filtering
   |
Best tool selected
```

---

## 68. Capability creation loop

```text
Need detected
   |
No capability
   |
Gap analysis
   |
Can compose existing primitives?
   | yes
   v
compose

   no
   |
Specify skill
   |
Generate implementation
   |
Sandbox
   |
Validate
   |
Stage
   |
Approve
   |
Hot-load
```

---

## 69. What the LLM should never decide alone

The LLM should not be the sole authority for:

- whether a tool exists;
- whether a tool succeeded;
- whether it has permission;
- whether a generated tool is safe;
- whether code should receive unrestricted privileges;
- whether a side effect occurred;
- whether a capability is healthy.

Those facts belong to system components.

---

## 70. What the LLM is particularly good at

The LLM should handle:

- semantic interpretation;
- decomposition;
- planning;
- ambiguous mapping;
- natural-language explanation;
- workflow adaptation;
- reasoning about tool results;
- generating candidate skill specifications.

---

## 71. Small models versus large models

Use the cheapest adequate intelligence.

```text
simple capability classification -> small model / algorithm
semantic matching -> small/medium model
complex workflow planning -> large reasoning model
code generation -> appropriate coding model
verification -> independent model or deterministic tests
```

This preserves the architecture's resource-efficiency principle.

---

## 72. Offline capability guarantee

Core capabilities required for emergency/offline operation should have local implementations.

Examples:

```text
conversation
local memory
local reasoning
local TTS
local STT
local OCR
local filesystem
local scheduling
```

Online capabilities should be explicitly marked as such.

---

## 73. Online resource escalation

If a task requires current external information:

```text
local capability insufficient
      |
      v
online capability available?
      |
      +--> yes -> policy + network permission -> use
      +--> no -> explain limitation / continue locally
```

This matches the offline-first philosophy.

---

## 74. Security boundary

The most important architectural boundary is:

```text
Brain
  |
  | proposes
  v
Execution Gateway
  |
  | authorizes
  v
Tool
```

The Brain should never directly execute arbitrary OS commands.

---

## 75. Resource boundary

Likewise:

```text
Brain proposes
   |
Resource Manager decides allocation
   |
Executor runs within budget
```

A skill cannot consume unlimited CPU/GPU/RAM simply because an LLM requested it.

---

## 76. Memory boundary

Skills should receive only the context they need.

```text
Skill request
   |
Memory Retrieval
   |
minimal relevant context
   |
Skill
```

This reduces leakage and context overload.

---

## 77. Observability

Every capability operation should be traceable:

```text
request
 -> capability selected
 -> tool selected
 -> policy decision
 -> resource allocation
 -> execution
 -> validation
 -> result
```

This makes debugging possible even when behavior becomes highly autonomous.

---

## 78. Failure containment

A failed skill should not bring down the Cognitive OS.

The runtime should isolate failures at the process/service boundary wherever practical.

---

## 79. Capability registry as system memory

The registry itself is a form of procedural memory:

```text
What can I do?
How do I do it?
What does it require?
Am I allowed to do it?
```

The LLM queries this system rather than relying on memorized tool descriptions.

---

## 80. Acceptance criteria

The subsystem is implementation-ready when it can:

- represent capabilities independently of models;
- represent tools independently of natural-language commands;
- represent reusable skills as workflows;
- discover tools semantically;
- validate tool contracts;
- evaluate permissions dynamically;
- select offline tools when possible;
- detect missing capabilities;
- distinguish missing tools from missing permissions;
- compose existing capabilities before creating new ones;
- generate a new skill specification;
- generate candidate implementations in a sandbox;
- validate generated tools independently;
- stage and hot-load approved skills;
- version and roll back skills;
- quarantine unhealthy capabilities;
- revoke capabilities at runtime;
- enforce resource budgets;
- support cancellation and timeout;
- support dry runs where possible;
- preserve provenance and auditability;
- continue operating if a skill fails;
- support online/offline fallback;
- expose capability state to the Brain without filling its context window.

---

## 81. Binding architectural decisions

1. **Capability, tool, skill, model, and permission are separate concepts.**
2. **The Capability Registry is the source of truth for available abilities.**
3. **The Policy Engine is the source of truth for authorization.**
4. **The Execution Gateway is the only route to side-effecting tools.**
5. **The Brain proposes; system components validate and execute.**
6. **Capability discovery precedes skill creation.**
7. **Composition precedes generation.**
8. **Generated skills are untrusted until independently validated.**
9. **New skills are sandboxed before activation.**
10. **Capabilities can be hot-loaded and revoked without restarting the Cognitive OS.**
11. **Every capability has a lifecycle, version, provenance, and health state.**
12. **Tool results are validated before becoming trusted inputs.**
13. **Offline-capable implementations are preferred when they adequately satisfy the objective.**
14. **Online escalation is explicit and policy-controlled.**
15. **No LLM can grant itself permissions.**
16. **No generated skill can grant itself permissions.**
17. **The system must remain operational when an individual tool or skill fails.**
18. **The cheapest adequate model or algorithm should perform each capability step.**

---

## 82. Final architecture principle

The assistant should not think:

> "I know how to do this, therefore I can do it."

It should operate through:

```text
WHAT DO I NEED TO ACCOMPLISH?
          |
          v
WHAT CAPABILITY DOES THAT REQUIRE?
          |
          v
DO I HAVE THAT CAPABILITY?
          |
      +---+---+
      |       |
     YES      NO
      |       |
      v       v
HOW?       CAN I COMPOSE?
      |       |
      |    +--+--+
      |    |     |
      |   YES    NO
      |    |     |
      |    v     v
      | compose  CREATE/ACQUIRE
      |          |
      +-----+----+
            |
            v
       IS IT AUTHORIZED?
            |
            v
       CAN IT RUN SAFELY?
            |
            v
        EXECUTE
            |
            v
       VALIDATE RESULT
            |
            v
       UPDATE GOAL/MEMORY
```

That separation is what allows the Cognitive OS to become extensible, agentic, offline-first, and self-improving without turning the LLM itself into an uncontrolled operating-system process.
