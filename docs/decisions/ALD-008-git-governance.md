# ALD-008: Separate review, publication and merge

- Status: Accepted
- Date: 2026-12-29

## Context

Agents can author code and humans can review in T3 without giving guests upstream credentials.

## Decision

Use T3 for ordinary review. Retain host-controlled retrieval and publication of exact human-approved revisions using trusted repository identity and branch policy. Never modify the authoritative working tree/index merely to review or publish. Human controls merge. Do not execute guest artifacts on the host.

## Consequences and constraints

A host repository or disposable clone remains useful for Git transfer, not necessarily a separate review UI. Approval must bind to the reviewed revision and expire on change. Exact trusted review binding and external PR implementation require validation. Optional patch review and Forgejo remain available concepts.

## Basis

Agreed T3 review and host-only publication boundary.
