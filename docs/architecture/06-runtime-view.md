# 6. Runtime view

Four scenarios cover the main paths. Each one runs in the browser with no server call.

## 6.1 First load and choosing a program

```mermaid
sequenceDiagram
  participant S as "Student"
  participant M as "main jsx"
  participant P as "PlannerProvider"
  participant L as "localStorage"
  participant A as "App"
  M->>P: render inside StrictMode
  P->>L: read key aiub_planner_v2
  L-->>P: no value or saved state
  P->>A: program is null on first visit
  A-->>S: show program picker
  S->>A: click a program card
  A->>P: setProgram with the program id
  P->>L: write updated state
  A-->>S: show header, dashboard and tabs
```

If v2 data is absent but `aiub_cse_planner_v1` exists, the provider uses it as the starting state for the CSE program (`src/context/PlannerContext.jsx`).

## 6.2 Marking a course as completed

```mermaid
sequenceDiagram
  participant S as "Student"
  participant C as "CourseCard"
  participant P as "PlannerContext"
  participant L as "localStorage"
  participant D as "ProgressDashboard"
  S->>C: tick the checkbox
  C->>P: toggleCourse with the course code
  P->>P: update completedCourses set
  P->>L: write state after render effect
  P-->>D: new totalCreditsCompleted
  P-->>C: new unlock status for every course
```

A course that is locked and not completed has its checkbox disabled (`disabled={!unlocked && !completed}` in `src/components/CourseCard.jsx`).

## 6.3 Placing a course in a semester

```mermaid
sequenceDiagram
  participant S as "Student"
  participant SP as "SemesterPlanner"
  participant P as "PlannerContext"
  participant G as "graduation utils"
  S->>SP: drag a course onto a semester column
  SP->>P: assignSemester with code and semester number
  P->>P: update semesterPlan map
  SP->>G: projectGraduation with plan and credit targets
  G-->>SP: terms needed and final term label
  SP-->>S: column totals and projection update
```

The number of visible columns grows if the projection or a placed course needs more than eight semesters (`semesterCount` in `src/components/SemesterPlanner.jsx`).

## 6.4 Exporting the plan as PDF

```mermaid
sequenceDiagram
  participant S as "Student"
  participant SP as "SemesterPlanner"
  participant E as "exportPdf"
  participant W as "New browser window"
  S->>SP: click the PDF button
  SP->>E: downloadPlannerPdf with plan data
  E->>W: window open with blank target
  E->>W: write escaped HTML and a print script
  W->>W: on load call window print after 100 ms
  W-->>S: print dialog where the student saves a PDF
  W->>W: on afterprint close the window
```

If the browser blocks pop-ups, `src/utils/exportPdf.js` shows an alert and stops.
