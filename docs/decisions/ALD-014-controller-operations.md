# ALD-014: Persistent controller and operational state

- Status: Proposed
- Date: 2026-12-29

## Context

Usage guards, multi-step provisioning and publication need reliable coordination even when interactive UIs close.

## Decision

Evaluate a host-supervised Go service with typed adapters, authenticated local control interface and durable operation checkpoints. Reconcile desired and observed state, serialize writes per resource and preserve audit evidence. Keep CLI useful for administration and recovery.

## Consequences and constraints

Need process supervision, API and IPC threat model, persistence selection, concurrency, idempotency and migration. No commitment to a database, framework, service manager or public API yet. Avoid multiple independent policy writers.

## Basis

Controller and dashboard discussion; detailed architecture remains unresolved.
