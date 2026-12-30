# ALD-009: Capabilities rather than credential custody

- Status: Accepted
- Date: 2026-12-29

## Context

Agents may need authenticated operations, but possession of long-lived credentials broadens exposure and makes revocation difficult.

## Decision

Prefer existing host OS credential stores and runtime brokerage; grant narrowly scoped operations instead of revealing secrets. Keep Git credentials, SSH keys and backup keys on host. Prevent direct host secret access, agent-controlled grants and silent passthrough fallback.

## Consequences and constraints

Brokered credentials still confer capabilities and need policy. Any temporary guest credential is an explicit exception with bounded permissions and revocation constraints. Backend selection, exact scope enforcement and lifecycle remain unresolved; OpenBao is optional.

## Basis

Agreed credential governance direction and host custody model.
