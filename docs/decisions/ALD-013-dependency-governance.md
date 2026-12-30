# ALD-013: Controlled dependency acquisition

- Status: Proposed
- Date: 2026-12-29

## Context

Direct public registry access broadens the guest network surface and duplicates downloads. Cache reuse alone does not establish trust.

## Decision

Evaluate a host-managed read-only package service, with explicit package-manager endpoints and no direct upstream fallback. Compare Pulp, Nexus CE and simpler ecosystem-specific options. Consider proxy, screened and curated modes, immutable artifacts, lockfiles/hashes, vulnerability checks and human admission.

## Consequences and constraints

Do not transparently redirect TLS via hosts-file changes as a default. Registry administration stays outside guests; shared caches are not guest-writable. Scanners and release-age policies are imperfect. Choose supported ecosystems, admission policy and service only after connectivity and isolation PoC.

## Basis

Supply-chain discussion; product selection and rules not yet accepted.
