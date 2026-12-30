# ALD-010: MCP requests and independent host authorization

- Status: Accepted
- Date: 2026-12-29

## Context

Agent-facing approval messages may originate in an untrusted sandbox. A malicious process can fabricate a guest approval.

## Decision

Use a host-managed MCP interface for structured capability requests. T3 may initiate the request; the trusted host independently presents and authorizes the exact immutable operation. On macOS, use native OS authentication for sensitive operations. Keep authentication results on the host; scope, expire and consume approval once.

## Consequences and constraints

Identity verification is not consent; bind the operation to the human-visible details. Deny on cancellation or failure. MCP Apps/elicitation, Swift LocalAuthentication helper, IPC, request authentication and policy tiers require a PoC. No privileged guest authorization before that boundary is proven.

## Basis

Accepted T3 → MCP → native macOS prompt workflow, with trust-boundary requirements.
