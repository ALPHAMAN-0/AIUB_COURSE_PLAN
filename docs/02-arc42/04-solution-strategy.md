# 4. Solution strategy

The planner is a static React app with its state in the browser. Each choice below is recorded
in an ADR, or in the note under the table when it is a small choice.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Interactive UI with many small parts | React 18 components, bundled by Vite 5 | [ADR-0002](../04-adr/0002-react-vite-single-page-app.md) |
| Keep progress without a server | One JSON object in browser localStorage under `aiub_planner_v2` | [ADR-0003](../04-adr/0003-localstorage-persistence.md) |
| Publish on every change | Static build deployed to GitHub Pages by GitHub Actions on push to `main` | [ADR-0004](../04-adr/0004-github-pages-deployment.md) |
| Small, rarely changing course data | JavaScript modules per program, normalised at start-up by `buildProgram` | [ADR-0005](../04-adr/0005-program-catalogues-as-code.md) |
| Shared state with no extra library | One React Context with a `usePlanner()` hook | [ADR-0006](../04-adr/0006-single-react-context-state.md) |
| Degree rules | Pure functions in `src/utils/` for prerequisites, credits and graduation | [§5 Building block view](05-building-block-view.md) |
| Export a PDF with no library | The browser print dialog, from a print-styled page | [ADR-0007](../04-adr/0007-pdf-export-through-print-dialog.md) |
| Styling | Plain CSS with variables, no framework | Not recorded as an ADR: a small visual choice. |

## How the strategy meets the quality goals

- **Functional suitability (degree rules).** Each rule lives in one place: `src/utils/prerequisites.js`,
  `src/utils/credits.js`, `src/utils/graduation.js`. The catalogue is parsed once, in
  `src/data/programs/index.js`. No automated test checks these rules yet (§11, R-01).
- **Security and privacy.** No network call stores data. The only storage is localStorage.
- **Deployability.** One workflow builds and publishes the site.
- **Maintainability.** `ARCHITECTURE.md` section 7 lists where each kind of change goes, and §5
  of this folder lists the same blocks.

**Evidence:** `package.json`, `src/context/PlannerContext.jsx`, `src/utils/`,
`src/data/programs/index.js`, `.github/workflows/deploy.yml`, `ARCHITECTURE.md`
