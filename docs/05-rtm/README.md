# Requirements Traceability Matrix

The requirements below come from the feature list in `README.md` (rows with the source
`README.md`), and from behaviour that the code clearly implements (rows with the source
`Inferred from code`). No issues, tickets or other requirement documents exist in the repository.
The matrix was traced against the code at commit `365481a` (2026-12-05). It was last reviewed on
2026-12-06, and the requirements from the earlier matrix keep their IDs.

**Status legend:** `Implemented` (the code exists and does what the requirement says) ·
`Partial` (some of it exists, or it differs from its source) · `Not implemented` (stated but
missing in the code) · `Unverified` (the code exists, but reading it cannot tell whether it works)
· `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The student chooses one of three programs (CSE, DS, CNCS) on first load. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6.1](../02-arc42/06-runtime-view.md#61-first-load-and-choosing-a-program) | `src/App.jsx`, `src/components/ProgramSelector.jsx`, `src/data/programs/index.js` | None (no automated test) | Implemented |
| FR-02 | The student switches program from the header, and each program keeps its own progress. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-localstorage-persistence.md) | `src/components/Header.jsx`, `src/context/PlannerContext.jsx` | None (no automated test) | Implemented |
| FR-03 | Each program has a career list: CSE 17, DS 6, CNCS 6. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-program-catalogues-as-code.md) | `src/components/CareerPathSelector.jsx`, `src/data/programs/cse.js`, `src/data/programs/dataScience.js`, `src/data/programs/cncs.js` | None (no automated test) | Implemented |
| FR-04 | Choosing a career selects the matching major track. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-single-react-context-state.md) | `src/context/PlannerContext.jsx`, `src/components/MajorTrackSelector.jsx` | None (no automated test) | Implemented |
| FR-05 | Courses that match the career are flagged "Recommended" and can be filtered. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/components/CourseList.jsx`, `src/components/CourseCard.jsx` | None (no automated test) | Implemented |
| FR-06 | The student marks completed courses, and credit and percentage totals update and persist. | `README.md` | [§6.2](../02-arc42/06-runtime-view.md#62-marking-a-course-as-completed), [ADR-0003](../04-adr/0003-localstorage-persistence.md) | `src/components/CourseCard.jsx`, `src/components/ProgressDashboard.jsx`, `src/context/PlannerContext.jsx`, `src/hooks/useLocalStorage.js` | None (no automated test) | Implemented |
| FR-07 | Courses with unmet prerequisites are locked, with a note that lists what is missing. The README says the note is a tooltip. | `README.md` | [§6.2](../02-arc42/06-runtime-view.md#62-marking-a-course-as-completed), [§8](../02-arc42/08-crosscutting-concepts.md) | `src/utils/prerequisites.js`, `src/components/CourseCard.jsx` | None (no automated test) | Partial |
| FR-08 | Research Methodology unlocks at 100 credits completed, and Internship at 139. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/utils/prerequisites.js`, `src/data/programs/cse.js` | None (no automated test) | Implemented |
| FR-09 | The student drags courses into 8 semester columns, and each column shows its credits. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6.3](../02-arc42/06-runtime-view.md#63-placing-a-course-in-a-semester) | `src/components/SemesterPlanner.jsx`, `src/context/PlannerContext.jsx` | None (no automated test) | Implemented |
| FR-10 | The student filters by Core, My Major, Electives or Recommended, and searches by code or title. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/components/CourseList.jsx` | None (no automated test) | Implemented |
| FR-11 | The planner projects the graduation term from per-season credit targets (10 to 20 credits). | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§6.3](../02-arc42/06-runtime-view.md#63-placing-a-course-in-a-semester) | `src/utils/graduation.js`, `src/components/SemesterPlanner.jsx`, `src/context/PlannerContext.jsx` | None (no automated test) | Implemented |
| FR-12 | The student exports the semester plan as a printable page, which can be saved as PDF. | Inferred from code | [§6.4](../02-arc42/06-runtime-view.md#64-exporting-the-plan-as-pdf), [§8](../02-arc42/08-crosscutting-concepts.md#pdf-export), [ADR-0007](../04-adr/0007-pdf-export-through-print-dialog.md) | `src/utils/exportPdf.js`, `src/components/SemesterPlanner.jsx` | None (no automated test) | Implemented |
| FR-13 | The Reset button clears the progress of the active program. The README says it clears the completed courses, career, major track and semester plan. | `README.md`; `src/components/Header.jsx` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/components/Header.jsx`, `src/context/PlannerContext.jsx` | None (no automated test) | Partial |
| FR-14 | Progress saved under the older CSE key (`aiub_cse_planner_v1`) moves to the CSE program when no current data exists. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-localstorage-persistence.md) | `src/context/PlannerContext.jsx` | None (no automated test) | Implemented |
| FR-15 | The student sets the start term (Spring, Summer or Fall) and the start year, which label the semester columns. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#business-rules) | `src/components/SemesterPlanner.jsx`, `src/context/PlannerContext.jsx`, `src/data/programs/index.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Student data stays in the browser. The app has no server and makes no request to store data. | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-localstorage-persistence.md) | `src/hooks/useLocalStorage.js` | None (no automated test) | Implemented |
| NFR-02 | A push to `main` builds the site and deploys it to GitHub Pages. | `README.md`; `.github/workflows/deploy.yml` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-github-pages-deployment.md) | `.github/workflows/deploy.yml`, `package.json` | None (no automated test) | Implemented |
| NFR-03 | The app works under the sub-path /AIUB_COURSE_PLAN/ on GitHub Pages. | `README.md`; `CLAUDE.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0004](../04-adr/0004-github-pages-deployment.md) | `vite.config.js`, `src/components/Header.jsx` | None (no automated test) | Implemented |
| NFR-04 | The interface uses a dark theme with CSS variables and no CSS framework. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#styling) | `src/index.css` | None (no automated test) | Implemented |
| NFR-05 | Text taken from the catalogue is escaped before it is written into the exported page. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#pdf-export) | `src/utils/exportPdf.js` | None (no automated test) | Implemented |
| NFR-06 | If localStorage is blocked or full, the app still renders, and the failed write is ignored. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-10) | `src/hooks/useLocalStorage.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 15 |
| Non-functional requirements (NFR) | 6 |
| Total requirements | 21 |
| Requirements with an automated test | 0 |
| Status `Implemented` | 19 |
| Status `Partial` | 2 (FR-07, FR-13) |
| Status `Not implemented` | 0 |
| Status `Unverified` | 0 |
| Status `Removed` | 0 |

New IDs in this revision: FR-15 and NFR-06. No ID was renumbered or removed.

## Gaps

**Requirements without an automated test**
- All 21 requirements. The repository has no test files, and `package.json` has no `test` script.

**Documented behaviour that differs from the code**
- FR-07: the README says locked courses show a "tooltip". The code shows an inline "Needs" note on the course card (`src/components/CourseCard.jsx`).
- FR-13: the README says Reset clears the completed courses, career, major track and semester plan "from localStorage". The code clears only the active program. Other programs keep their data (`src/components/Header.jsx`, `src/context/PlannerContext.jsx`).

**Documented features missing from the code**
- None found. Every feature listed in `README.md` has code behind it.

**Other behaviour to note**
- The planner shows more than eight semester columns when a projection or a placed course needs them (`src/components/SemesterPlanner.jsx`). The README describes eight.
- The full list of risks, with the git-history finding, is in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md).
