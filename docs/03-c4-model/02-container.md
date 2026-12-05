# C4 Level 2: Container, AIUB Course Planner

This diagram opens the planner box. The planner is one deployable container, a React single-page
app that runs entirely in the browser. It is for technical readers.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["AIUB Course Planner [Software System]"]
        spa["<b>Planner Web App</b><br/>[Container: React 18 and Vite 5, static SPA]<br/>Runs in the browser: program picker, career, courses, semester planner"]
        store[("<b>Browser localStorage</b><br/>[Container: Web Storage]<br/>One JSON object under aiub_planner_v2")]
    end
    pages["<b>GitHub Pages</b><br/>[External System]"]
    actions["<b>GitHub Actions</b><br/>[External System]"]
    printdlg["<b>Browser print dialog</b><br/>[External System]"]

    student -->|"Uses<br/>[HTTPS]"| spa
    student -->|"Loads the static files from<br/>[HTTPS]"| pages
    maintainer -->|"Pushes to main, the workflow builds the SPA<br/>[Git]"| actions
    actions -->|"Deploys dist to<br/>[GitHub Pages artifact]"| pages
    spa -->|"Reads and writes JSON<br/>[Web Storage API]"| store
    spa -->|"Opens a print-styled window for<br/>[window.open, window.print]"| printdlg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,maintainer c4person
    class spa,store c4container
    class pages,actions,printdlg c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Planner Web App | Container | React 18, Vite 5, plain CSS | Renders every screen and runs all planning rules in the browser. |
| Browser localStorage | Data store (container) | Web Storage API | Keeps `{ programId, byProgram }` for the three programs. |
| Student | Person (role) | Web browser | Uses the app. |
| Maintainer | Person (role) | Git, npm | Changes the code and catalogues. |
| GitHub Pages | External system | GitHub Pages | Hosts the built files at `/AIUB_COURSE_PLAN/`. |
| GitHub Actions | External system | Workflow `deploy.yml` | Builds with Node 20 and deploys. |
| Browser print dialog | External system | `window.print` | Turns the print view into a PDF. |

There is no server, database or API in the repository. The web app is the only container that
the repository builds.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | Planner Web App | Uses the planner | HTTPS in a browser |
| Student | GitHub Pages | Loads the static files | HTTPS |
| Maintainer | GitHub Actions | Pushes to `main`, which starts the build | Git |
| GitHub Actions | GitHub Pages | Deploys `dist` | GitHub Pages artifact |
| Planner Web App | Browser localStorage | Reads on start, writes after each change | Web Storage API |
| Planner Web App | Browser print dialog | Opens the plan for printing | `window.open`, `window.print` |

**Evidence:** `package.json`, `vite.config.js`, `src/main.jsx`, `src/hooks/useLocalStorage.js`,
`src/utils/exportPdf.js`, `.github/workflows/deploy.yml`
