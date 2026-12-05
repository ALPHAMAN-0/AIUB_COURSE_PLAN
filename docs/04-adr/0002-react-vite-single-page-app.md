---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Build the planner as a React and Vite single-page app

## Context and Problem Statement

The planner is an interactive tool with tabs, drag and drop, filters and live totals. It has no
server-side pages. Which framework and build tool should build it?

## Decision Drivers

* Stateful UI with many small components
* Fast development server and a static production build
* No server routes to render

## Considered Options

* React 18 with Vite 5 (single-page app)
* Static HTML with vanilla JavaScript
* A full framework such as Next.js

## Decision Outcome

Chosen option: "React 18 with Vite 5", because the UI is stateful and component-based, and the
app needs only a static bundle, which Vite produces from plain JavaScript modules.

### Consequences

* Good, because each component lives in one file in `src/components/`.
* Good, because `npm run dev` starts a fast dev server and `npm run build` writes `dist/`.
* Bad, because there is no TypeScript. Data shape errors are found at run time (see
  [ADR-0005](0005-program-catalogues-as-code.md)).

### Confirmation

`package.json` lists `react` and `react-dom` (^18.3.1), `vite` (^5.4.10) and
`@vitejs/plugin-react` (^4.3.4), and `"type": "module"`. `src/main.jsx` mounts the React tree.
The repository has no TypeScript configuration.

## Pros and Cons of the Options

### Static HTML with vanilla JavaScript

* Good, because there is no build step and the bundle is smallest.
* Bad, because rendering the course board, filters and semester columns by hand is more code
  to maintain (inferred).

### Next.js

* Good, because routing and server rendering come in one tool.
* Bad, because the app has no server routes and would need static-export configuration
  (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json` (first added in commit `27bbe94`, 2026-05-25), `vite.config.js`,
`src/main.jsx`. The original reasoning was not recorded; points marked (inferred) are
reconstructed. Related: [arc42 §4](../02-arc42/04-solution-strategy.md).
