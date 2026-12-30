# ALD-007: Centralized compartmentalized state backups

- Status: Accepted
- Date: 2026-12-29

## Context

Native agent and T3 histories reside in separate sandboxes and may be lost when a VM is deleted.

## Decision

Use Restic for host-managed encrypted snapshots and restoration. Collect consistent project-scoped native agent and T3 state through host-controlled transfer. Keep repository and keys off guest mounts; avoid sharing live writable state across environments.

## Consequences and constraints

Allod owns discovery, quiescing, scoped collection, orchestration and verified recovery; Restic owns storage and backup primitives. Backup schedules, retention, exclusions and storage targets require design. CASS/search is optional, not a backup engine.

## Basis

Agreed Restic integration and centralized state custody.
