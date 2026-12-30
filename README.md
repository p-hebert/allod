# Allod

**Sovereign AI development infrastructure.**

Ownership without subordination.

Allod is a local-first control plane for AI-assisted software development. It connects existing agent interfaces, isolated execution environments, Git workflows and backup tools into a coherent system governed by the user.

It does not replace the coding agent, editor, hypervisor, Git forge or backup engine. It makes these components work together without making any one provider indispensable.

## Why Allod?

AI development should not require surrendering custody of code, credentials, configuration or conversation history. Nor should an agent's ability to perform a task imply unrestricted access to the computer on which it runs.

Allod takes its name from *allodial ownership*: ownership independent of a feudal superior. The name expresses a practical objective: genuine technological ownership rather than conditional access granted by a third party.

- **Ownership:** retain custody of code, data, configuration, credentials and infrastructure.
- **Sovereignty:** define and enforce operating policies locally.
- **Independence:** consume external capabilities without delegating administrative authority.
- **Interoperability:** connect replaceable components through open interfaces.
- **Portability:** change providers and infrastructure without forfeiting accumulated work.
- **Human agency:** retain authority over consequential operations.

External services and cooperation remain welcome. Dependence on their permission to retain one's own work does not.

## Design direction

| Capability | Initial component |
| --- | --- |
| Control plane and CLI | Go; working command name: `ald` |
| Infrastructure dashboard | Bubble Tea |
| Isolated execution | Docker Sandboxes |
| Agentic development | T3 Code |
| State backups | Restic |
| Source control | Git |

T3 handles conversations, parallel worktrees and development review. Allod provisions environments, manages connections and configuration, protects credentials, coordinates backups and authorizes consequential operations. External publication remains host-controlled.

The baseline requires neither a cloud control plane nor a local Git forge. Additional runtimes, services and interfaces may be integrated where they meet the same trust requirements.

## Intended workflow

1. Register a project and define its capabilities on the host.
2. Provision an isolated development environment and connect it to T3.
3. Develop in independent worktrees using the selected agent.
4. Review changes in T3; authorize an immutable revision through a trusted host channel.
5. Publish through host-managed Git credentials; merge under human control.
6. Preserve agent state in encrypted, project-scoped backups.

An agent can request infrastructure changes through a host-managed MCP interface. A request is not authorization: sensitive operations require independent host approval.

## Project status

Allod succeeds the experimental Python-based sbx-tools toolkit. This documentation defines the intended architecture, not a claim that the new implementation is available. The Go migration, integrated multi-environment T3 workflow and host authorization mechanism require validation. No installation commands are advertised until implemented and verified.

## Documentation

- [Architecture](docs/architecture.md): responsibilities, integration boundaries and state ownership.
- [Security model](docs/security-model.md): trust boundaries, authorization and verification requirements.
- [Roadmap](docs/roadmap.md): sequencing, open questions and optional capabilities.
- [Architecture decisions](docs/decisions/README.md): accepted decisions and proposals.

## License

Apache License 2.0 is retained from sbx-tools. Integrated components remain independently licensed; their licenses are not changed by integration.
