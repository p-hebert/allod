# Roadmap

Architecture baseline: 2026-12-29. Milestones express dependencies, not release commitments. Until 1.0, use minor version increments for planned feature releases; document compatibility changes and migrations.

## Delivery sequence

| Priority | Outcome | Acceptance gate |
| --- | --- | --- |
| P0 | Validate T3 multi-environment architecture | Two independent sandbox backends; remote-only frontend; worktrees; review; no unintended host or cross-project access |
| P1 | Go foundation and migration | Existing stable workflows and state recoverable; typed runtime adapters; validated project settings; resumable lifecycle |
| P2 | Agent config and Restic | Reproducible committed configuration deployment; consistent encrypted backups; successful restore |
| P3 | Security and host authorization | Effective network and filesystem restrictions; scoped credential grants; MCP requests and independent native authorization |
| P4 | Governed Git publication | Immutable review binding; exact revision publication; retries and protected branches; no guest publishing credentials |
| P5 | Usage governance and infrastructure TUI | Freshness-aware usage observations; tested independent suspension; dashboard and service navigation |
| P6 | Dependency services and independent verification | Registry PoC, scoped access, artifact admission and reproducible quality gates |

P0 precedes assumptions about the latest T3 features. P3 must precede any new privileged agent operation. A conservative security baseline applies from the first implementation, not only at P3.

## Open design register

| Area | Direction | Decision / evidence needed |
| --- | --- | --- |
| Configuration | Host-owned global settings, per-project TOML and reusable profiles | Typed schema, migration, merge precedence, policy conflict handling; proposed namespaces `tools.*`, `workflows.*`, `cli.*`, `agents`, `ai_config`, `sandbox`, `network` |
| Controller | Host-native Go core shared by CLI and TUI | Daemon/supervision, local API/IPC, concurrency and reconciliation model; choose persistence after requirements are established |
| T3 | Single frontend, independent sandbox backends | Pinned versions, SSH pairing and remote-only mode, telemetry, isolation, worktree and review integration |
| Privileged requests | Host MCP + independent native authentication | MCP Apps/elicitation support, Swift helper and secure IPC, request schema, timeout, replay and caller identity checks |
| Credentials | OS store and native runtime brokerage | OAuth proxy vs passthrough; grant scope, revocation, temporary credentials and backup exclusions |
| Network | Native runtime enforcement, layered profiles | Exact rule precedence, inherited kit grants, L7 limits, live denial tests, suspension and temporary permissions |
| Financial governance | Host observes usage and enforces suspension | T3/provider/CodexBar metrics, freshness, deduplication, subscription vs API billing, enforcement failure behavior; exact hard caps not established |
| Publication | T3 review; host publication | Trusted binding between displayed diff and commit, provider interfaces, branch protections and PR descriptions |
| Backup | Restic, host-side collection | State paths, quiescing, secret exclusions, consistency, schedule, retention, restore and repository/key recovery |
| Connectivity | SSH and controlled local services | Native aliases first; authenticated endpoint fallback if required, port management, remote editor integration |
| Distribution | Go executable with managed dependencies | Platform support, component pinning, compatibility catalog, installation, upgrade and rollback |
| Observability | Host health, operation receipts, audit | Event contracts, retention, privacy and integrity |
| Supply chain | Optional host-controlled registry | Pulp vs Nexus CE or simpler registry; package ecosystem coverage, cache vs curated admission, scan policy, host service exposure |
| Independent verification | Separate verification environment | Quality gates, exact revision, evidence, runtime isolation and CI credentials |

The above are unresolved implementation questions; do not treat illustrative settings or protocols as supported public interfaces.

## Optional extensions

- Forgejo for private PR review and structured discussions; retain T3 review as baseline.
- CASS or another independent conversation index.
- CodexBar for independent usage telemetry where T3 is insufficient.
- VS Code Remote SSH and other editors.
- Browser administration or a native menu bar companion.
- Alternative development frontends and runtime adapters.
- OpenBao for distributed secret management.
- Host-managed shared read-only dependency caches and approved artifact mirrors.
- Distributed execution and centrally governed remote environments.
- Provenance-aware cross-session knowledge retrieval. A future graph-memory implementation requires appropriate IP clearance before use or disclosure.

Agent Deck, Rulesync, dotagents and Agent Orchestrator are not baseline dependencies. Reconsider only for demonstrable unmet requirements.

## Evidence and release discipline

Mandatory test-driven development for executable behavior changes. Use contract fixtures, negative authorization tests and live macOS integration checks where relevant. Record skipped checks and environmental limitations. Preserve migration paths and avoid destructive automatic adoption of existing resources.

Use [decision records](decisions/README.md) for accepted architectural choices. Keep architecture and public reference documentation aligned with implemented behavior as the product matures.
