# ALD-003: Go core and Bubble Tea administration

- Status: Accepted
- Date: 2026-12-29

## Context

The scope grew from shell/Python CLI orchestration to portable infrastructure tooling and potential long-lived supervision.

## Decision

Use Go for the host-native core and CLI, and Bubble Tea for administration. Share application operations across interfaces; keep presentation separate from enforcement. Migrate the useful behavior and persisted data of sbx-tools rather than mechanically porting its internal structure.

## Consequences and constraints

Go eases executable distribution and integration with Go tooling; it does not guarantee native GUI compatibility. A future web or native companion is optional. Daemon, persistence, IPC, dependency and distribution details remain open. Preserve TDD and documented compatibility during migration.

## Basis

Agreed stack and language discussion.
