# 11. Risks and technical debt

Each item was seen in the code, the configuration or the git history. Severity is a judgement
(inferred). Highest priority first.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation | Severity (inferred) |
|----|--------------|----------|--------|----------------------|---------------------|
| R-15 | Two commits in the history removed injected code. `f25107d` (2026-10-31) removed a remote-code loader from `vite.config.js`. `b732e57` (2026-11-01) removed an `init` script that the `dev` and `build` scripts ran, and a `.vscode` task file. The current tree has none of these, and a text scan of the tracked source and config files found no code-loading or network calls. | `git log`: `f25107d`, `b732e57`; `package.json` scripts | A copy of the repository cloned or run before 2026-11-01 may still contain the injected code, and running `npm run dev` or `npm run build` there ran it. | Clone again from `main` before running anything. Check older local copies for `.vscode/tasks.json` and an `init` file. Review the history before reuse. | High |
| R-01 | No automated tests and no lint script. | `package.json`, `CLAUDE.md` | Changes to the rules in `src/utils/` and to the catalogues can break without a signal. | Add unit tests for `src/utils/prerequisites.js`, `src/utils/credits.js` and `src/utils/graduation.js`, then a `test` script. | High |
| R-07 | The install step falls back silently: `npm ci \|\| npm install`. | `.github/workflows/deploy.yml` | A broken lock file is hidden, and the build can use other versions. | Use `npm ci` only. | Medium |
| R-09 | Catalogue data has no schema check. Credit strings such as `3/Lab` are read with `parseInt`. | `src/data/programs/`, `src/utils/credits.js` | A typo changes totals without an error. | Validate the catalogue at build time. | Medium |
| R-02 | The README says Reset clears "all completed courses ... from localStorage". The code clears only the active program. | `README.md`; `src/components/Header.jsx` (the confirm dialog names the active program only); `reset` in `src/context/PlannerContext.jsx` | Users may expect a full reset and find other programs unchanged. | Correct the README sentence, or add a "reset all programs" action. | Medium |
| R-04 | Elective slots are counted as 3 credits in two places. | `src/components/SemesterPlanner.jsx`; `src/utils/exportPdf.js` | If a slot has another credit value, the totals in the planner and the PDF are wrong. | Read the slot credit from the data. | Medium |
| R-03 | The README says locked courses show a "tooltip". The code shows an inline "Needs" note on the card. | `README.md`; `src/components/CourseCard.jsx` | The documentation does not match the UI. | Update the README wording. | Low |
| R-05 | Constants are duplicated: `MIN_TERM_CREDITS`, `MAX_TERM_CREDITS` and `DEFAULT_CREDIT_TARGETS` are defined in two files. | `src/context/PlannerContext.jsx`; `src/utils/graduation.js` | The values can drift apart. | Keep one definition and import it. | Low |
| R-06 | `initialState()` runs on every render of `PlannerProvider`, because it is passed as a value and not a function. | `src/context/PlannerContext.jsx` | Extra localStorage reads on each render. | Pass a function (lazy initial state) to `useLocalStorage`. | Low |
| R-08 | GitHub Actions are pinned to major tags, not to commit SHAs. | `.github/workflows/deploy.yml` | A changed tag could alter the build or the deploy. | Pin each action to a full commit SHA. | Low |
| R-10 | Storage errors are ignored. | `src/hooks/useLocalStorage.js` | A full or disabled store loses changes with no message. | Show a warning when a save fails. | Low |
| R-11 | The legacy key `aiub_cse_planner_v1` is never removed. | `src/context/PlannerContext.jsx` | Old data stays in the browser. | Remove the key after the migration, once users have moved. | Low |
| R-12 | The base path is fixed to `/AIUB_COURSE_PLAN/`. | `vite.config.js` | A fork or rename breaks the asset paths until the value is changed. | Read the base from an environment variable at build time. | Low |
| R-13 | Columns grow beyond eight semesters when a course is placed later. The README describes eight slots. | `src/components/SemesterPlanner.jsx` | The UI can show more columns than the README expects. | Document the behaviour, or cap the placement. | Low |
| R-14 | Root-level notes (`ARCHITECTURE.md`, `Components.md`, `Entry.md`, `Hooks.md`, `Utils.md` and others) overlap with these docs. | Repository root | Two sources may disagree. | Point the root notes at `docs/`, or retire them. | Low |

**Evidence:** `git log --format='%as %h %s'`, `package.json`, `vite.config.js`,
`.github/workflows/deploy.yml`, `src/context/PlannerContext.jsx`, `src/hooks/useLocalStorage.js`,
`src/components/SemesterPlanner.jsx`, `src/utils/exportPdf.js`, `src/utils/credits.js`
