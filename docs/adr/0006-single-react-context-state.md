# ADR-0006: Hold planner state in one React Context

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Many components read the same data: the selected program, completed courses, career, major track, semester plan and credit targets. Changes in one component (for example a checked course) must update the dashboard, the course list and the planner. The app has no other state library in `package.json`.

## Decision
We keep all planner state and actions in one React Context, `src/context/PlannerContext.jsx`. Components read it with the `usePlanner()` hook. The provider wraps `App` in `src/main.jsx`.

## Alternatives Considered
### Alternative 1: Redux or Zustand
- **Pros**: Standard patterns. Dev tools.
- **Cons**: New dependency and more code for a small state object.
- **Why not**: (inferred) The state fits in one provider and the repository has no such dependency.

### Alternative 2: Prop drilling from `App`
- **Pros**: No context.
- **Cons**: Many components need the same values, so props pass through layers.
- **Why not**: (inferred) The component tree is shallow but wide.

## Consequences
### Positive
- One place to read the state shape and the actions (`toggleCourse`, `assignSemester`, `setCareerPath`, and others).
- Derived values such as `completedSet` and `totalCreditsCompleted` are computed with `useMemo`.

### Negative
- Any context change re-renders every consumer. The state is small, so this is acceptable for now.

### Risks
- The provider calls `initialState()` on every render, which reads localStorage each time. The value is used only on the first render, so the cost is wasted work, not a wrong result.
