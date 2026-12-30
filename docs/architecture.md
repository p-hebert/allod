# Architecture

Status: target architecture; implementation and compatibility require verification.

## Scope

Allod owns policy, lifecycle, integration and trust boundaries. Specialized components own execution and domain-specific functionality. Prefer integration over reimplementation; introduce abstractions when they serve concrete integrations.

The primary interface for development is T3. Allod's CLI and Bubble Tea dashboard administer infrastructure. They should not reproduce T3's conversation interface, worktree engine or code review UI.

## Component topology

```mermaid
flowchart TB
    H[Human operator] --> A[Allod CLI / Bubble Tea]
    H --> F[T3 frontend]
    A --> C[Host control plane]
    C --> B[Runtime adapter]
    C --> G[Host Git publication]
    C --> R[Restic and host storage]
    C --> K[Host credential store]
    C --> Q[Host authorization helper]
    B --> S1
    B --> S2
    F -->|Independent connection| T1
    F -->|Independent connection| T2
    subgraph S1[Untrusted sandbox A]
        T1[T3 backend] --> X1[Agents and worktrees]
    end
    subgraph S2[Untrusted sandbox B]
        T2[T3 backend] --> X2[Agents and worktrees]
    end
    X1 -->|Scoped requests| M[Host MCP request endpoint]
    X2 -->|Scoped requests| M
    M --> C
```

Connections must be authenticated, scoped and independently verifiable. The diagram describes logical components, not a network binding or process deployment contract.

## Responsibilities and integration contracts

| Component | Authority / responsibility | Integration |
| --- | --- | --- |
| Allod | Desired configuration, authorization, coordination, audit and recovery | CLI, TUI; future local API |
| Docker Sandboxes | Actual execution boundary, mounts, network enforcement, VM lifecycle | Runtime and policy adapters; initially supported CLI |
| T3 backend | Native conversations, worktrees, agent execution and development state | Documented CLI/API, SSH and service lifecycle |
| T3 frontend | Development interaction across independent environments | Native multi-environment connections, subject to PoC |
| Git | Commit identity and contents, branch history | Native Git operations |
| Restic | Snapshot storage, encryption, retention and restoration primitives | Host-side CLI |
| OS credential store | Secret custody | Platform adapter |
| Host authorization helper | Independent user consent and, where required, OS authentication | Privileged host-only channel |
| Optional services | Artifact registry, local forge, search index or other complementary capability | Separately managed process or container |

Use a typed modular Go core. Keep external payloads and provider-specific commands at adapter boundaries. Prefer documented interfaces (Git, SSH, MCP, HTTP/JSON, native CLIs) over private APIs; investigate ACP for additional agent integrations only when needed. Do not require every operation to pass through a generic protocol translator.

Adapters declare supported capabilities. Do not silently substitute a weaker runtime, authorization method or firewall. A future Docker API/SDK adapter must prove compatibility with required enforcement before replacing the CLI backend.

## Execution and connectivity

One project-scoped sandbox by default; multiple development tasks use T3-managed worktrees inside it. Worktrees separate changes, not security domains. Tasks requiring independent permissions need separate isolation boundaries.

Keep the authoritative checkout and upstream credentials on the host. Stage a clean Git clone for read-only exposure to the sandbox; the agent works in a private writable clone. No shared mutable configuration, package caches, conversation stores or unrestricted mounts.

The T3 backend runs in its designated sandbox. A unified frontend may connect to multiple backends, without providing inter-sandbox connectivity. Use native authenticated SSH connections and loopback tunnels where appropriate. A frontend capable of local execution must not bypass the governed runtime. Remote-only mode, telemetry/relay settings and frontend trust require live validation.

Supplementary infrastructure may run in ordinary Docker containers on separate networks and storage. No unrestricted host mounts or Docker socket in service or agent containers. Allod remains host-native; optional infrastructure is not a requirement for the lightweight baseline.

## Configuration and state

Separate user-authored desired configuration from observed and generated runtime state. Host-owned per-project files are the target; exact schemas and migration remain proposed.

| Domain | Authority |
| --- | --- |
| Desired policy and configuration | Host-owned configuration; explicit authorized overrides |
| Sandbox identity, mounts and effective policy | Runtime inspection and live enforcement checks |
| Agent projects, worktrees and conversations | T3 and native agent state |
| Git revisions | Git object identity |
| Consent and publication policy | Host authorization records |
| External pull requests and billing | Relevant provider |
| Backup contents | Restic repository and restore validation |
| Cross-tool identifiers and operation checkpoints | Allod |

Retain a versioned, secret-free agent configuration repository, independent of T3. Deploy selected committed instructions, skills and MCP registrations into each sandbox; do not make guest writes authoritative.

Backups are host-initiated: quiesce writers or obtain consistent snapshots, retrieve scoped data, invoke Restic, verify, and restore only into compatible environments. Never mount backup repositories or keys into guests. Backup integrity and recovery completeness are different properties.

## Development and publication

T3 is the normal review interface. A branch name, uncommitted diff or guest assertion of approval is insufficient publication authority.

The host retrieves the exact proposed Git revision into a controlled repository, validates source and destination, binds human approval to the reviewed revision and publishes without checking out or executing untrusted code on the host. Changes invalidate approval. The authoritative working tree and index remain untouched. External merges remain human-controlled.

Patch-based review and a local forge are optional fallback or enhanced review backends. No mandatory duplicate review platform.

## Administrative interface

The CLI (working name `ald`) and Bubble Tea provide project/runtime lifecycle, policies, usage, approvals, backup and service status. Deep-link to upstream tools rather than embed their full UIs. A future browser or native companion may consume the same application operations.

Persistent supervision is needed before promising unattended guards. Its process lifecycle, API, persistence and scheduling are unresolved. Applied restrictions must not depend on a frontend remaining open.

## Related documents

- [Security model](security-model.md)
- [Roadmap](roadmap.md)
- [Decision records](decisions/README.md)
