# 6. Runtime view

Four scenarios cover the main paths. Each one runs in the browser with no server call. The
participant names match the [C4 Level 3](../03-c4-model/03-component.md) names.

## 6.1 First load and choosing a program

The app starts, reads the saved state and shows the program picker if no program is chosen.

```mermaid
sequenceDiagram
  participant S as "Student"
  participant M as "Entry"
  participant P as "Planner State"
  participant L as "Browser localStorage"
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

If v2 data is absent but `aiub_cse_planner_v1` exists, the state starts from the legacy data and
puts it under the CSE program (`initialState` in `src/context/PlannerContext.jsx`).

## 6.2 Marking a course as completed

A tick updates the program's completed list, which changes the credit totals and the lock state
of every course.

```mermaid
sequenceDiagram
  participant S as "Student"
  participant C as "UI Components"
  participant P as "Planner State"
  participant L as "Browser localStorage"
  participant D as "ProgressDashboard"
  S->>C: tick the checkbox
  C->>P: toggleCourse with the course code
  P->>P: update completedCourses list
  P->>L: write state after render effect
  P-->>D: new totalCreditsCompleted
  P-->>C: new unlock status for every course
```

A course that is locked and not completed has its checkbox disabled
(`disabled={!unlocked && !completed}` in `src/components/CourseCard.jsx`).

## 6.3 Placing a course in a semester

Dragging a course into a semester column stores the semester number. The projection is then
recalculated.

```mermaid
sequenceDiagram
  participant S as "Student"
  participant SP as "UI Components"
  participant P as "Planner State"
  participant G as "Planning Rules"
  S->>SP: drag a course onto a semester column
  SP->>P: assignSemester with code and semester number
  P->>P: update semesterPlan map
  SP->>G: projectGraduation with plan and credit targets
  G-->>SP: terms needed and final term label
  SP-->>S: column totals and projection update
```

The number of visible columns grows when the projection or a placed course needs more than the
program's `semesterCount` (8 for all three programs). See `semesterCount` in
`src/components/SemesterPlanner.jsx`.

## 6.4 Exporting the plan as PDF

The PDF button opens a print-styled page. The browser then shows its print dialog.

```mermaid
sequenceDiagram
  participant S as "Student"
  participant SP as "UI Components"
  participant E as "PDF Export"
  participant W as "Print window"
  S->>SP: click the PDF button
  SP->>E: downloadPlannerPdf with plan data
  E->>W: open a blank window
  E->>W: write escaped HTML and a print script
  W->>W: after 100 ms, call window.print
  W-->>S: print dialog, where the student saves a PDF
  W->>W: on afterprint, close the window
```

If the browser blocks pop-ups, `src/utils/exportPdf.js` shows an alert and stops. See
[ADR-0007](../04-adr/0007-pdf-export-through-print-dialog.md).

**Evidence:** `src/context/PlannerContext.jsx`, `src/components/CourseCard.jsx`,
`src/components/SemesterPlanner.jsx`, `src/utils/exportPdf.js`
