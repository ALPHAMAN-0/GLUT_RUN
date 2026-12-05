# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is not visible in the repo without git history.

## Context

The repo has no written record of its design decisions. Some choices are visible only in the code (C, GLUT, one file per program). Others are described in `README.md`, the older root notes in `ARCHITECTURE.md`, and the step-by-step guide in `plan.md`. Those notes are partly out of date and do not say why a choice was made.

## Decision

We record architecture decisions as short Markdown files in `docs/adr/`, using the Nygard format. Each file is numbered, and an accepted decision is never rewritten. A later decision supersedes it.

## Alternatives Considered

### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file to read. Already exists at the repo root.
- **Cons**: No history of separate decisions. Hard to see when a choice changed.
- **Why not**: The root file is a single snapshot and mixes build notes with design notes (inferred).

### Alternative 2: Decisions in issues or a wiki
- **Pros**: Easy to discuss.
- **Cons**: Lives outside the repo, so it does not change in the same pull request as the code.
- **Why not**: The team wants docs in the repo next to the code (inferred from the brief for this docs set).

## Consequences

### Positive
- Each design choice has one place to find its reason and status.
- New decisions can be added without changing old ones.

### Negative
- Decisions in this set are reconstructed from code. Their reasons are partly inferred and marked as such.

### Risks
- Readers may take the backfilled ADRs as the original reasoning. The `(inferred)` marks and the Backfilled line are there to prevent this.
