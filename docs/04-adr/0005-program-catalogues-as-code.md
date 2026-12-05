---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Keep program course catalogues as JavaScript modules

## Context and Problem Statement

The app covers three programs (CSE, Data Science and CNCS) with course lists, electives, career
lists and major tracks. The data changes rarely, every feature needs it at start-up, and there
is no database or API. Where should the catalogue data live?

## Decision Drivers

* Every feature needs the data at start-up
* The data changes rarely
* No backend exists

## Considered Options

* JavaScript modules in `src/data/programs/`, bundled into the app
* JSON files loaded over HTTP at run time
* A database or CMS

## Decision Outcome

Chosen option: "JavaScript modules in `src/data/programs/`", because the catalogue is small,
changes together with the code, and is available synchronously with no extra request or
backend.

### Consequences

* Good, because `buildProgram` in `src/data/programs/index.js` parses prerequisites and credits
  once, and the rest of the app reads the normalised program object.
* Good, because a new program needs a new file and a registration in
  `src/data/programs/index.js`.
* Bad, because every catalogue change needs a rebuild and a deployment.
* Bad, because the data has no schema check. A credit string such as `"3/Lab"` is read by its
  leading number in `src/utils/credits.js`, so a typo changes totals without an error (see
  [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-09).

### Confirmation

`src/data/programs/index.js` imports `cse.js`, `dataScience.js` and `cncs.js` and exports
`programs` and `programById`. The catalogues hold about 96 (CSE), 151 (Data Science) and 148
(CNCS) unique course codes, not counting slot placeholders. There is no schema or build-time
check.

## Pros and Cons of the Options

### JSON files loaded over HTTP at run time

* Good, because data can change without a rebuild.
* Bad, because it adds a request and a loading state, and the catalogue is small and changes
  with the code (inferred).

### A database or CMS

* Good, because non-developers can edit it.
* Bad, because it needs a backend, which the static hosting model does not allow (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/data/programs/` (first added in commit `69e19a7`, 2026-05-25), `src/data/programs/index.js`,
`ARCHITECTURE.md` section 7. The original reasoning was not recorded; points marked (inferred)
are reconstructed. Related: [arc42 §5](../02-arc42/05-building-block-view.md).
