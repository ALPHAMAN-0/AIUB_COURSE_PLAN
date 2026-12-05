---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Hold planner state in one React Context

## Context and Problem Statement

Many components read the same data: the selected program, completed courses, career, major
track, semester plan and credit targets. A change in one component, such as a checked course,
must update the dashboard, the course list and the planner. Where should this shared state
live?

## Decision Drivers

* Several components share the same state
* No new dependency for a small state object
* One place to read the state shape and the actions

## Considered Options

* One React Context, `src/context/PlannerContext.jsx`, read with a `usePlanner()` hook
* Redux or Zustand
* Prop drilling from `App`

## Decision Outcome

Chosen option: "One React Context with a `usePlanner()` hook", because the state fits in one
provider, the repository has no state library, and components can read the state without
passing props through layers.

### Consequences

* Good, because the state shape and the actions (`toggleCourse`, `assignSemester`,
  `setCareerPath` and others) are in one file.
* Good, because derived values such as `completedSet` and `totalCreditsCompleted` are computed
  with `useMemo`.
* Bad, because a context change re-renders every consumer. The state is small, so this is
  acceptable for now.

### Confirmation

`src/main.jsx` wraps `App` in `PlannerProvider`, and components import `usePlanner` from
`src/context/PlannerContext.jsx`. `package.json` has no state library.

## Pros and Cons of the Options

### Redux or Zustand

* Good, because they are standard patterns with developer tools.
* Bad, because they add a dependency and more code for a small state object (inferred).

### Prop drilling from `App`

* Good, because no context is needed.
* Bad, because many components need the same values and props would pass through layers
  (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/context/PlannerContext.jsx` (first added in commit `27bbe94`, 2026-05-25), `src/main.jsx`,
`package.json`. The original reasoning was not recorded; points marked (inferred) are
reconstructed. Known issue: the provider calls `initialState()` on every render (arc42 §11,
R-06). Related: [arc42 §5](../02-arc42/05-building-block-view.md).
