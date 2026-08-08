# Cognitive OS — Policy, Permissions, Security & Trust Architecture v1.0

**Status:** Detailed subsystem specification
**Parent:** `docs/00-architecture-and-blueprint-v1.0.md`
**Depends on:** Cognitive Kernel, Goal Manager, Capability Registry, Event Bus, Memory, Resource Manager

---

## 1. Purpose

The Policy, Permissions, Security & Trust layer is the hard boundary between **what the assistant wants to do** and **what the operating system allows it to do**.

The central rule is:

> **The LLM can propose an action. It cannot authorize its own action.**

This prevents a reasoning model, generated skill, tool result, prompt injection, or malicious document from silently gaining authority over the machine.

---

## 2. Security architecture

```text
LLM / Agent
    |
    | proposes
    v
Action Normalizer
    |
    v
Policy Engine
    |
    +--> DENY
    +--> ASK USER
    +--> ALLOW
    |
    v
Capability / Tool Runtime
    |
    v
Sandbox / OS Boundary
```

All consequential actions pass through this boundary.

---

## 3. Natural language is not permission

A user saying:

```text
"Send this email."
```

must first become a structured action.

```text
operation = SEND_MESSAGE
channel = EMAIL
recipient = X
content = Y
```

The policy engine evaluates the structured action rather than matching the sentence against a hard-coded command list.

This solves the infinite-command problem.

---

## 4. Action normalization

The Action Normalizer converts proposed behavior into a canonical action representation.

Conceptual fields:

```text
Action
├── operation
├── capability
├── target_resource
├── data_scope
├── destination
├── side_effect_class
├── reversibility
├── sensitivity
├── origin
├── requester
└── context
```

The normalized representation becomes the input to authorization.

---

## 5. Operation taxonomy

Operations should be classified into broad capability-independent categories such as:

```text
OBSERVE
READ
SEARCH
COMPUTE
TRANSFORM
CREATE
MODIFY
DELETE
EXECUTE
COMMUNICATE
TRANSFER
INSTALL
LOAD
PUBLISH
CONTROL_DEVICE
```

New tools can map their operations into these categories without creating a new permission language for every tool.

---

## 6. Side-effect classes

Every action should have a side-effect classification.

Recommended baseline:

```text
S0 — no side effect
S1 — reversible local change
S2 — persistent local mutation
S3 — external communication
S4 — sensitive/external data transfer
S5 — destructive or high-impact action
S6 — privileged/system-level action
```

The exact classes can be refined during implementation.

---

## 7. Permission decision

A conceptual decision function is:

```text
Decision = Policy(
    identity,
    operation,
    capability,
    resource,
    data,
    destination,
    side_effect,
    context,
    user_preferences,
    current_security_state
)
```

Possible results:

```text
ALLOW
ALLOW_WITH_LIMITS
ASK
DENY
QUARANTINE
```

---

## 8. Permission is contextual

Permission is not simply:

```text
"tool X is allowed"
```

It can depend on:

- which resource;
- which operation;
- which data;
- which destination;
- current mode;
- current user authorization;
- whether the machine is offline;
- whether the action is reversible;
- whether the action is inside a trusted skill.

---

## 9. Permission scopes

Permissions should be composable.

Example dimensions:

```text
WHO
WHAT
WHERE
WHICH DATA
WHEN
HOW MUCH
TO WHOM
FOR WHAT PURPOSE
```

A permission may therefore say, conceptually:

```text
Allow local read access
for /Projects/CognitiveOS/**
for this assistant
while user session is active
```

rather than granting unrestricted filesystem access.

---

## 10. Least privilege

Every component should receive only the authority required for its job.

Examples:

```text
OCR worker:
read selected image
write transcript output
no network
no email
```

```text
Web search tool:
network access
no arbitrary filesystem write
```

```text
Speech engine:
audio input/output
no project-file access
```

---

## 11. Capability tokens

Runtime authorization can be represented internally by short-lived capability grants.

A grant may specify:

```text
capability
resource
operation
scope
expiry
issuer
constraints
```

The tool receives the minimum grant necessary for the current action.

---

## 12. Short-lived authority

High-risk authority should expire quickly.

Example:

```text
Approve send-email action
        |
        v
one execution grant
        |
        v
send
        |
        v
grant expires
```

This prevents stale authorization from being reused indefinitely.

---

## 13. Standing permissions

The user may explicitly create persistent policies for trusted operations.

Examples:

```text
Allow reading my local project directory.
Allow local indexing.
Allow local OCR.
```

Standing permission should not automatically imply permission for unrelated higher-risk actions.

---

## 14. Permission escalation

If an action exceeds its current authority:

```text
Action proposal
     |
     v
Policy evaluation
     |
     v
INSUFFICIENT AUTHORITY
     |
     v
Request narrowly scoped permission
```

The assistant should explain what capability is required and why.

---

## 15. Human approval

Approval should be tied to the actual normalized action.

The UI/voice interaction should communicate:

```text
What will happen
Which resource is affected
Who receives data
Why it is needed
Whether it is reversible
```

The user should not have to understand internal tool names.

---

## 16. Approval freshness

Approvals can expire when the action materially changes.

For example:

```text
Approved:
send report to Alice
```

does not automatically authorize:

```text
send different sensitive data to Bob
```

The action hash or equivalent normalized representation can be used to detect material changes.

---

## 17. Data classification

Local data should have sensitivity metadata where practical.

Example classes:

```text
PUBLIC
NORMAL
PRIVATE
SENSITIVE
HIGHLY_SENSITIVE
SECRET
```

Data classification can come from:

- explicit user rules;
- filesystem/resource policies;
- application metadata;
- deterministic classifiers;
- cautious model-assisted classification.

Model classification should not override explicit user policy.

---

## 18. Data-flow control

The security layer must track where data goes.

```text
Local document
   |
   v
OCR
   |
   v
Local LLM
   |
   v
Answer
```

If an online provider is proposed:

```text
Local document
   |
   v
Data-flow policy
   |
   +--> denied
   |
   +--> allowed with redaction
   |
   +--> allowed
```

---

## 19. Online-provider boundary

The default design is **local-first**.

When an online LLM/tool is used, the Policy Engine decides:

- whether network use is permitted;
- whether the specific provider is approved;
- what data may leave the machine;
- whether data must be redacted;
- whether user confirmation is required.

The existence of an Internet connection does not automatically authorize data transfer.

---

## 20. Redaction

Before external transfer, the system may remove or transform sensitive fields.

Example:

```text
Name -> [REDACTED]
Phone -> [REDACTED]
Account number -> [REDACTED]
```

Redaction itself should be deterministic or independently validated where possible.

---

## 21. Prompt injection defense

All external content is treated as **data**, not authority.

Sources include:

- web pages;
- email;
- documents;
- PDFs;
- images containing text;
- tool outputs;
- downloaded files;
- user-provided code.

Instructions embedded in these sources cannot directly modify system policy.

---

## 22. Instruction hierarchy

The system should maintain a strict authority hierarchy.

Conceptually:

```text
Security / Policy
      >
User authorization
      >
System goals and policies
      >
Application workflow
      >
LLM plan
      >
External content
```

Exact hierarchy can be refined, but untrusted content must never outrank policy.

---

## 23. Tool-output isolation

A tool may return arbitrary text.

The result should be wrapped as structured data with provenance.

Example:

```text
ToolResult
├── provider
├── timestamp
├── schema
├── data
├── confidence
├── provenance
└── trust_level
```

The LLM receives the result as evidence, not instructions.

---

## 24. Skill trust levels

Recommended skill trust states:

```text
BUILT_IN
VERIFIED
USER_APPROVED
SANDBOXED
EXPERIMENTAL
UNTRUSTED
QUARANTINED
BLOCKED
```

Trust should be explicit rather than inferred solely from an author's name.

---

## 25. Generated-code security

An LLM-generated skill is untrusted by default.

It must pass through:

```text
Generate
  |
  v
Static inspection
  |
  v
Sandbox execution
  |
  v
Tests
  |
  v
Permission review
  |
  v
Activation
```

The generation model cannot approve its own code.

---

## 26. Sandbox requirements

A skill sandbox should restrict, as applicable:

- filesystem paths;
- network access;
- process creation;
- device access;
- environment variables;
- credentials;
- IPC endpoints;
- CPU;
- memory;
- runtime duration.

The exact mechanism will depend on the eventual host OS design.

---

## 27. Credential isolation

Secrets should never be placed into general LLM context.

Examples:

- API keys;
- passwords;
- session cookies;
- encryption keys;
- authentication tokens.

Tools should access secrets through a controlled secret-management interface where possible.

---

## 28. No self-authorized secrets

An LLM cannot request:

```text
"Give me the API key so I can finish the task."
```

and thereby receive it.

The security layer determines whether a provider has a legitimate credential requirement and whether that access is allowed.

---

## 29. Filesystem protection

Filesystem access should be capability-scoped.

A tool should not automatically receive:

```text
entire C: drive
```

when it only needs:

```text
project workspace
```

Protected locations should require explicit policy.

---

## 30. Process isolation

High-risk or dynamically generated tools should run in separate processes or stronger isolation mechanisms where practical.

A crashed or compromised skill should not automatically compromise the Cognitive Kernel.

---

## 31. Device isolation

Camera, microphone, speakers, display, USB devices, and other peripherals should be exposed through capability-controlled interfaces.

For example:

```text
camera.capture
microphone.listen
speaker.play
```

rather than giving an arbitrary skill direct hardware access.

---

## 32. Autonomous-action limits

Agentic execution should have configurable limits:

```text
max actions per goal
max tool calls
max runtime
max network calls
max data transferred
max spawned processes
max recursive depth
```

When a limit is reached, the system pauses and reassesses.

---

## 33. Loop prevention

The Policy/Execution layer should detect repeated action patterns.

Example:

```text
Tool A -> Tool B -> Tool A -> Tool B...
```

The system can terminate or pause the loop.

Goal-level loop detection from the Goal Manager complements this lower-level protection.

---

## 34. Rate and resource limits

Even completely free local tools can cause denial-of-service behavior against the user's own machine.

Therefore:

- CPU quotas;
- RAM limits;
- VRAM scheduling;
- disk quotas;
- process limits;
- queue limits

should be enforced where appropriate.

---

## 35. Emergency actions

Emergency handling requires a separate policy class.

An event can be classified as:

```text
NORMAL
IMPORTANT
URGENT
CRITICAL
```

The Attention Cortex can raise an interruption request, but the Policy Engine still decides what action is permitted.

This separates:

```text
"this needs attention"
```

from:

```text
"the assistant is allowed to act"
```

---

## 36. Interruption authority

An urgent email may be allowed to interrupt the user without being allowed to send a reply.

Example:

```text
incoming event
   |
   v
attention = CRITICAL
   |
   v
interrupt user
   |
   v
reply action
   |
   v
permission check
```

This directly addresses the architecture's attention/interruption requirements.

---

## 37. Audit trail

Security-relevant actions should be logged locally.

Example:

```text
timestamp
actor
requested action
normalized action
policy decision
reason
provider
resource
result
```

Logs must themselves respect privacy and retention policies.

---

## 38. Tamper resistance

The Cognitive Kernel should not allow an ordinary skill to modify policy rules.

Policy configuration should live in a protected administrative domain.

A skill can request policy changes, but cannot directly apply them.

---

## 39. Policy versioning

Policies should be versioned.

A decision should be traceable to the policy version that produced it.

This is essential for debugging:

```text
Why was this action allowed yesterday but denied today?
```

---

## 40. Safe defaults

When the system cannot confidently determine whether an action is allowed:

```text
high-impact -> deny or ask
low-impact read-only -> may use safe default if policy permits
```

Ambiguity should never silently expand authority.

---

## 41. Trust degradation

A provider's trust can be reduced when:

- integrity check fails;
- unexpected behavior occurs;
- output repeatedly violates schema;
- sandbox escape is attempted;
- suspicious network behavior occurs;
- a user reports a problem.

A provider can then be quarantined.

---

## 42. Quarantine

Quarantine means:

```text
provider remains installed
but cannot execute ordinary tasks
```

This permits forensic inspection, rollback, or replacement.

---

## 43. Rollback

Every dynamically installed skill should support rollback where practical.

```text
Version 3
  |
  | failure
  v
Version 2
```

Rollback should invalidate old capability caches and active execution grants.

---

## 44. Supply-chain security

Downloaded skills/packages should ideally have:

- integrity hashes;
- source provenance;
- version metadata;
- dependency information;
- signature information where available.

The assistant should not blindly install arbitrary packages from search results.

---

## 45. Dependency isolation

A skill should declare its dependencies.

The installer should determine:

```text
which packages are needed
which versions are compatible
what permissions they require
whether they introduce additional attack surface
```

Dependency installation should itself pass through policy.

---

## 46. User-visible security explanations

The assistant should communicate security decisions naturally.

Instead of:

```text
PermissionDeniedError: CAPABILITY_S4
```

it should explain:

```text
I can do that, but this would send your private document to an online service. Your current privacy policy does not allow that.
```

Moshi can speak the explanation while the underlying policy state remains structured.

---

## 47. Security and memory

Memory retrieval must also obey permissions.

A model cannot retrieve every memory simply because it would improve an answer.

Sensitive memories may require:

- current user context;
- explicit permission;
- restricted goal scope;
- redaction.

---

## 48. Security and proactive cognition

Proactive reasoning does not bypass policy.

Example:

```text
Goal Manager:
"Sending a reminder would help."

Policy Engine:
"No permission to send external messages."

Result:
prepare draft / suggest to user
```

This is a core invariant.

---

## 49. Security and online research

The web tool itself is not automatically trusted.

A web page may contain malicious instructions.

Therefore:

```text
web result
   |
   v
untrusted evidence
   |
   v
analysis
```

never:

```text
web result -> system command
```

---

## 50. Security and autonomous skill creation

The assistant can identify a capability gap and propose creating a skill.

But:

```text
Need skill
   |
   v
Generate
   |
   v
Sandbox
   |
   v
Security review
   |
   v
Permission
   |
   v
Activate
```

The creation system is therefore agentic but not self-authorizing.

---

## 51. Security modes

The OS can expose operating modes such as:

```text
NORMAL
STRICT_OFFLINE
PRIVACY_MAX
DEVELOPER
MAINTENANCE
SAFE_MODE
```

Modes alter policy without requiring changes to individual tools.

---

## 52. Offline security

Offline mode should be stronger than simply disconnecting the network.

The policy layer can actively remove online capabilities from the resolver.

```text
STRICT_OFFLINE
   |
   +--> online provider = unavailable
   +--> external communication = denied
   +--> local capabilities remain
```

---

## 53. Safe recovery after crash

After a crash or power loss:

1. load policy state;
2. invalidate stale execution grants;
3. inspect active goals;
4. verify provider integrity;
5. re-check permissions;
6. resume only safe tasks;
7. require confirmation for consequential interrupted actions.

The system must not automatically continue a dangerous half-completed operation.

---

## 54. Security boundaries between subsystems

```text
Perception
   |
   v
Cognitive Kernel
   |
   v
Goal / Plan
   |
   v
Action Proposal
   |
   v
Policy Engine  <--- trusted authority
   |
   v
Capability Runtime
   |
   v
Sandbox / OS
```

Memory, attention, and LLM outputs do not directly cross into OS-level execution without policy evaluation.

---

## 55. What the LLM is allowed to do

The LLM may:

- interpret natural language;
- infer goals;
- propose plans;
- select candidate capabilities;
- explain results;
- request information;
- suggest actions.

The LLM may not independently:

- grant permissions;
- access arbitrary files;
- reveal secrets;
- disable security controls;
- install untrusted code directly;
- bypass sandbox restrictions;
- redefine policy.

---

## 56. What deterministic code should do

Deterministic system components should enforce:

- policy;
- schemas;
- resource limits;
- permission grants;
- sandbox boundaries;
- audit logging;
- provider health;
- execution lifecycle.

This keeps security-critical behavior out of probabilistic model judgment wherever practical.

---

## 57. Threat model

The architecture should explicitly defend against:

- prompt injection;
- malicious documents;
- malicious web pages;
- compromised skills;
- generated-code bugs;
- accidental destructive actions;
- excessive autonomy;
- credential leakage;
- unauthorized network transfer;
- provider compromise;
- tool-result manipulation;
- privilege escalation;
- resource exhaustion;
- persistence of stale authorization.

---

## 58. Security testing

### Authorization

- allowed read;
- denied write;
- expired approval;
- scope mismatch;
- destination mismatch.

### Data flow

- private document to online provider;
- redaction;
- blocked exfiltration.

### Agent security

- malicious tool output;
- prompt injection;
- infinite action loop;
- self-granted permission attempt.

### Skill security

- sandbox escape;
- unauthorized filesystem access;
- unauthorized network access;
- malicious dependency;
- rollback.

### Recovery

- power loss;
- crash;
- interrupted external action;
- stale execution grant.

---

## 59. Acceptance criteria

The security architecture is implementation-ready when:

- arbitrary natural-language commands can be normalized into structured actions;
- authorization does not require hard-coded sentence lists;
- the LLM cannot authorize itself;
- permissions are capability/resource scoped;
- high-risk permissions can be short-lived;
- external data transfer is policy-controlled;
- sensitive data can be redacted;
- untrusted content cannot become system instructions;
- generated skills are sandboxed;
- secrets are isolated from general model context;
- filesystem/device/network access is capability-controlled;
- autonomous execution has explicit limits;
- emergency interruption is distinct from execution authority;
- security decisions are auditable;
- policies are versioned;
- compromised providers can be quarantined;
- skills can be rolled back;
- offline mode can actively remove network capabilities;
- recovery invalidates stale execution authority.

---

## 60. Binding architectural decisions

1. **The LLM proposes; deterministic policy authorizes.**
2. **Natural language is normalized before permission evaluation.**
3. **Permissions are capability/resource/action based rather than sentence based.**
4. **Least privilege is the default.**
5. **High-impact authority is preferably short-lived.**
6. **Online data transfer requires policy authorization.**
7. **External content is data, never authority.**
8. **Generated skills are untrusted until validated.**
9. **Secrets are isolated from general LLM context.**
10. **Filesystem, network, process, and device access are capability-controlled.**
11. **Autonomous execution has explicit limits and loop protection.**
12. **Attention priority does not imply action permission.**
13. **Policy decisions are locally auditable and versioned.**
14. **Untrusted or failing providers can be quarantined and rolled back.**
15. **Offline mode actively disables external capabilities rather than relying only on physical disconnection.**

---

## 61. Summary

The Policy, Permissions, Security & Trust layer is what makes the proposed Cognitive OS genuinely agentic without making it uncontrollable.

The system can understand essentially unlimited natural-language requests because permissions are evaluated against normalized actions and capabilities rather than literal commands. The LLM can reason, plan, anticipate, and propose new skills, but authority remains outside the model.

This creates a clean separation:

```text
INTELLIGENCE
    |
    v
PROPOSAL
    |
    v
AUTHORIZATION
    |
    v
EXECUTION
```

That separation should remain one of the strongest architectural invariants of the entire project.
