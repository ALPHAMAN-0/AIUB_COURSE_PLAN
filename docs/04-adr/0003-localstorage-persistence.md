---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Keep planner state in browser localStorage

## Context and Problem Statement

The planner stores a student's completed courses, career, major track, semester plan, start
term and credit targets. The app is static files on GitHub Pages and has no backend. Where
should this state be kept?

## Decision Drivers

* No server, no accounts, no personal data sent anywhere
* Progress must survive a page reload
* Each program keeps its own progress

## Considered Options

* Browser localStorage, one JSON object
* A backend database with user accounts
* Cookies or IndexedDB

## Decision Outcome

Chosen option: "Browser localStorage, one JSON object", because the state is a small JSON
object, the site has no backend, and localStorage is the simplest browser store for this.

### Consequences

* Good, because no server, no accounts and no personal data leave the browser.
* Good, because the state is one object with a `byProgram` map, so each program has its own
  copy.
* Bad, because data stays in one browser. Clearing site data erases progress.
* Bad, because writes ignore storage errors, so a full or disabled store loses changes without
  a message.

### Confirmation

`src/hooks/useLocalStorage.js` is the only code that calls `localStorage`. The main key is
`aiub_planner_v2` and the legacy key `aiub_cse_planner_v1` is read once when no v2 value
exists (`src/context/PlannerContext.jsx`). Schema changes need a migration of this kind.

## Pros and Cons of the Options

### A backend database with user accounts

* Good, because data survives a browser change and can be shared between devices.
* Bad, because it needs a server, a database, authentication and privacy handling (inferred).

### Cookies or IndexedDB

* Good, because IndexedDB handles larger data.
* Bad, because it adds code, and data size is not a constraint here (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/hooks/useLocalStorage.js` and `src/context/PlannerContext.jsx` (first added in commit
`27bbe94`, 2026-05-25), `README.md`. The original reasoning was not recorded; points marked
(inferred) are reconstructed. Related: [arc42 §8](../02-arc42/08-crosscutting-concepts.md),
[NFR-01 in the RTM](../05-rtm/README.md).
