# 8. Crosscutting concepts

## Persistence
- One localStorage entry, named `aiub_planner_v2`, holds `{ programId, byProgram }`. Each entry in `byProgram` has `completedCourses`, `careerPath`, `majorTrack`, `semesterPlan`, `startTerm`, `startYear` and `creditTargets`. (`src/context/PlannerContext.jsx`)
- `src/hooks/useLocalStorage.js` writes the whole object after each change. A storage error is ignored.
- The legacy key `aiub_cse_planner_v1` is read only when no v2 value exists. It is never deleted.

## Authentication and authorisation
Not applicable: the app has no users, accounts or server. Anyone with the site can use it, and data is only visible to the browser that stores it.

## Validation
- Prerequisite text is parsed by `parsePrereq` in `src/utils/prerequisites.js`. It accepts `Nil`, `Not mentioned`, comma or ampersand lists, and "N Credits Completed" gates.
- Credit strings are read by `parseCredit` in `src/utils/credits.js`. The number is the leading digits, and a `lab` word sets `hasLab`.
- Credit targets are clamped to 10 to 20 credits per season in `setCreditTargets` (`src/context/PlannerContext.jsx`). The start year must be a number, or it is set to null.

## Business rules
- Course status: a course is unlocked when every prerequisite is completed and any credit gate is met (`isUnlocked`).
- Projection: remaining credits (148 by default) are reduced by each term's target until they reach zero. A placed course in a later semester can push the result later (`projectGraduation` in `src/utils/graduation.js`).
- Elective slots: a slot counts as 3 credits in the planner and in the PDF.

## Error handling
- Storage errors are caught and ignored (`src/hooks/useLocalStorage.js`).
- Bad legacy JSON is caught and the defaults are used (`initialState` in `src/context/PlannerContext.jsx`).
- A blocked pop-up shows an alert and stops the export (`src/utils/exportPdf.js`).
- Reset asks the user to confirm with `window.confirm` (`src/components/Header.jsx`).
- A missing career list shows a short message (`src/components/CareerPathSelector.jsx`).

## Logging and monitoring
Not applicable: the repository has no logging library and no analytics. Errors are not reported anywhere.

## Internationalisation
The UI text is in English. Course titles and program names come from the data files. No translation layer exists.

## Styling
Dark theme colours and spacing are CSS variables in `src/index.css`. There is no CSS framework.

## Accessibility
Some controls have labels. For example, the course checkbox has an `aria-label` (`src/components/CourseCard.jsx`) and the program switcher has one (`src/components/ProgramSelector.jsx`). No audit has been run.

## PDF export
`src/utils/exportPdf.js` escapes course codes, titles and labels before inserting them into HTML with `escapeHtml`. It writes the page with `document.write` into a new window and runs `window.print()` once the page loads. The student saves the PDF from the print dialog. The footer of the page says the plan is approximate and should be confirmed with an advisor.

## Code organisation
- Components: default exports, one per file.
- Rules: pure functions in `src/utils/`.
- Data: plain objects in `src/data/programs/`, turned into normalised programs by `buildProgram`.
