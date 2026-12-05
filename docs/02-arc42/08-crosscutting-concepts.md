# 8. Crosscutting concepts

These concepts apply across several blocks. Each one names its source files.

## Persistence

- One localStorage entry, named `aiub_planner_v2`, holds `{ programId, byProgram }`. Each entry
  in `byProgram` has `completedCourses`, `careerPath`, `majorTrack`, `semesterPlan`,
  `startTerm`, `startYear` and `creditTargets`. (`src/context/PlannerContext.jsx`)
- `src/hooks/useLocalStorage.js` reads the key on start and writes the whole object after each
  change. A storage error is ignored. See [ADR-0003](../04-adr/0003-localstorage-persistence.md).
- The legacy key `aiub_cse_planner_v1` is read only when no v2 value exists. It is never deleted.

## Authentication and authorisation

Not applicable: the app has no users, accounts or server. Anyone with the site can use it, and
the data is visible only to the browser that stores it.

## Validation

- Prerequisite text is parsed by `parsePrereq` in `src/utils/prerequisites.js`. It accepts `Nil`,
  `Not mentioned`, comma or ampersand lists, and "N Credits Completed" gates.
- Credit strings are read by `parseCredit` in `src/utils/credits.js`. The number is the leading
  digits, and the word `lab` sets `hasLab`.
- Credit targets are clamped to 10 to 20 credits per season in `setCreditTargets`
  (`src/context/PlannerContext.jsx`). The start year must be a number, or it is set to null.

## Business rules

- Course status: a course is unlocked when every prerequisite is completed and any credit gate is
  met (`isUnlocked` in `src/utils/prerequisites.js`).
- Projection: the remaining credits (148 by default) are reduced by each term's target until they
  reach zero. A placed course in a later semester can push the result later
  (`projectGraduation` in `src/utils/graduation.js`).
- Elective slots: a slot counts as 3 credits in the planner and in the PDF, in
  `src/components/SemesterPlanner.jsx` and `src/utils/exportPdf.js`. See §11, R-04.
- Calendar: a year has three terms, Spring, Summer and Fall (`TERM_ORDER` in
  `src/data/programs/index.js`). Labels start from the student's start term.

## Error handling

- Storage errors are caught and ignored (`src/hooks/useLocalStorage.js`).
- Bad legacy JSON is caught and the defaults are used (`initialState` in `src/context/PlannerContext.jsx`).
- A blocked pop-up shows an alert and stops the export (`src/utils/exportPdf.js`).
- Reset asks for confirmation with `window.confirm` and clears the active program only
  (`src/components/Header.jsx`).
- A program with no careers shows a short message (`src/components/CareerPathSelector.jsx`).

## Logging and monitoring

Not applicable: the repository has no logging library and no analytics. Errors are not reported
anywhere.

## Internationalisation

The UI text is in English. Course titles and program names come from the data files. No
translation layer exists.

## Styling

Dark-theme colours and spacing are CSS variables in `src/index.css`. There is no CSS framework.

## Accessibility

Some controls have labels. For example, the course checkbox has an `aria-label`
(`src/components/CourseCard.jsx`), and the program switcher has one (`src/components/ProgramSelector.jsx`).
No accessibility audit has been run.

## PDF export

`src/utils/exportPdf.js` escapes course codes, titles and labels before it inserts them into
HTML with `escapeHtml`. It writes the page with `document.write` into a new window and runs
`window.print()` once the page has loaded. The student saves the PDF from the print dialog. The
footer of the page says the plan is approximate and should be confirmed with an advisor. See
[ADR-0007](../04-adr/0007-pdf-export-through-print-dialog.md).

## Code organisation

- Components: default exports, one per file (`src/components/`).
- Rules: pure functions in `src/utils/`.
- Data: plain objects in `src/data/programs/`, turned into normalised programs by `buildProgram`.

**Evidence:** `src/context/PlannerContext.jsx`, `src/hooks/useLocalStorage.js`,
`src/utils/prerequisites.js`, `src/utils/credits.js`, `src/utils/graduation.js`,
`src/utils/exportPdf.js`, `src/components/Header.jsx`, `src/index.css`
