# 3. Context and scope

## Business context
A student opens the planner in a browser. They pick their program, choose a target career and mark the courses they have finished. They then arrange the remaining courses into semesters and see a projected graduation term. Students own their data. The app keeps no copy of it outside their browser.

| Actor | Input | Output |
|---------|-------|--------|
| Student | Program, career, completed courses, semester plan, term calendar and credit targets | Progress totals, locked and unlocked courses, projected graduation term, printable plan |
| Repository maintainer | Course catalogues and rules in `src/data/programs/` and `src/utils/` | A built site |

## Technical context

```mermaid
flowchart LR
  student["Student in a web browser"]
  app["Planner single-page app"]
  storage["Browser localStorage key aiub_planner_v2"]
  printwin["Browser print dialog for PDF"]
  pages["GitHub Pages site"]
  actions["GitHub Actions workflow"]
  repo["GitHub repository main branch"]

  student -->|"picks program, checks courses, drags courses"| app
  app -->|"reads and writes JSON"| storage
  app -->|"opens print view"| printwin
  pages -->|"serves static files"| student
  student -->|"loads site"| pages
  repo -->|"push to main"| actions
  actions -->|"npm run build and deploy dist"| pages
```

## Scope
In scope: the browser app, its data catalogues, its planning rules and its deployment workflow.

Out of scope: student accounts, sharing between devices, enrolment or registration with AIUB, grades, and any server-side storage. The repository contains none of these.

## External interfaces

| Interface | Direction | Details |
|-----------|-----------|---------|
| Browser localStorage | Read and write | One entry, named `aiub_planner_v2`. The older entry `aiub_cse_planner_v1` is read once for migration. |
| Browser print dialog | Output | `src/utils/exportPdf.js` opens a new window and calls `window.print()`. |
| GitHub Pages and Actions | Output | `.github/workflows/deploy.yml` uses the actions configure-pages v5, upload-pages-artifact v3 and deploy-pages v4. |
