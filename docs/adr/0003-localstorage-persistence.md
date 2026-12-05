# ADR-0003: Keep planner state in browser localStorage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The planner stores a student's completed courses, career, major track, semester plan and credit targets. The app is hosted as static files on GitHub Pages, so it has no backend to store data. The README says progress is "kept separately per program" and "persist[s] in your browser's localStorage".

## Decision
We keep all planner state in the browser's `localStorage`, under the key `aiub_planner_v2`. The custom hook `src/hooks/useLocalStorage.js` reads the value on start and writes it after every change. The state is one object with a `byProgram` map, so each program has its own copy.

## Alternatives Considered
### Alternative 1: A backend database with user accounts
- **Pros**: Data survives a browser change. Can be shared between devices.
- **Cons**: Needs a server, a database, authentication and privacy handling.
- **Why not**: (inferred) The app is a free static site. No server code exists in the repository.

### Alternative 2: Cookies or IndexedDB
- **Pros**: IndexedDB handles larger data.
- **Cons**: More code. Data size is not a constraint here.
- **Why not**: (inferred) localStorage is enough for a small JSON object and is simple to use.

## Consequences
### Positive
- No server, no accounts and no personal data sent anywhere.
- Each program keeps its own progress, as the README describes.

### Negative
- Data stays in one browser. Clearing site data erases progress.
- Writes ignore storage errors silently, so a full or disabled store loses changes without warning.

### Risks
- Schema changes need a migration. The code already migrates the older `aiub_cse_planner_v1` key into the CSE program when no v2 data exists (see `src/context/PlannerContext.jsx`).
