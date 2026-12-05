# ADR-0002: Build the planner as a React and Vite single-page app

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The planner is an interactive tool with tabs, drag and drop, filters and live totals. It has no server-side pages. The dependencies in `package.json` are React 18 (react and react-dom ^18.3.1), Vite 5 (vite ^5.4.10) and @vitejs/plugin-react. Source files use plain JavaScript (JSX and JS files), with no TypeScript config in the repository.

## Decision
We build the planner as a single-page app with React 18 components, bundled and served by Vite 5. The project uses ES modules (`"type": "module"`).

## Alternatives Considered
### Alternative 1: Static HTML with vanilla JavaScript
- **Pros**: No build step. Smallest bundle.
- **Cons**: Rendering the course board, filters and semester columns by hand is more code to maintain.
- **Why not**: (inferred) The UI is stateful and component-based, which suits React.

### Alternative 2: A full framework such as Next.js
- **Pros**: Routing and server rendering in one tool.
- **Cons**: Server features are not needed. Static export adds configuration.
- **Why not**: (inferred) The app has no server routes and needs only a static bundle.

## Consequences
### Positive
- Components are small and each lives in one file in `src/components/`.
- Vite gives a fast dev server (`npm run dev`) and a static production build (`npm run build`).

### Negative
- No TypeScript. Data shape errors are found at run time, not at compile time.

### Risks
- Vite and React major versions move. The caret ranges in `package.json` allow minor and patch updates.
