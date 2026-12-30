# ALD-002: Integrate maintained components

- Status: Accepted
- Date: 2026-12-29

## Context

Existing tools cover agent interfaces, isolation, Git and backups. Duplicating their functionality increases maintenance and security risk.

## Decision

Allod owns policy, lifecycle, integration and trust boundaries; upstream tools own native execution and state. Initial baseline: Go, Bubble Tea, Docker Sandboxes, T3, Restic and Git. Use pinned compatible external releases; prefer stable documented interfaces. Avoid forks and arbitrary in-process plugins as a baseline.

## Consequences and constraints

A capability gap requires evidence before adding an integration or custom implementation. Independently licensed components retain their licenses. Additional tools remain optional; not every integration is a mandatory dependency.

## Basis

Agreed integration research and subsequent baseline selection.
