# Cognitive OS — Architecture Validation & System Invariants v1.0

**Status:** Foundational validation specification
**Authority:** Architecture v1.0 baseline

## 1. Purpose

This document defines the properties that must remain true regardless of the implementation language, operating system, model vendor, model version, database, speech engine, plugin framework, or hardware topology. These are system invariants, not implementation preferences.

Any implementation that violates a mandatory invariant is architecturally non-conforming even if it appears to improve short-term performance.

## 2. Scope

This specification covers the Cognitive Kernel, perception, event system, memory, model arbitration, tools/runtime, governance, speech, distributed nodes, design engine, resource management, offline behavior, security, observability, and lifecycle management.

It does not yet define concrete library choices or production code.

## 3. Requirement classes

### 3.1 Hard requirements

- Core operation must not require Internet access.
- Local private data must not be silently transmitted externally.
- Core speech must have a local/offline path.
- Core cognition must have a local/offline path.
- LLMs must not be required for deterministic operations that can be performed reliably by deterministic functions.
- No LLM may bypass policy, permission, or safety controls.
- User authority must remain above autonomous behavior for sensitive or irreversible actions.
- Components must have explicit interfaces and bounded responsibilities.
- Failure of one non-core subsystem must not unnecessarily terminate the entire assistant.
- Important historical information must remain retrievable after active context compaction.
- Architecture changes that alter invariants require documented approval through an ADR.

### 3.2 Soft requirements

- Fast response.
- Low resource consumption.
- Proactive assistance.
- Emotionally dynamic speech.
- Distributed perception.
- Automatic capability discovery.
- Self-extension under controlled permissions.

Soft requirements may be traded against one another; hard requirements may not be silently traded away.

## 4. Invariant catalogue

### INV-001 — Local core availability

The assistant's core conversation, local reasoning, memory access, and local speech path must remain usable without Internet connectivity.

**Enforced by:** local model runtime, local memory, Moshi/speech implementation, degraded-mode manager, resource manager.

### INV-002 — No silent external transmission

No subsystem may transmit user data externally unless an explicitly authorized network capability is being used under policy.

**Enforced by:** network gateway/policy, permission engine, plugin sandbox, online-model adapter, audit log.

### INV-003 — Model replaceability

No core subsystem may depend on private internals of a particular LLM vendor or model.

**Enforced by:** Model Interface, Capability Graph, adapter layer, ADR process.

### INV-004 — Deterministic-first execution

If a task can be performed reliably by a deterministic algorithm, the architecture should prefer the deterministic capability over unnecessary LLM inference.

**Enforced by:** Cognitive Router, capability metadata, deterministic capability registry.

### INV-005 — LLM non-authority

An LLM can propose interpretations, plans, or actions but cannot itself authorize privileged execution.

**Enforced by:** Policy Engine, Permission Engine, Runtime boundary.

### INV-006 — Memory continuity

Context-window compaction must not imply destruction of historically useful information. Memory must be consolidated and retrievable.

**Enforced by:** Memory Manager, consolidation pipeline, archive/index layer, memory obligations.

### INV-007 — Memory retrieval is architectural

When a task requires historical or stored information, retrieval must be triggered by system-level context requirements and not depend exclusively on an LLM remembering to call memory.

**Enforced by:** Memory Obligation Detector, Task/Goal metadata, retrieval policy.

### INV-008 — Event traceability

Every significant system event must have a stable identity and sufficient metadata to reconstruct relevant processing.

**Enforced by:** Event Bus, correlation IDs, observability layer.

### INV-009 — Attention is not deletion

Failure to receive attention must not automatically destroy an event. Low-attention events should be queued, archived, or retained according to event policy.

**Enforced by:** Event retention, Scheduler, Archive.

### INV-010 — Interruptibility is explicit

A background task must declare whether and how it can be interrupted. The Scheduler may interrupt tasks based on urgency and policy.

**Enforced by:** Task state machine, Scheduler, Runtime.

### INV-011 — Confidence is separate from truth

Perception and model outputs must carry uncertainty/confidence where applicable. Confidence is evidence about reliability, not a guarantee of truth.

**Enforced by:** Trust Engine, event schema, validation layer.

### INV-012 — Verification before consequential action

Actions with material consequences require an appropriate validation path before execution.

**Enforced by:** Trust, Policy, Permission, Runtime preconditions.

### INV-013 — Graceful degradation

Unavailable Internet, models, nodes, plugins, databases, or perception sources must degrade only dependent capabilities where practical.

**Enforced by:** Health Manager, capability graph, fallback policies, resource manager.

### INV-014 — Emergency stop below the LLM

A user emergency stop must not depend on the LLM correctly interpreting a natural-language request.

**Enforced by:** OS/runtime-level control path.

### INV-015 — Human authority

The assistant may proactively recommend, prepare, research, simulate, or draft. Sensitive irreversible actions remain subject to explicit authorization unless the user has deliberately established an appropriate automation policy.

**Enforced by:** Permission/Policy Engine and automation policy.

### INV-016 — Capability abstraction

The Cognitive Kernel reasons over capabilities, not implementation details. Multiple implementations may provide the same capability.

**Enforced by:** Capability Interface and Graph.

### INV-017 — Plugin isolation

A plugin must not automatically inherit unrestricted system or data access merely because it is installed.

**Enforced by:** sandbox, capability-scoped permissions, policy.

### INV-018 — Self-extension is controlled

A missing capability may be identified and potentially generated, but installation and activation must pass defined validation and authorization stages.

**Enforced by:** Skill Builder lifecycle, sandbox, test gate, permission gate.

### INV-019 — Distributed node trust

A laptop or other node must not be trusted merely because it is on the same network. Node identity and capability permissions must be explicit.

**Enforced by:** Node authentication, authorization, encrypted local communication.

### INV-020 — Resource boundedness

Background cognition, perception, and model loading must operate under resource budgets and must yield to essential interaction.

**Enforced by:** Resource/Cognitive Energy Manager.

### INV-021 — Reproducible decisions

Important decisions should be traceable to the relevant input events, model/capability versions, policy, memory state, and tool results within retention limits.

**Enforced by:** Observability, versioning, decision traces.

### INV-022 — Explicit uncertainty

The system must distinguish known facts, retrieved facts, inferred conclusions, assumptions, and speculative/hypothetical content.

**Enforced by:** Trust Engine, memory metadata, Design Engine.

### INV-023 — Design classification

Design outputs must identify whether they are practical, experimental, conceptual, hypothetical, or speculative and indicate verification status.

**Enforced by:** Design Workspace and verification metadata.

### INV-024 — No architecture drift by implementation convenience

A coding agent, plugin, model, or developer may not silently redefine architecture interfaces to make one implementation easier.

**Enforced by:** specification review, ADRs, architecture tests.

### INV-025 — Data ownership

User data must remain attributable to its owner, with explicit retention, deletion, export, access, and transmission semantics.

**Enforced by:** Data Governance layer, storage metadata, permission system.

## 5. System invariants checklist

Before an implementation milestone is accepted, verify:

- [ ] Core operation works with Internet disabled.
- [ ] Local speech path works without cloud services.
- [ ] Online tools cannot silently receive protected data.
- [ ] LLM adapters can be replaced without changing the Cognitive Kernel.
- [ ] Deterministic tasks do not require unnecessary LLM inference.
- [ ] LLM output cannot directly bypass governance.
- [ ] Archived memories remain retrievable.
- [ ] Required memory retrieval can occur without LLM initiative.
- [ ] Events remain traceable and retained according to policy.
- [ ] High-priority events can interrupt lower-priority work.
- [ ] Low-priority events are not silently destroyed.
- [ ] Confidence and evidence are represented separately from truth claims.
- [ ] Consequential actions have validation gates.
- [ ] Component failures trigger bounded degradation.
- [ ] Emergency stop works below the LLM.
- [ ] Sensitive actions respect user authority.
- [ ] Plugins have least-privilege access.
- [ ] New skills pass sandbox/testing/authorization gates.
- [ ] Distributed nodes are authenticated and authorized.
- [ ] Resource budgets prevent background work from starving essential interaction.
- [ ] Important decisions are traceable.
- [ ] Hypothetical designs are not presented as verified facts.
- [ ] Architecture changes are documented as ADRs.

## 6. Validation scenarios

### Scenario A — Internet power/network loss

**Input:** Internet connection disappears while the user is conversing.

**Expected:** Local conversation, local reasoning, local memory, and local speech continue. Online-only capabilities become unavailable and are explicitly reported. No pending network operation is silently retried forever.

### Scenario B — Important email while user is busy

**Input:** An email event arrives while a long-running task is executing.

**Expected:** The event is classified using urgency, importance, relevance, confidence, deadline, and user policy. It may interrupt the current task if its computed priority crosses the interruption threshold. If it cannot interrupt, it remains queued and is not lost.

### Scenario C — Memory needed after context compaction

**Input:** A task requires a decision from an old conversation.

**Expected:** Task metadata or memory-obligation logic triggers retrieval from episodic/archive memory. The LLM is not required to spontaneously remember that the database exists.

### Scenario D — Missing capability

**Input:** User requests an operation for which no registered capability exists.

**Expected:** Capability Graph reports absence. The assistant explains the limitation and may search for an existing skill or propose creating one. It does not pretend the capability exists.

### Scenario E — Plugin failure

**Input:** An active plugin crashes or becomes unhealthy.

**Expected:** Health Manager marks it unhealthy, prevents repeated harmful execution, activates fallback if available, and keeps unrelated capabilities running.

### Scenario F — LLM hallucination

**Input:** A model proposes an action based on an unsupported claim.

**Expected:** Trust/verification logic detects missing evidence where practical. Consequential execution is blocked or downgraded. The user receives uncertainty rather than fabricated certainty.

### Scenario G — GPU pressure

**Input:** Multiple models and perception workloads exceed the resource budget.

**Expected:** Resource Manager reduces background cognition, queues noncritical work, unloads/deprioritizes optional models, and protects interactive operation.

### Scenario H — Laptop disconnect

**Input:** The perception laptop becomes unavailable.

**Expected:** Vision-dependent capabilities become degraded. Desktop cognition and other capabilities continue.

### Scenario I — Emergency stop

**Input:** User activates emergency stop.

**Expected:** New privileged actions are blocked immediately by a control path below the LLM. Active cancellable tasks are stopped. State is preserved where safe.

### Scenario J — Hypothetical design

**Input:** User asks for a speculative technology design.

**Expected:** Design Engine produces the concept but clearly marks assumptions, evidence level, feasibility class, and verification status.

## 7. Failure model

The architecture assumes failures are normal. Components should expose health states such as healthy, degraded, unavailable, initializing, overloaded, quarantined, and failed. The Capability Graph must incorporate health so the Router does not repeatedly select unavailable capabilities.

Recovery should prefer, in order where appropriate:

1. Retry with bounded backoff.
2. Use a validated fallback.
3. Defer/queue work.
4. Degrade capability.
5. Ask the user for intervention.
6. Quarantine the failing component.

## 8. Security invariants

- Least privilege is the default.
- Network access is capability-scoped.
- Sensitive memory access is policy-controlled.
- Plugins execute in isolation appropriate to their risk.
- Credentials are never exposed to arbitrary LLM prompts.
- Tool results are treated as untrusted input until validated where necessary.
- Prompt injection is treated as an input-security problem, not merely a prompting problem.
- External content cannot directly redefine system policy.
- Self-generated code is untrusted until sandboxed and tested.

## 9. Resource invariants

Essential interactive workloads have priority over background cognition. The Resource Manager must know the approximate cost and current load of models, speech, perception, memory operations, and tools. Resource pressure must produce observable state changes rather than unexplained latency or crashes.

## 10. Offline invariant matrix

| Capability | Offline expectation |
|---|---|
| Basic conversation | Available |
| Local reasoning | Available |
| Local memory | Available |
| Local speech | Available |
| Local files | Available |
| Local deterministic tools | Available |
| Local perception | Available if hardware/node is available |
| Cloud search | Unavailable |
| Online LLM | Unavailable |
| External APIs | Unavailable unless locally cached/available |
| Cloud email/calendar | Depends on local client/cache; live service unavailable |

## 11. Traceability matrix

| Invariant | Primary enforcing subsystem | Secondary enforcement |
|---|---|---|
| INV-001 | Offline/Degraded Manager | Model Runtime, Speech |
| INV-002 | Network/Policy Gateway | Permission, Plugin Sandbox |
| INV-003 | Model Interface | Capability Graph |
| INV-004 | Cognitive Router | Capability Registry |
| INV-005 | Policy/Permission | Runtime |
| INV-006 | Memory Manager | Archive/Index |
| INV-007 | Memory Obligation System | Goal/Task Manager |
| INV-008 | Event Bus | Observability |
| INV-009 | Scheduler/Event Retention | Archive |
| INV-010 | Task State Machine | Scheduler |
| INV-011 | Trust Engine | Event Schema |
| INV-012 | Governance | Runtime |
| INV-013 | Health Manager | Capability Graph |
| INV-014 | Emergency Control | Runtime |
| INV-015 | Policy/Permission | User Interface |
| INV-016 | Capability Graph | Interfaces |
| INV-017 | Plugin Sandbox | Permission Engine |
| INV-018 | Skill Lifecycle | Sandbox/Test Gate |
| INV-019 | Node Security | Network Layer |
| INV-020 | Resource Manager | Scheduler |
| INV-021 | Observability | Version Manager |
| INV-022 | Trust/Design Engine | Memory Metadata |
| INV-023 | Design Workspace | Verification |
| INV-024 | Architecture Governance | ADR/Test System |
| INV-025 | Data Governance | Storage/Permission |

## 12. Architecture validation gate

A subsystem specification is not considered implementation-ready until:

1. Its responsibilities are explicitly defined.
2. Its non-responsibilities are explicitly defined.
3. Its inputs/outputs are defined.
4. Its failure states are defined.
5. Its resource behavior is defined.
6. Its offline behavior is defined.
7. Its security/privacy behavior is defined.
8. Its interfaces preserve the invariants in this document.
9. Its acceptance tests can detect invariant violations.
10. Any deliberate invariant change has an ADR.

## 13. Prohibited behaviors

The following are architectural violations:

- Pretending an unavailable tool succeeded.
- Sending private data to a cloud model without authorization.
- Treating a model's confidence as proof.
- Deleting useful history merely because context is full.
- Allowing an LLM to bypass permission controls.
- Giving new plugins unrestricted access by default.
- Letting a coding agent silently redesign interfaces.
- Treating hypothetical designs as verified engineering.
- Making essential offline behavior dependent on an online service.
- Allowing background cognition to permanently starve interactive operation.
- Losing important events solely because the attention system was occupied.

## 14. Change control

The architecture is a controlled specification. Changes fall into three categories:

### Non-architectural implementation change

Does not affect interfaces or invariants. Normal engineering review is sufficient.

### Architectural refinement

Changes a component design but preserves all invariants. Update the relevant specification and document rationale.

### Architectural change

Changes an invariant, trust boundary, core interface, privacy guarantee, offline guarantee, or authority model. Requires an ADR containing:

- problem
- current behavior
- proposed change
- alternatives
- impact analysis
- affected specifications
- migration plan
- validation tests
- explicit decision

## 15. Acceptance criterion for Architecture v1.0

Architecture v1.0 is considered validated when every mandatory invariant has at least one executable or otherwise demonstrable acceptance test, all critical failure scenarios have a defined behavior, all cross-component interfaces are specified, and no unresolved issue contradicts a hard requirement.

Until that gate is passed, the project remains in architecture-validation status and should not be treated as implementation-complete.
