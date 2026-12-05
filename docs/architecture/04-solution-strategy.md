# 4. Solution strategy

| Area | Choice | Why (short) | Decision record |
|------|--------|-------------|-----------------|
| Framework | React 18 components, bundled by Vite 5 | Stateful UI with many small components. Fast dev server and static build. | [ADR-0002](../adr/0002-react-vite-single-page-app.md) |
| Persistence | Browser localStorage, one JSON object under `aiub_planner_v2` | No server. Student data stays in the browser. | [ADR-0003](../adr/0003-localstorage-persistence.md) |
| Hosting and delivery | Static build on GitHub Pages, deployed by GitHub Actions on push to `main` | Free static hosting in the same repository. | [ADR-0004](../adr/0004-github-pages-deployment.md) |
| Course data | JavaScript modules per program, normalised at start-up | Small, rarely changing data. No backend. | [ADR-0005](../adr/0005-program-catalogues-as-code.md) |
| State management | One React Context with a `usePlanner()` hook | Shared state with no extra library. | [ADR-0006](../adr/0006-single-react-context-state.md) |
| Degree rules | Pure functions in `src/utils/` for prerequisites, credits and graduation | Rules are testable in isolation (inferred). No tests exist yet. | [Building blocks](05-building-block-view.md) |
| Styling | Plain CSS with variables, no framework | README: custom dark theme with no framework. | Not recorded as an ADR: small visual choice. |
| Export | Browser print dialog for PDF | No PDF library. No extra dependency. | Not recorded as an ADR: see [§8](08-crosscutting-concepts.md#pdf-export). |

## How the strategy meets the quality goals
- **Accuracy of degree rules.** Rules live in one place each (`src/utils/prerequisites.js`, `src/utils/credits.js`, `src/utils/graduation.js`) and the data is parsed once in `src/data/programs/index.js`.
- **Privacy.** No network call is made to store data. The only storage is localStorage.
- **Simple deployment.** One workflow builds and publishes the site.
- **Extensibility.** `ARCHITECTURE.md` section 7 lists where each kind of change goes.
