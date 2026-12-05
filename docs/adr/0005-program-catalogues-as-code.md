# ADR-0005: Keep program course catalogues as JavaScript modules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app covers three programs (CSE, Data Science, CNCS) with 96, 150 and 145 course entries in their source files, plus career lists and major tracks. The course data changes rarely. It is needed at start-up for every feature. There is no database or API in the repository.

## Decision
We keep each program's catalogue as a JavaScript module in `src/data/programs/` (`src/data/programs/cse.js`, `src/data/programs/dataScience.js`, `src/data/programs/cncs.js`). `src/data/programs/index.js` turns each raw module into a normalised program object with `buildProgram`. The data is bundled into the app.

## Alternatives Considered
### Alternative 1: JSON files loaded over HTTP at run time
- **Pros**: Data can change without rebuilding the app.
- **Cons**: Extra network request. Needs a fetch and loading state.
- **Why not**: (inferred) The catalogue is small and changes with the code.

### Alternative 2: A database or CMS
- **Pros**: Editable by non-developers.
- **Cons**: Needs a backend. The app has none.
- **Why not**: (inferred) The static hosting model in ADR-0004 does not allow a backend.

## Consequences
### Positive
- Prerequisites, credits and career lists are parsed once, in `buildProgram`.
- Adding a program means adding a file and registering it in `src/data/programs/index.js`, as `ARCHITECTURE.md` describes.

### Negative
- Any catalogue change needs a rebuild and a deployment.
- Course data sits in code files with no schema check. Errors show only at run time.

### Risks
- Credit values are strings such as "3/Lab". The parser in `src/utils/credits.js` reads the leading number, so a typo in a value changes the totals silently.
