# Architecture decision records

Decisions capture the agreed target architecture, not verified implementation status. Accepted records govern design; proposed records require approval before adoption. Supersede rather than rewrite an accepted decision when its substance changes.

The ALD prefix starts a new decision series for Allod without overwriting earlier sbx-tools ADRs. Legacy records remain historical; reconcile them explicitly during migration.

| ID | Decision | Status |
| --- | --- | --- |
| ALD-001 | [Allod: ownership without subordination](ALD-001-identity-and-sovereignty.md) | Accepted |
| ALD-002 | [Integrate maintained components](ALD-002-integration-over-reimplementation.md) | Accepted |
| ALD-003 | [Go core and Bubble Tea administration](ALD-003-go-control-plane.md) | Accepted |
| ALD-004 | [Replaceable runtimes; Docker Sandboxes first](ALD-004-runtime-boundaries.md) | Accepted |
| ALD-005 | [Delegate development to T3](ALD-005-t3-development.md) | Accepted |
| ALD-006 | [Host-owned project and agent configuration](ALD-006-configuration-authority.md) | Accepted |
| ALD-007 | [Centralized compartmentalized state backups](ALD-007-restic-state.md) | Accepted |
| ALD-008 | [Separate review, publication and merge](ALD-008-git-governance.md) | Accepted |
| ALD-009 | [Capabilities rather than credential custody](ALD-009-credential-capabilities.md) | Accepted |
| ALD-010 | [MCP requests and independent host authorization](ALD-010-privileged-requests.md) | Accepted |
| ALD-011 | [Independent enforcement and supervision](ALD-011-policy-and-budget-governance.md) | Accepted |
| ALD-012 | [Optional supporting infrastructure](ALD-012-managed-infrastructure.md) | Accepted |
| ALD-013 | [Controlled dependency acquisition](ALD-013-dependency-governance.md) | Proposed |
| ALD-014 | [Persistent controller and operational state](ALD-014-controller-operations.md) | Proposed |

Unresolved implementation details and optional extensions are tracked in the [roadmap](../roadmap.md).
