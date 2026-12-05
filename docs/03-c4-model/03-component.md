# C4 Level 3: Components, Planner Web App

This diagram zooms into the Planner Web App container. The app has no separate back-end
container, so only one container gets a component diagram. It is for developers.

```mermaid
flowchart TB
    entry["<b>Entry</b><br/>[Component: React entry]<br/>Mounts App inside StrictMode and PlannerProvider"]
    app["<b>App</b><br/>[Component: React]<br/>Shows the program picker, then the header, tabs and planner"]
    subgraph ctxBoundary ["State and persistence"]
        ctx["<b>Planner State</b><br/>[Component: React Context]<br/>State, actions and derived totals (PlannerContext)"]
        hook["<b>Storage Hook</b><br/>[Component: useLocalStorage]<br/>Reads and writes one localStorage key"]
    end
    subgraph uiBoundary ["UI Components"]
        ui["<b>UI Components</b><br/>[Component: React]<br/>Header, TabNav, ProgressDashboard, CareerPathSelector, MajorTrackSelector, CourseList, CourseCard, SemesterPlanner, ProgramSelector"]
    end
    subgraph dataBoundary ["Data and rules"]
        catalogues["<b>Program Catalogues</b><br/>[Component: JavaScript modules]<br/>cse, dataScience and cncs, normalised by buildProgram"]
        rules["<b>Planning Rules</b><br/>[Component: pure functions]<br/>Prerequisites, credit parsing and graduation projection"]
        pdf["<b>PDF Export</b><br/>[Component: exportPdf]<br/>Writes an escaped, print-styled page into a new window"]
    end
    storage[("<b>Browser localStorage</b><br/>[Container: Web Storage]")]

    entry --> app
    entry --> ctx
    app --> ui
    ui --> ctx
    ctx --> hook
    hook --> storage
    ctx --> catalogues
    ctx --> rules
    ui --> rules
    ui --> pdf

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class storage c4container
    class entry,app,ctx,hook,ui,catalogues,rules,pdf c4component
    style ctxBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
    style uiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
    style dataBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry | Component | React 18 | Mounts the tree in `React.StrictMode` with `PlannerProvider`. | `src/main.jsx` |
| App | Component | React | Program gate, then header, dashboard, tabs and footer. | `src/App.jsx` |
| Planner State | Component | React Context | Holds state and actions, derives `completedSet` and totals. | `src/context/PlannerContext.jsx` |
| Storage Hook | Component | React hook | Reads the key on start and writes it after each change. | `src/hooks/useLocalStorage.js` |
| UI Components | Component group | React | Screens and widgets, one per file. | `src/components/` |
| Program Catalogues | Component group | JavaScript modules | Course lists, electives, careers and majors per program. | `src/data/programs/` |
| Planning Rules | Component group | Pure functions | Prerequisite parsing, credit parsing and graduation projection. | `src/utils/prerequisites.js`, `src/utils/credits.js`, `src/utils/graduation.js` |
| PDF Export | Component | `window.open` and `window.print` | Builds the print page and closes the window after printing. | `src/utils/exportPdf.js` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry | App | Renders the root component | React render |
| Entry | Planner State | Wraps the app in the provider | React context |
| App | UI Components | Renders the tabs and widgets | React props and hooks |
| UI Components | Planner State | Reads state and calls actions through `usePlanner()` | React context |
| Planner State | Storage Hook | Persists the state object | Hook call |
| Storage Hook | Browser localStorage | Reads and writes JSON | Web Storage API |
| Planner State | Program Catalogues | Looks up the active program | Import |
| Planner State | Planning Rules | Checks unlock status and missing prerequisites | Import |
| UI Components | Planning Rules | Projects graduation and shows the credits of each semester | Import |
| UI Components | PDF Export | Sends the plan to the print view | Function call |

## Notes

- The state object holds `programId` and `byProgram`. Each program has its own planner data.
- Catalogue data is turned into course and career lookups once, by `buildProgram` in
  `src/data/programs/index.js`.

**Evidence:** `src/main.jsx`, `src/App.jsx`, `src/context/PlannerContext.jsx`,
`src/hooks/useLocalStorage.js`, `src/components/`, `src/data/programs/index.js`,
`src/utils/`
