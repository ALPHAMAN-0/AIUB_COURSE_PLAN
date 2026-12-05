# 3. Context and scope

This section describes who uses the planner and which external systems it touches. The diagram
is in [C4 Level 1: System context](../03-c4-model/01-system-context.md).

## Business context

A student opens the planner in a browser, picks a program, chooses a target career and ticks the
courses already finished. The student then arranges the remaining courses into semesters and
sees a projected graduation term. The student's data stays in that browser.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Student | Program, career, major track, completed courses, semester plan, start term and year, credit targets | Progress totals, locked and unlocked courses, projected graduation term, printable plan |
| Maintainer | Course catalogues and rules in `src/data/programs/` and `src/utils/`, and commits to `main` | A built site on GitHub Pages |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser localStorage | JSON text under the key `aiub_planner_v2`. The older key `aiub_cse_planner_v1` is read once. | Web Storage API, read and write in the browser |
| Browser print dialog | A print-styled HTML page in a new window | `window.open` and `window.print` (`src/utils/exportPdf.js`) |
| GitHub Pages | Static files over HTTPS | GitHub Pages artifact, uploaded by `actions/upload-pages-artifact@v3` |
| GitHub Actions | Workflow `deploy.yml` on push to `main` | `actions/configure-pages@v5`, `actions/deploy-pages@v4` |

The app reads no environment variables and calls no external API at run time.

## Scope

In scope: the browser app, its data catalogues, its planning rules, its persistence and its
deployment workflow.

Out of scope: student accounts, sharing between devices, enrolment or registration with AIUB,
grades, and any server-side storage. The repository contains none of these.

**Evidence:** `README.md`, `src/hooks/useLocalStorage.js`, `src/utils/exportPdf.js`,
`.github/workflows/deploy.yml`, `src/context/PlannerContext.jsx`
