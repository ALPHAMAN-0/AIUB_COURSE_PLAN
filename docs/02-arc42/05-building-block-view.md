# 5. Building block view

This section shows the planner's parts and what each one is responsible for. The container and
component diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and
[C4 Level 3](../03-c4-model/03-component.md), and the names here are the same as there.

## Level 1: the app as one system

The Planner Web App is one container. Inside it, the entry point mounts the state provider, the
state provider uses the storage hook, the program catalogues and the planning rules, and the UI
components read the state and call the rules.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry | Mounts the React tree inside `React.StrictMode` and `PlannerProvider`. | `src/main.jsx` |
| App | Shows the program picker until a program is chosen. Then shows the header, dashboard, tabs and footer. | `src/App.jsx` |
| Planner State | Holds the state and its actions, and derives `completedSet` and the credit totals. | `src/context/PlannerContext.jsx` |
| Storage Hook | Reads and writes one localStorage key. | `src/hooks/useLocalStorage.js` |
| UI Components | Screens and widgets. | `src/components/` |
| Program Catalogues | Course lists, electives, careers and major labels per program. | `src/data/programs/` |
| Planning Rules | Prerequisite parsing, credit parsing and graduation projection. | `src/utils/prerequisites.js`, `src/utils/credits.js`, `src/utils/graduation.js` |
| PDF Export | Writes a print-styled page into a new window. | `src/utils/exportPdf.js` |
| Styles | Theme variables and layout. | `src/index.css` |
| Static assets | Logo and favicon. | `public/aiub-logo.svg`, `public/favicon.svg` |

## Level 2: inside the main blocks

### UI Components

| Component | Responsibility |
|-----------|----------------|
| `src/components/Header.jsx` | Title, program switcher, credit pill and the Reset button, which asks for confirmation. |
| `src/components/ProgramSelector.jsx` | Program picker on first load (`mode="picker"`) and program switcher in the header (`mode="switcher"`). |
| `src/components/TabNav.jsx` | Switches between the Career, Courses and Planner tabs. |
| `src/components/ProgressDashboard.jsx` | Credits earned, remaining, core courses done and percentage. |
| `src/components/CareerPathSelector.jsx` | Lists the program's careers and stores the selected one. Shows a short message when a program has no careers. |
| `src/components/MajorTrackSelector.jsx` | Lets the student pick or change the major track. |
| `src/components/CourseList.jsx` | Course board with search and the Core, My Major, Electives and Recommended filters. |
| `src/components/CourseCard.jsx` | One course: checkbox, prerequisite chips and the "Needs" note for a locked course. |
| `src/components/SemesterPlanner.jsx` | Semester columns, drag and drop, start term and year, credit targets, projection and the PDF button. |

Detail for this group is in [C4 Level 3](../03-c4-model/03-component.md#elements).

### Program Catalogues and Planning Rules

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Program registry | Builds each program with `buildProgram`. Exports `programs`, `programById`, term labels, `DEFAULT_PROGRAM_ID` (`cse`). | `src/data/programs/index.js` |
| CSE catalogue | Core courses, electives, major labels and 17 careers. | `src/data/programs/cse.js` |
| Data Science catalogue | Semester-based core courses, electives, elective slots and 6 careers. | `src/data/programs/dataScience.js` |
| CNCS catalogue | Semester-based core courses, electives, elective slots and 6 careers. | `src/data/programs/cncs.js` |
| Prerequisites | Parses prerequisite text and checks whether a course is unlocked. | `src/utils/prerequisites.js` |
| Credits | Reads the leading number of a credit string and the lab flag. | `src/utils/credits.js` |
| Graduation | Projects the graduation term from the credit targets and the placed courses. | `src/utils/graduation.js` |
| PDF export | Writes a print-styled page into a new window. | `src/utils/exportPdf.js` |

## Level 2 diagram for the program data flow

```mermaid
flowchart LR
  raw["Raw catalogue modules cse dataScience cncs"] --> build["buildProgram in programs index"]
  build --> prog["Program object with courseByCode and careers"]
  prog --> ctx["Planner State derives course status"]
  ctx --> comps["UI Components"]
```

## Important interfaces between blocks

- `usePlanner()` returns the state, the derived values and the actions. Components use it and
  nothing else to change state.
- `parsePrereq` and `parseCredit` turn catalogue strings into numbers and lists, once, when the
  program is built.

## Related

- Runtime behaviour: [6. Runtime view](06-runtime-view.md)
- Root directory map: [ARCHITECTURE.md](../../ARCHITECTURE.md)

**Evidence:** `src/main.jsx`, `src/App.jsx`, `src/context/PlannerContext.jsx`,
`src/components/`, `src/data/programs/index.js`, `src/utils/`
