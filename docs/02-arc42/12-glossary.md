# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short document that records one decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder (https://arc42.org). |
| BSc | Bachelor of Science. |
| C4 | The C4 model, a set of diagrams at different zoom levels. See the [C4 model](../03-c4-model/README.md). |
| CNCS | BSc in Computer Network & Cyber Security. Program id `cncs`. |
| Core course | A course every student of a program takes. It is listed in the program's core list. |
| Credit gate | A prerequisite that is a number of credits completed, such as "100 Credits Completed". |
| Credit target | The credits a student plans to take in a season (spring, summer or fall). Limited to 10 to 20. |
| CSE | BSc in Computer Science & Engineering. Program id `cse`. |
| Data Science (DS) | BSc in Data Science. Program id `dataScience`. |
| Elective slot | A placeholder in a semester for an elective, such as "DS MAJOR 1". Counts as 3 credits. |
| Graduation projection | The estimated final term, from the credit targets and the courses placed. |
| localStorage | The browser's key-value store, used for all planner data. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (https://adr.github.io/madr/). |
| Major track | A group of major electives, such as Software Engineering. Chosen directly or set by a career. |
| Planner State | The React Context that holds the planner's state and actions. |
| Prerequisite | A course that must be completed before another course can be taken. |
| Program | One of the three degree catalogues: CSE, DS or CNCS. |
| Recommended course | A course flagged because it matches the selected career. |
| RTM | Requirements traceability matrix. It links requirements to design, code and tests. |
| Term | One of the three academic seasons in `TERM_ORDER`: spring, summer, fall. |
| usePlanner | The React hook that gives components access to the planner state. |

**Evidence:** `src/data/programs/index.js`, `src/context/PlannerContext.jsx`,
`src/utils/graduation.js`, `src/utils/prerequisites.js`, `README.md`
