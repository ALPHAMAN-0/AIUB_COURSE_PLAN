# 11. Risks and technical debt

Each item was seen in the code or in the documentation files during reading. Severity is a judgement (inferred).

| ID | Risk or debt | Where seen | Effect | Suggested mitigation | Severity (inferred) |
|----|--------------|-----------|--------|----------------------|---------------------|
| R-01 | No automated tests and no lint script. | `package.json`, `CLAUDE.md` | Rule changes in `src/utils/` and the catalogues can break silently. | Add unit tests for `src/utils/prerequisites.js`, `src/utils/credits.js` and `src/utils/graduation.js`, then a `test` script. | High |
| R-02 | README says Reset clears "all completed courses ... from localStorage". The code clears only the active program. | `README.md`; `src/components/Header.jsx` (confirm text says "for {program} only"); `reset` in `src/context/PlannerContext.jsx` | Users may expect a full reset and find other programs unchanged. | Correct the README sentence, or add a "reset all programs" action. | Medium |
| R-03 | README says locked courses show a "tooltip". The code shows an inline note ("Needs: ...") on the card. | `README.md`; `src/components/CourseCard.jsx` | Documentation does not match the UI. | Update the README wording. | Low |
| R-04 | Elective slots are counted as 3 credits in two places. | `src/components/SemesterPlanner.jsx`; `src/utils/exportPdf.js` | If a slot has another credit value, totals in the planner and the PDF are wrong. | Read the slot credit from the data. | Medium |
| R-05 | Constants are duplicated. `MIN_TERM_CREDITS`, `MAX_TERM_CREDITS` and `DEFAULT_CREDIT_TARGETS` are defined in both files. | `src/context/PlannerContext.jsx`; `src/utils/graduation.js` | Values can drift apart. | Keep one definition and import it. | Low |
| R-06 | `initialState()` runs on every render of `PlannerProvider` because it is passed as an argument, not a function. | `src/context/PlannerContext.jsx` | Extra localStorage reads on each render. | Pass a function (lazy initial state) to `useLocalStorage`. | Low |
| R-07 | Install step falls back silently: `npm ci || npm install`. | `.github/workflows/deploy.yml` | A broken lock file can be hidden, and the build may use other versions. | Use `npm ci` only. | Medium |
| R-08 | GitHub Actions are pinned to major tags, not commit SHAs. | `.github/workflows/deploy.yml` | A changed tag could alter the build or deploy. | Pin to full commit SHAs. | Low |
| R-09 | Catalogue data has no schema check. Credit strings such as "3/Lab" are parsed with parseInt. | `src/data/programs/`; `src/utils/credits.js` | A typo can change totals without an error. | Validate the catalogue at build time. | Medium |
| R-10 | Storage errors are ignored. | `src/hooks/useLocalStorage.js` | A full or disabled store loses changes with no message. | Show a warning when a save fails. | Low |
| R-11 | Legacy key `aiub_cse_planner_v1` is never removed. | `src/context/PlannerContext.jsx` | Old data stays in the browser. | Remove the key after migration, once users have moved. | Low |
| R-12 | The base path is fixed to /AIUB_COURSE_PLAN/. | `vite.config.js` | A fork or rename breaks the asset paths until the value is changed. | Read the base from an environment variable at build time. | Low |
| R-13 | Columns grow beyond eight semesters when a course is placed later. The README describes eight slots. | `src/components/SemesterPlanner.jsx` | The UI can show more columns than the README expects. | Document the behaviour, or cap the placement. | Low |
| R-14 | Root-level notes and `ARCHITECTURE.md` overlap with this documentation. | Repository root | Two sources may disagree. | Point the root notes at `docs/` or retire them. | Low |
