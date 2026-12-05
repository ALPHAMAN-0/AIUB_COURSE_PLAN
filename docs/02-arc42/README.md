# arc42: architecture of the AIUB Course Planner

The AIUB Course Planner is a browser-only React single-page app, built with Vite. It helps a
student of one of three BSc programs (CSE, Data Science, CNCS) choose a career path, mark
completed courses, see which courses are locked, and plan semesters. All state stays in the
browser's localStorage. The built site is served from GitHub Pages by a GitHub Actions workflow.
There is no server, database or API in the repository.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the planner does for the three programs, its key features and its quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Browser-only, localStorage, React 18 and Vite 5, GitHub Pages under `/AIUB_COURSE_PLAN/`. |
| 3 | [Context and scope](03-context-and-scope.md) | The student, the maintainer, the browser storage, the print dialog and GitHub. Scope excludes accounts and AIUB systems. |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technology choices and how they meet the quality goals. |
| 5 | [Building block view](05-building-block-view.md) | The entry point, planner state, storage hook, UI components, program catalogues, planning rules and PDF export. |
| 6 | [Runtime view](06-runtime-view.md) | First load, marking a course, placing a course in a semester, and exporting the plan. |
| 7 | [Deployment view](07-deployment-view.md) | Build on GitHub Actions with Node 20, deploy to GitHub Pages, run locally with Vite. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, validation, business rules, error handling, styling and PDF export. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Links to the seven ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and manual quality scenarios. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No automated tests, README mismatches, install fallback, catalogue checks, git history of removed injected code. |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs. |

## Quick tour

For a ten-minute overview, read §1, §3, §4 and §5. The diagrams are in
[C4 model](../03-c4-model/README.md). The decisions are in [ADR index](../04-adr/README.md).
The requirements and their status are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `package.json`, `vite.config.js`, `.github/workflows/deploy.yml`,
`src/App.jsx`, `src/context/PlannerContext.jsx`
