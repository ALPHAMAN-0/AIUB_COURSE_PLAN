# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| The app runs in the browser only. There is no server code in the repository. | Repository file list; `README.md` |
| Persistence uses browser localStorage. | `src/hooks/useLocalStorage.js`; `README.md` |
| UI is React 18 (react and react-dom ^18.3.1), built with Vite 5 (vite ^5.4.10) and @vitejs/plugin-react ^4.3.4. | `package.json` |
| Modules use ES module syntax (`"type": "module"`). | `package.json` |
| The app is served under the sub-path /AIUB_COURSE_PLAN/. | `vite.config.js` |
| Hosting is GitHub Pages, deployed by GitHub Actions on Node 20. | `.github/workflows/deploy.yml` |
| Styling is plain CSS with variables. No CSS framework. | `README.md`; `src/index.css` |
| No TypeScript config and no test or lint script. | `package.json` |

## Organisational constraints
- Only the `main` branch triggers deployment. (`.github/workflows/deploy.yml`)
- Development commands are `npm run dev`, `npm run build` and `npm run preview`. There is no test command. (`package.json`; `CLAUDE.md`)

## Conventions
- Components are default exports, one per file, with PascalCase file names in `src/components/`. (`src/App.jsx` imports)
- All global state is read through the `usePlanner()` hook. (`src/context/PlannerContext.jsx`)
- Vite `base` must match the repository name for GitHub Pages. (`README.md`; `CLAUDE.md`)
- New architectural decisions are recorded as ADRs in `docs/adr/`. (`docs/README.md`)
