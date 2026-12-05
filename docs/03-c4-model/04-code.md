# C4 Level 4: Code, core planner data model

This level shows the core data shapes of the planner. It is for developers. It is written only
for the data model, because the code has no ORM or schema. The fields are the ones the code reads.

```mermaid
classDiagram
    class Program {
        +string id
        +string shortName
        +string name
        +int totalCredits
        +int semesterCount
        +courseByCode
        +careers
        +careerById
    }
    class Course {
        +string code
        +string title
        +string[] prerequisites
        +int creditRequirement
        +int credits
        +bool hasLab
        +string category
        +int defaultSemester
    }
    class Career {
        +string id
        +string majorTrack
    }
    class PlannerProgramState {
        +string[] completedCourses
        +string careerPath
        +string majorTrack
        +object semesterPlan
        +string startTerm
        +int startYear
        +object creditTargets
    }
    class PlannerStorage {
        +string programId
        +byProgram
    }
    Program "1" *-- "*" Course : lists
    Program "1" *-- "*" Career : offers
    PlannerStorage "1" *-- "*" PlannerProgramState : keeps one per program
    PlannerProgramState ..> Course : refers to by code
    PlannerProgramState ..> Career : refers to by id
```

## Elements

| Element | Built in | Responsibility |
|---------|----------|----------------|
| Program | `buildProgram` in `src/data/programs/index.js` | One degree catalogue, normalised. |
| Course | `buildCourse` in `src/data/programs/index.js` | One course. Credits come from `parseCredit`, prerequisites from `parsePrereq`. |
| Career | Career lists in `src/data/programs/*.js` | A career path that selects a major track. |
| PlannerProgramState | `emptyPlanner` in `src/context/PlannerContext.jsx` | Per-program progress: completed courses, career, plan, term and credit targets. |
| PlannerStorage | `PlannerProvider` in `src/context/PlannerContext.jsx` | The whole localStorage value under `aiub_planner_v2`. |

**Evidence:** `src/data/programs/index.js`, `src/context/PlannerContext.jsx`,
`src/utils/credits.js`, `src/utils/prerequisites.js`
