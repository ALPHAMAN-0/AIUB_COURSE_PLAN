# 5. Building block view

## Level 1: the app as one system

```mermaid
flowchart TD
  main["src main jsx entry"] --> provider["PlannerProvider in src context PlannerContext jsx"]
  provider --> app["App in src App jsx"]
  app --> ui["UI components in src components"]
  ui --> provider
  provider --> hook["useLocalStorage in src hooks"]
  provider --> data["Program data in src data programs"]
  provider --> utils["Rules in src utils"]
  ui --> utils
  hook --> storage["Browser localStorage"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Mounts the React tree inside `React.StrictMode` and `PlannerProvider`. | `src/main.jsx` |
| Root app | Shows the program picker until a program is chosen. Then shows the header, progress, tabs and footer. | `src/App.jsx` |
| Planner state | Holds state and actions, and derives totals and course status. | `src/context/PlannerContext.jsx` |
| Persistence hook | Reads and writes one localStorage key. | `src/hooks/useLocalStorage.js` |
| Program data | Course catalogues, careers and major labels per program. | `src/data/programs/` |
| Rules | Prerequisite parsing, credit parsing, graduation projection and PDF export. | `src/utils/` |
| UI components | Screens and widgets. | `src/components/` |
| Styles | Theme variables and layout. | `src/index.css` |
| Static assets | Logo and favicon. | `public/aiub-logo.svg`, `public/favicon.svg` |

## Level 2: inside the main blocks

### 2a. UI components (`src/components/`)

| Component | Responsibility |
|-----------|----------------|
| `src/components/Header.jsx` | Title, program switcher, credit pill and the Reset button (with a confirmation). |
| `src/components/ProgramSelector.jsx` | Program picker on first load (`mode="picker"`) and switcher in the header (`mode="switcher"`). |
| `src/components/TabNav.jsx` | Switches between the Career, Courses and Planner tabs. |
| `src/components/ProgressDashboard.jsx` | Credits earned, remaining, core courses done and percentage. |
| `src/components/CareerPathSelector.jsx` | Lists the program's careers and stores the selected one. |
| `src/components/MajorTrackSelector.jsx` | Lets the student pick or change the major track. |
| `src/components/CourseList.jsx` | Course board with search and the Core, My Major, Electives and Recommended filters. |
| `src/components/CourseCard.jsx` | One course: checkbox, prerequisite chips and the lock note. |
| `src/components/SemesterPlanner.jsx` | Semester columns, drag and drop, start term and credit targets, projection and PDF button. |

### 2b. Data and rules

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Program registry | Builds each program with `buildProgram`. Exports `programs`, `programById`, term labels and `DEFAULT_PROGRAM_ID`. | `src/data/programs/index.js` |
| CSE catalogue | Core courses, electives, majors and 17 careers. | `src/data/programs/cse.js` |
| Data Science catalogue | Semester-based core, electives, slots and 6 careers. | `src/data/programs/dataScience.js` |
| CNCS catalogue | Semester-based core, electives, slots and 6 careers. | `src/data/programs/cncs.js` |
| Prerequisites | Parses prerequisite text and checks unlock status. | `src/utils/prerequisites.js` |
| Credits | Reads the leading number from a credit string. | `src/utils/credits.js` |
| Graduation | Projects the graduation term from credit targets and placed courses. | `src/utils/graduation.js` |
| PDF export | Writes a print-styled page into a new window. | `src/utils/exportPdf.js` |

## Level 2 diagram for the program data flow

```mermaid
flowchart LR
  raw["Raw catalogue modules cse dataScience cncs"] --> build["buildProgram in programs index"]
  build --> prog["Program object with courseByCode and careers"]
  prog --> ctx["PlannerContext derives status"]
  ctx --> comps["Components"]
```

## Related
- Runtime behaviour: [6. Runtime view](06-runtime-view.md)
- Root directory map: [../../ARCHITECTURE.md](../../ARCHITECTURE.md)
