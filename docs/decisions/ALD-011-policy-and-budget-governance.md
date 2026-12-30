# ALD-011: Independent enforcement and supervision

- Status: Accepted
- Date: 2026-12-29

## Context

A development frontend cannot be the sole authority over sandbox permissions or model consumption.

## Decision

Keep network, filesystem, resource and financial policies in trusted host control. Account for inherited rules, inspect effective state and independently verify enforcement. Separate tokens, subscription quota, estimated cost and actual billing. Support suspension independent of the development UI.

## Consequences and constraints

Exact monetary caps are not promised by periodic polling. Provider telemetry, failure behavior and pre-request budget enforcement remain open. Unattended supervision requires a separately running host process; do not imply it exists before implementation.

## Basis

Agreed security and quota direction; host-side ability to turn off access.
