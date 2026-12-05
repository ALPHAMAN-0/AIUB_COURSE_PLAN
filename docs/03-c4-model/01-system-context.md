# C4 Level 1: System context, AIUB Course Planner

This diagram shows the planner as one box, the people who use it and the external systems it
depends on. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Chooses a program and career, ticks finished courses, plans semesters"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Updates course catalogues, rules and deployment"])
    planner["<b>AIUB Course Planner</b><br/>[Software System]<br/>Helps a student plan a 148-credit BSc degree"]
    storage["<b>Browser localStorage</b><br/>[Browser storage]<br/>Keeps the student's progress in the browser"]
    printdlg["<b>Browser print dialog</b><br/>[External System]<br/>Saves the plan as PDF when the student chooses Save as PDF"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the built static site"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Builds and deploys the site on push to main"]
    repo["<b>GitHub repository</b><br/>[External System]<br/>Holds the source code and the docs"]

    student -->|"Uses the planner through<br/>[HTTPS, browser]"| planner
    maintainer -->|"Pushes commits to main<br/>[Git]"| repo
    repo -->|"Triggers the deploy workflow<br/>[GitHub event]"| actions
    actions -->|"Uploads the dist folder<br/>[GitHub Pages artifact]"| pages
    student -->|"Loads the site from<br/>[HTTPS]"| pages
    planner -->|"Reads and writes progress<br/>[Web Storage API]"| storage
    planner -->|"Opens a print view for<br/>[window.print]"| printdlg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,maintainer c4person
    class planner c4system
    class storage,printdlg,pages,actions,repo c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person (role) | Web browser | Plans a degree in one of the three programs (CSE, Data Science, CNCS). |
| Maintainer | Person (role) | Git, npm | Keeps the course catalogues, the degree rules and the deployment working. |
| AIUB Course Planner | Software system | React 18, Vite 5 | Program picker, progress tracker, prerequisite locking and semester planner. |
| Browser localStorage | Browser storage | Web Storage API | Holds one JSON object under `aiub_planner_v2`. |
| Browser print dialog | External system | `window.print` | Lets the student save the plan as a PDF. |
| GitHub Pages | External system | GitHub Pages | Serves the static files to students. |
| GitHub Actions | External system | `.github/workflows/deploy.yml` | Runs `npm run build` and deploys `dist`. |
| GitHub repository | External system | Git | Source of truth for the code and docs. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | AIUB Course Planner | Chooses a program, career and courses | HTTPS in a browser |
| Maintainer | GitHub repository | Pushes commits to `main` | Git |
| GitHub repository | GitHub Actions | Starts the deploy workflow on push to `main` | GitHub event |
| GitHub Actions | GitHub Pages | Uploads the built site | GitHub Pages artifact |
| Student | GitHub Pages | Loads the site | HTTPS |
| AIUB Course Planner | Browser localStorage | Reads and writes progress | Web Storage API |
| AIUB Course Planner | Browser print dialog | Opens a print-styled page | `window.print` |

The planner makes no request to a server to store data. The AIUB systems (enrolment, grades)
are out of scope and not shown.

**Evidence:** `README.md`, `.github/workflows/deploy.yml`, `src/hooks/useLocalStorage.js`,
`src/context/PlannerContext.jsx`, `src/utils/exportPdf.js`
