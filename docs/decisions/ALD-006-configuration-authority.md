# ALD-006: Host-owned project and agent configuration

- Status: Accepted
- Date: 2026-12-29

## Context

Multiple projects and agent providers require portable, reproducible configuration without cross-project write access.

## Decision

Separate global defaults, per-project desired settings, reusable profiles and controller-owned observed state. Keep host-owned project settings outside guest-writable repositories. Maintain secret-free, versioned agent instructions, skills and MCP configurations; deploy selected committed content into isolated guests.

## Consequences and constraints

Do not promote guest edits automatically or duplicate T3 native state as authoritative. Exact TOML schema, merge semantics, migration and config compilation mechanism remain proposals. Evaluate existing configuration tools only if required.

## Basis

Agreed per-project configuration and ai-config centralization.
