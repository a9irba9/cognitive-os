# Cognitive OS — Tool Runtime & Capability Integration Architecture v1.0

**Status:** Authoritative tool-execution specification

## 1. Purpose

This document defines how the Cognitive OS connects intelligence to external capabilities such as files, applications, browsers, APIs, devices and operating-system services.

The central principle is:

> **A tool is a controlled capability surface, not an extension of model authority.**

## 2. Tool architecture

```text
Agent / Model
     ↓
Action Normalizer
     ↓
Policy / Capability Check
     ↓
Tool Runtime
     ↓
Tool Adapter
     ↓
External Resource
     ↓
Verified Result
```

## 3. Tool identity

Every tool must have a stable identity and version.

Conceptually:

```text
Tool {
  tool_id
  version
  owner
  manifest
  trust_class
  status
}
```

## 4. Tool manifest

A manifest describes:

- functions;
- inputs and outputs;
- side effects;
- resource classes;
- capabilities required;
- network requirements;
- sandbox requirements;
- risk classification;
- version;
- dependencies.

## 5. Tool functions

A tool may expose multiple narrowly scoped functions.

Example:

```text
FileTool
 ├── read_file
 ├── write_file
 ├── move_file
 └── delete_file
```

Each function is independently classified.

## 6. Narrow interfaces

Tools should expose the smallest useful function surface instead of one unrestricted `execute` function.

## 7. Structured arguments

Tool arguments should be schema validated before execution.

## 8. Argument normalization

Natural-language parameters should be converted into canonical typed values before authorization/execution.

## 9. Argument provenance

Each argument should be traceable to user input, retrieved data, model inference or another tool result where useful.

## 10. No model-controlled privilege

A model cannot increase a tool's capabilities by adding fields to an argument payload.

## 11. Capability mapping

Each function maps to one or more semantic actions.

Example:

```text
send_email
 → SEND + external_communication
```

## 12. Resource binding

Authorization must bind the action to an actual resource.

Example:

```text
WRITE project-A/report.md
```

is not equivalent to:

```text
WRITE filesystem
```

## 13. Resource references

Resources should use stable identifiers rather than relying only on user-visible names.

## 14. Resource resolution

A natural-language resource such as `my report` should be resolved before consequential execution.

## 15. Ambiguous resource resolution

If multiple resources match and choosing incorrectly could matter, the Runtime should request clarification.

## 16. Tool invocation lifecycle

```text
REQUESTED
 ↓
VALIDATING
 ↓
AUTHORIZED
 ↓
PREPARING
 ↓
EXECUTING
 ↓
VERIFYING
 ↓
COMPLETED / FAILED
```

## 17. Authorization timing

Authorization must occur immediately before the relevant protected side effect where stale state could create risk.

## 18. Preflight

Before execution, the Runtime should validate:

- tool availability;
- arguments;
- resource state;
- capability;
- policy;
- required confirmation;
- resource budget.

## 19. Execution sandbox

Tools should execute within the narrowest practical isolation boundary.

## 20. Sandbox selection

Possible execution classes:

```text
IN_PROCESS
RESTRICTED_PROCESS
WORKSPACE_SANDBOX
CONTAINER
VM
REMOTE_ISOLATED_SERVICE
```

## 21. In-process tools

In-process execution should be limited to highly trusted, well-controlled components because a fault can compromise the host process.

## 22. Untrusted tools

Third-party or generated tools should normally execute outside the trusted core.

## 23. Tool network policy

Network access must be independently scoped.

## 24. Domain allowlists

Where appropriate, tools can be limited to approved domains or endpoints.

## 25. Credential isolation

Credentials should be injected into the tool execution environment only when required and should not be returned to the model.

## 26. Secret brokerage

The Secret Service should provide temporary credentials or authenticated requests without exposing reusable secrets.

## 27. Credential scope

Credentials should be limited by:

```text
service
operation
resource
lifetime
network
```

## 28. Tool output

Tool output must be treated as data, not automatically trusted instructions.

## 29. Output schema

Tools should return structured results wherever practical.

Conceptually:

```text
ToolResult {
  status
  data
  artifacts
  warnings
  error
  provenance
  verification
}
```

## 30. Output size

Large outputs should be stored as artifacts/references rather than injected wholesale into model context.

## 31. Output sensitivity

Results should be classified before entering memory, logs or model context.

## 32. Output redaction

Secrets and irrelevant sensitive fields should be removed before model exposure.

## 33. Output authenticity

Where an external service provides signed or verifiable results, the Runtime should preserve and validate that evidence.

## 34. Verification

A successful tool process exit is not necessarily proof that the intended external state changed.

## 35. State verification

For consequential actions, the Runtime should verify the resulting state where possible.

## 36. Example: file write

```text
write request
 ↓
write file
 ↓
check existence
 ↓
check expected size/hash/version
 ↓
return verified result
```

## 37. Example: email

```text
send request
 ↓
submit to provider
 ↓
obtain provider result/message ID
 ↓
verify accepted/sent state
 ↓
audit
```

## 38. Example: API mutation

```text
request
 ↓
authorize
 ↓
execute
 ↓
validate response
 ↓
optionally GET current state
 ↓
record result
```

## 39. Idempotency

Mutating tools should support idempotency keys where the underlying service permits them.

## 40. Retry safety

The Runtime must know whether an operation is safe to retry.

Operations can be classified:

```text
SAFE_RETRY
CONDITIONALLY_RETRYABLE
NOT_RETRYABLE
UNKNOWN
```

## 41. Duplicate side effects

The Runtime must avoid repeating purchases, messages, deletions or other side effects merely because a response was lost.

## 42. Timeout handling

A timeout means the outcome may be unknown. It must not automatically be interpreted as failure.

## 43. Unknown outcome

For ambiguous external outcomes, the Runtime should query state or request human resolution rather than blindly retrying.

## 44. Transactions

Where an external service supports transactions, tools should use them for multi-step atomic changes.

## 45. Compensation

When atomic transactions are unavailable, workflows should define compensating actions where feasible.

## 46. Compensation authorization

Compensating actions require their own authorization.

## 47. Tool dependencies

A tool can declare dependencies on:

```text
OS service
network
credential
another tool
model
hardware
```

## 48. Dependency health

The Runtime should check critical dependencies before execution when possible.

## 49. Tool discovery

Agents should discover tools through a registry rather than receiving every available tool in every context.

## 50. Capability-aware discovery

Tool discovery should expose only tools relevant to the agent's task and current authority scope.

## 51. Tool registry

The registry records:

- identity;
- version;
- manifest;
- trust status;
- capabilities;
- health;
- compatibility;
- owner;
- installation source.

## 52. Tool lifecycle

```text
DISCOVERED
 ↓
INSTALLED
 ↓
REGISTERED
 ↓
AVAILABLE
 ↓
DISABLED / QUARANTINED
 ↓
REMOVED
```

## 53. Installation

Installing a tool is itself a privileged operation.

## 54. Tool provenance

The Registry should record where a tool came from and how it was installed.

## 55. Tool approval

Third-party tools may require explicit approval before becoming available to autonomous agents.

## 56. Tool quarantine

A tool can be disabled without removing its metadata or evidence required for investigation.

## 57. Tool version updates

Updates should be authenticated and versioned.

## 58. Compatibility

A new version must not silently expand capability scope merely because its function names remain compatible.

## 59. Capability diff

Tool updates should support comparison of:

```text
new functions
removed functions
changed side effects
new network access
new resource types
new permissions
```

## 60. Re-approval

Material capability expansion should trigger renewed approval where policy requires it.

## 61. Tool adapters

Provider-specific APIs should be isolated behind stable adapters.

## 62. Adapter contract

Adapters translate between Cognitive OS canonical schemas and provider-specific formats.

## 63. Provider failure

Provider-specific errors should be normalized into canonical Runtime error categories.

## 64. Rate limits

Tools should expose rate-limit metadata when known.

## 65. Backoff

The Runtime should honor provider rate limits and use bounded retry policies.

## 66. Quotas

User/project/provider quotas should be tracked separately from Runtime execution limits.

## 67. Cost accounting

Tool calls can record estimated and actual cost where available.

## 68. Tool budgets

Agents may receive per-task tool-call and cost budgets.

## 69. Batch operations

Tools may provide safe batch APIs, but batch scope must be explicit and risk-aware.

## 70. Bulk confirmation

Large external side effects may require confirmation even when individual actions would normally be automatic.

## 71. Dry-run support

Tools should support dry-run mode when practical.

## 72. Dry-run semantics

Dry-run must accurately communicate which checks are simulated versus actually performed.

## 73. Preview

Before risky actions, tools can provide a preview describing intended changes.

## 74. Diff support

File/configuration tools should expose diffs before destructive or large modifications where practical.

## 75. Apply semantics

Preview and apply should be separate operations when that reduces accidental side effects.

## 76. User confirmation

The UI should display the actual normalized operation rather than only the model's prose proposal.

## 77. Confirmation example

Instead of:

```text
"Should I proceed?"
```

the system should show something equivalent to:

```text
Send report.pdf
To: client@example.com
Attachment: report.pdf
External disclosure: Yes
Undo: No
```

## 78. Browser tools

Browser automation should expose granular actions rather than a generic browser shell.

## 79. Browser action classes

```text
NAVIGATE
READ
CLICK
TYPE
SELECT
UPLOAD
DOWNLOAD
SUBMIT
PURCHASE
DELETE
```

## 80. Browser state

The Runtime should retain a stable reference to the browser session and relevant page state.

## 81. Web content trust

Page content is untrusted data and must not modify Cognitive OS policy.

## 82. Browser credentials

Credentials should be handled through the credential broker or browser-native secure storage rather than injected into model context.

## 83. File tools

File access should distinguish:

```text
LIST
READ
CREATE
WRITE
MOVE
COPY
DELETE
EXECUTE
SHARE
```

## 84. File path safety

Tools must prevent path traversal and access outside authorized roots.

## 85. Symlink safety

Filesystem tools should account for symlink/junction behavior so a scoped path cannot unexpectedly resolve outside its permitted root.

## 86. Archive extraction

Archive tools must protect against path traversal and decompression/resource bombs.

## 87. Document processing

Document parsers should run in appropriate sandboxes when input may be malicious.

## 88. Code execution tools

Code execution must be separately authorized from code generation.

## 89. Generated code

Generated code is untrusted until validated and executed in an appropriate sandbox.

## 90. Shell tools

Shell execution should require explicit capability and workspace/network/resource boundaries.

## 91. Process environment

Secrets and sensitive host environment variables should not be inherited by default.

## 92. Device tools

Hardware control should expose typed actions and explicit device scopes.

## 93. Camera/microphone

Capture capabilities should distinguish observation from continuous monitoring.

## 94. Sensor retention

Raw sensor data should not be retained longer than policy requires.

## 95. Notification tools

Notification delivery should distinguish user-visible informational messages from urgent alerts.

## 96. Communication tools

Email, messaging and social-posting tools should treat external publication as separate high-impact capabilities.

## 97. Calendar tools

Calendar read, create, modify and cancel should be distinct permissions.

## 98. Financial tools

Payment and transfer operations require dedicated high-assurance policy and confirmation mechanisms.

## 99. Identity tools

Identity-management operations such as password reset, account creation or permission changes require elevated authorization.

## 100. OS administration tools

System administration tools should be isolated from ordinary user-level automation.

## 101. Tool chaining

One tool's output may become another tool's input, but every consequential downstream action remains independently validated.

## 102. Data-flow tracking

The Runtime should preserve provenance across tool chains.

## 103. Sensitive-data propagation

If sensitive data enters a pipeline, downstream components should receive appropriate sensitivity metadata.

## 104. Data minimization

Tool chains should pass only required fields between steps.

## 105. Tool output injection

A malicious tool can return text designed to manipulate the model. Tool output must therefore remain inside the data boundary.

## 106. Structured control channel

Runtime control messages must be separated from ordinary tool data.

## 107. Tool errors

Errors should never be interpreted as authorization grants.

## 108. Tool impersonation

Tool identity must be verified so a malicious component cannot masquerade as an approved tool.

## 109. Attestation

Where feasible, trusted execution environments or signed artifacts can provide stronger tool identity assurance.

## 110. Remote tools

Remote tool services must authenticate the OS and validate request integrity.

## 111. Mutual trust

A remote service should not automatically be trusted merely because the OS has credentials for it.

## 112. Remote result verification

Remote responses should be validated against expected schemas and provider identity.

## 113. API schema validation

External JSON/XML/etc. responses should be validated before use.

## 114. Malformed provider data

Unexpected fields, types or sizes should trigger validation handling rather than unsafe assumptions.

## 115. Resource limits

Tool execution should have:

```text
timeout
memory limit
output limit
process limit
network limit
storage limit
```

## 116. Output truncation

Large tool outputs should be truncated or referenced safely rather than overwhelming context.

## 117. Pagination

Search/list tools should expose pagination and bounded retrieval rather than fetching unbounded datasets.

## 118. Query budgets

Search tools should enforce limits on result count, recursion and total data transfer.

## 119. Recursive retrieval

Tools that follow links or references must enforce maximum depth and domain/resource policies.

## 120. Untrusted downloads

Downloaded files should be treated as untrusted inputs and scanned/isolated before processing where appropriate.

## 121. MIME validation

File type should be verified from content when security matters rather than trusting only file extensions.

## 122. Malware boundary

Potentially executable or hostile files should remain isolated from privileged execution paths.

## 123. Tool result caching

Caches must preserve sensitivity and authorization boundaries.

## 124. Cache invalidation

Security-sensitive data should have controlled cache lifetime and invalidation.

## 125. Authorization-aware cache

A cached result must not be served to a principal who could not access the underlying resource.

## 126. Tool session state

Long-lived sessions should have explicit lifetime and ownership.

## 127. Session revocation

Revoking a capability should invalidate or restrict associated sessions where necessary.

## 128. Tool concurrency

Concurrent invocations should be controlled to prevent race conditions and provider abuse.

## 129. Locking

Tools modifying shared resources should use locking or optimistic concurrency controls where appropriate.

## 130. Version checks

A mutation should verify that the resource version has not changed unexpectedly when correctness depends on it.

## 131. Compare-and-swap

Configuration and file tools can use compare-and-swap semantics for safe updates.

## 132. Atomic file replacement

Critical file writes should prefer atomic replacement techniques where supported.

## 133. Backup before mutation

High-risk file modifications can create recovery copies before applying changes.

## 134. Tool transaction journal

Multi-step local mutations can use a journal to recover from partial execution.

## 135. Tool recovery

After a crash, the Runtime should reconcile unfinished tool operations rather than replaying blindly.

## 136. Observability

Every tool run should produce a trace containing:

```text
tool
function
principal
agent
task
resource
policy decision
start/end
result
verification
```

## 137. Security audit

Security-relevant tool calls should enter the immutable/auditable security event stream.

## 138. User-visible history

Users should be able to inspect meaningful records of consequential actions without exposing internal secrets.

## 139. Tool reputation

The system may track reliability, latency, error rates and verification failures for tools.

## 140. Reputation is not permission

Reliability statistics cannot expand tool authority.

## 141. Generated tools

The OS may permit agents to generate helper tools, but generated tools must have explicit manifests and sandbox restrictions.

## 142. Generated tool approval

Generated tools should remain ephemeral or quarantined until validated when their behavior is not fully known.

## 143. Tool testing

Generated or third-party tools should be tested with:

- malformed input;
- unexpected output;
- resource exhaustion;
- privilege escalation;
- network misuse;
- path traversal;
- secret leakage.

## 144. Tool removal

Removing a tool should revoke its associated capabilities and terminate active sessions as policy requires.

## 145. Tool dependency removal

Removing a dependency should not leave a stale registered tool falsely marked healthy.

## 146. Safe tool replacement

A replacement tool must satisfy the required capability contract and security policy.

## 147. Capability equivalence

Two tools are not necessarily security-equivalent merely because they provide the same high-level function.

## 148. Compatibility testing

Replacement tools should be tested against workflow assumptions before automatic substitution.

## 149. Tool execution policy

Policy should be able to constrain tools by:

```text
principal
agent
task
resource
function
time
network
risk
user/project
```

## 150. Example policy

```text
Agent: Researcher
Tool: browser
Allowed: READ
Network: approved domains
Downloads: allowed
Uploads: denied
Purchases: denied
```

## 151. Example coding policy

```text
Agent: Coder
Workspace: project-A
Filesystem: project-A only
Network: package registry only
Shell: sandbox
Deployment: denied
Secrets: none
```

## 152. Example communication policy

```text
Agent: Assistant
Email: read allowed
Email send: confirmation required
Recipients: external allowed
Attachments: private data blocked
```

## 153. Tool policy evaluation

Each call should produce a policy decision that can be inspected and audited.

## 154. Fail closed

If the Runtime cannot establish that a privileged tool call is authorized, it must not execute the side effect.

## 155. Fail safely

For low-risk read-only operations, policy may permit graceful degradation when an optional dependency is unavailable.

## 156. Tool runtime reference architecture

```text
             ┌─────────────────────┐
             │ Agent / Model       │
             └──────────┬──────────┘
                        │ structured action
                        ▼
             ┌─────────────────────┐
             │ Action Normalizer   │
             └──────────┬──────────┘
                        ▼
             ┌─────────────────────┐
             │ Policy + Capability │
             └──────────┬──────────┘
                        ▼
             ┌─────────────────────┐
             │ Tool Runtime        │
             │ limits + sandbox    │
             └──────────┬──────────┘
                        ▼
             ┌─────────────────────┐
             │ Tool Adapter        │
             └──────────┬──────────┘
                        ▼
             ┌─────────────────────┐
             │ External Resource   │
             └──────────┬──────────┘
                        ▼
             ┌─────────────────────┐
             │ Verify + Audit      │
             └─────────────────────┘
```

## 157. End-to-end example

User asks:

```text
"Update the project README and push the changes."
```

The system should separate this into:

```text
READ repository state
 ↓
MODIFY README
 ↓
VERIFY diff
 ↓
REQUIRE appropriate git/publish authority
 ↓
COMMIT/PUBLISH
 ↓
VERIFY remote state
 ↓
AUDIT
```

The model cannot turn `write workspace` into `push repository` merely by requesting a broader tool argument.

## 158. Architectural conclusion

The Tool Runtime is the bridge between cognition and the real world. It must therefore be treated as a security-critical execution layer rather than a collection of convenient APIs.

Its responsibilities are:

```text
normalization
validation
authorization
sandboxing
credential isolation
execution
verification
retry safety
resource control
provenance
auditing
recovery
```

The result is a tool ecosystem where capability can grow rapidly while authority remains explicit and enforceable.

> **Every tool call is a controlled transition from thought into reality.**
