# ALD-005: Delegate development to T3

- Status: Accepted
- Date: 2026-12-29

## Context

T3 is the existing development interface and offers documented multi-environment capabilities. Reimplementing authoring, conversations and worktree management is unnecessary.

## Decision

Manage T3 backends inside individual sandboxes and target one unified frontend connecting to them. Delegate development tasks, worktrees, conversations, project views and code review to T3. Prevent frontend-created execution outside the selected environment and unnecessary backend linking.

## Consequences and constraints

Allod administers environments and service connectivity, not agent reasoning or conversations. Agent Deck, OpenHands and other frontends remain optional. Validate multi-environment mode, worktrees, review, SSH, authentication and relay behavior against pinned versions before relying on them.

## Basis

Agreed T3-centric architecture; previously working single-sandbox T3 installation, multi-backend claims pending PoC.
