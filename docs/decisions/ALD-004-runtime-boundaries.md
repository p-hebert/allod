# ALD-004: Replaceable runtimes; Docker Sandboxes first

- Status: Accepted
- Date: 2026-12-29

## Context

Agents and their dependencies may perform untrusted operations. Worktrees and agent instructions are not security isolation.

## Decision

Use Docker Sandboxes as the initial runtime through a capability-aware adapter. Default to project-scoped microVMs with read-only source exposure and private writable clones. Keep control sockets and credentials outside. Enforce network and filesystem policy at runtime; reject unsupported security requirements rather than downgrade.

## Consequences and constraints

Additional backends must demonstrate equivalent required capabilities or explicitly report unsupported operations. Start with supported CLI integration; evaluate SDK/API later. Ordinary Docker containers may host separate supporting infrastructure but are not presumed equivalent to the agent boundary.

## Basis

Agreed sandbox trust boundaries and runtime independence.
