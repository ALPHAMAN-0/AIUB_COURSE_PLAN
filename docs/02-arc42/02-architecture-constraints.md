# 2. Architecture constraints

These constraints limit the design. Each one is taken from a file in the repository.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The app runs in the browser only. There is no server code, database or API. | The repository has no server files. `README.md`, `src/main.jsx`. |
| Persistence uses browser localStorage, under the key `aiub_planner_v2`. | `src/hooks/useLocalStorage.js`, `src/context/PlannerContext.jsx`. |
| The UI is React 18 (`react` and `react-dom` ^18.3.1), built with Vite 5 (`vite` ^5.4.10) and `@vitejs/plugin-react` ^4.3.4. | `package.json`. |
| Modules use ES module syntax (`"type": "module"`). Source files are plain JavaScript (`.js` and `.jsx`). | `package.json`. No TypeScript configuration exists. |
| The app is served under the sub-path `/AIUB_COURSE_PLAN/`. | `vite.config.js` (`base`), `README.md`. |
| Hosting is GitHub Pages. GitHub Actions builds with Node 20 on `ubuntu-latest`. | `.github/workflows/deploy.yml`. |
| Styling is plain CSS with variables, with no CSS framework. | `README.md`, `src/index.css`. |
| There is no test script and no lint script. | `package.json` (scripts: `dev`, `build`, `preview`). |

## Organisational constraints

- Every push to `main` runs the deploy workflow, so a push to `main` is also a release.
  (`.github/workflows/deploy.yml`)
- The commands for development are `npm run dev`, `npm run build` and `npm run preview`.
  (`package.json`, `CLAUDE.md`)
- No licence file or contribution guide exists in the repository. No licence or contributor rule
  is stated, so none is assumed here.

## Conventions

- Components are default exports, one per file, with PascalCase file names in
  `src/components/`. (`src/App.jsx` imports)
- All shared planner state is read through the `usePlanner()` hook. (`src/context/PlannerContext.jsx`)
- Degree rules are pure functions in `src/utils/`. (`src/utils/`)
- The Vite `base` must equal the repository name for GitHub Pages. (`README.md`, `CLAUDE.md`)
- Architecture decisions are recorded as ADRs in `docs/04-adr/`. (`docs/README.md`)

**Evidence:** `package.json`, `vite.config.js`, `.github/workflows/deploy.yml`, `README.md`,
`CLAUDE.md`, `src/index.css`
