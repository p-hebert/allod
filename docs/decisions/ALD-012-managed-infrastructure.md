# ALD-012: Optional supporting infrastructure

- Status: Accepted
- Date: 2026-12-29

## Context

Some integrations need persistent services but not every user needs a forge, registry or secrets server.

## Decision

Run supplementary infrastructure independently, using ordinary Docker where appropriate, with dedicated storage and scoped access. Keep the minimal baseline free of mandatory Forgejo, registry, search service, external relay or cloud control plane.

## Consequences and constraints

Optional services must not inherit host credentials or Docker control privileges. Installation, backup, health and upgrades are coordinated by Allod. Compose and particular service selections remain implementation decisions.

## Basis

Agreed optional services and lightweight baseline.
