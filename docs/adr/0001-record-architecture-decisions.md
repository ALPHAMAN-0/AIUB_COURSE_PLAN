# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The planner has several choices that shape how it is built: the framework, where data lives, how it is hosted and how course data is stored. These choices are visible in the code but not written down together. A new contributor cannot see why a choice was made or what it rules out. The repository has a root `ARCHITECTURE.md`, but it lists the structure and not the reasons.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, using the Nygard format from adr.github.io. Each ADR has a status and a date, and an accepted ADR is never rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in the root ARCHITECTURE.md
- **Pros**: One file. Already exists.
- **Cons**: No status, no numbering, and no history of changes. Mixes structure notes with decisions.
- **Why not**: Decisions need to be traceable and superseded over time, which a single overview file does not support.

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Drifts from the code. Changes are not reviewed with the code.
- **Why not**: (inferred) The team keeps code and docs in the same Git repository.

## Consequences
### Positive
- Decisions are listed in one index with status and date.
- Changes to decisions go through the same pull request review as code.

### Negative
- Writing an ADR adds a small step to each design change.

### Risks
- ADRs can become stale if contributors do not add new ones when they change a decision.
