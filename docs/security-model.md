# Security model

Status: architectural requirements, not a security certification.

## Trust boundaries

- **Host administration:** the human operator, Allod's authorized host components and the OS credential store.
- **Constrained infrastructure:** optional registries, forges and other services; each receives only the capabilities needed.
- **Untrusted execution:** all guest processes, including agents, T3 backends, MCP clients, dependencies and generated artifacts.
- **External services:** providers with independent trust and data handling assumptions.

The model assumes a functioning host OS, runtime and trusted administration process. It does not promise protection against a compromised host, hypervisor exploit, compromised model provider or all data disclosure through authorized services.

## Invariants

- Default-deny network access; explicitly authorize capabilities, including inherited runtime kit grants.
- Expose only necessary mounts. Read-only protects integrity, not confidentiality.
- No guest access to host control sockets, unrestricted repositories, credential stores or backup keys.
- No upstream Git credentials or SSH-agent forwarding to guests by default.
- Project-scoped permissions and writes; no automatic cross-project trust.
- Guest requests, artifacts and approval reports are untrusted inputs.
- Never grant privileged operations through an agent-facing interface alone.
- No automatic upstream merge or direct publication to protected branches.
- Prefer executable enforcement over prompting and instructions.
- Reject unsupported capabilities, ambiguous identity and unverifiable authorization; never silently weaken policy.

## Credential custody

Prefer authorized capabilities over disclosure of credentials. Use existing runtime credential brokerage where supported and verified; distinguish proxying from token passthrough. Keep upstream source-control credentials and backup keys on the host. Explicitly authorize any exception involving ephemeral guest credentials. Scope by project, destination, operations and lifetime; revocation must be possible or limitations disclosed.

Prevent secrets from entering configuration, ordinary logs and review artifacts. Agent state can contain sensitive data despite prevention; minimize backup scope, encrypt it and restrict access. Do not claim secret-free backups without evidence.

## Privileged request and consent

An agent submits a typed request to the host-managed MCP endpoint. The endpoint authenticates the calling environment and resolves the true project and sandbox identity from trusted state, not arbitrary guest fields.

1. Validate the requested capability and parameters.
2. Evaluate host-owned policy; reject prohibited operations.
3. Construct an immutable, expiring authorization request.
4. Present exact operation details through the trusted host channel.
5. For operations requiring authentication, invoke native macOS authentication independently of the guest.
6. Bind consent and authentication to the exact operation, verify identity and preconditions again, consume the authorization once, then execute.
7. Record outcome and return a limited result to the agent.

T3 may display requests and initiate this flow. A T3 approval card or MCP elicitation response is not proof of host authorization. OS authentication proves user presence or identity, not the semantic intent of an operation; Allod must present and bind the details itself.

Cancellation, expiry, replay, identity mismatch or unavailable required authentication denies execution. Rate-limit prompts. Agents must not be able to set their own authorization policies or complete trusted approval messages.

MCP Apps, URL-mode elicitation, IPC and the native helper are proposed mechanisms, not verified security properties.

## Network and financial controls

Use runtime-enforced restrictions. Inspect inherited grants, compile scoped rules, and verify both expected access and denied access with controlled live tests. Policy simulation alone is not enough. Restrict package access to required endpoints or approved local artifacts; narrow HTTP rules do not eliminate data exfiltration.

Define token consumption, quota, estimated cost and billed expense separately. Stale or unavailable observations are unknown, not zero. Host-side access suspension must remain independent of agent settings. Polling and in-flight requests prevent a guarantee of an exact monetary cap; do not advertise one without stronger pre-request enforcement and verified billing semantics.

## Review and publication

Review may occur inside T3, but the host must independently establish the reviewed Git revision and validate approval. Do not accept a guest-authored hash as evidence of human review. An immutable host-generated comparison or equivalent trusted review binding is required before public publication. Approvals expire on revision change. Git destinations and allowed branches are host-owned.

Unreviewed commits may contain secrets, malicious build logic or CI changes. Do not execute them on the host. Review and approval do not imply that third-party CI runs are safe; enforce least privilege and protected branches separately.

## Verification and recovery

Security-sensitive changes require positive and negative tests, including tests of denial and failure handling. Distinguish policy evaluation, mocked integration, live integration and verified recovery. Record relevant evidence without logging secrets.

Audit consequential actions: request identity, policy decision, approved operation, revision where relevant, outcome and timestamps. An audit log is not tamper-proof by default.

Verify backups by restoration, not merely by successful archive creation. Interrupted operations must retain enough state for safe reconciliation; retries must not broaden privileges or repeat irreversible actions blindly.
