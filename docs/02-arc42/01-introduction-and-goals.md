# 1. Introduction and goals

The planner helps a student of one of the three AIUB BSc programs plan a 148-credit degree
around a target career.

## Requirements overview

The planner supports three programs: BSc in Computer Science & Engineering (CSE, id `cse`), BSc
in Data Science (DS, id `dataScience`) and BSc in Computer Network & Cyber Security (CNCS, id
`cncs`). The key features are:

- **Program picker and switcher.** The first screen asks for a program. The header switches
  between programs, and each program keeps its own progress (FR-01, FR-02).
- **Career paths.** CSE has 17 careers, Data Science 6 and CNCS 6. A chosen career selects a
  major track and flags recommended courses (FR-03, FR-04, FR-05).
- **Completed-course tracker.** Students tick finished courses. The dashboard shows credits,
  core courses and percentage progress (FR-06).
- **Prerequisite locking.** A course with unmet prerequisites is disabled, with a note that
  lists what is missing. Research Methodology unlocks at 100 credits and Internship at 139
  (FR-07, FR-08).
- **Semester planner.** Courses are dragged into semester columns, and each column shows its
  credits. A projection estimates the graduation term from credit targets (FR-09, FR-11,
  FR-15).
- **Filters and search.** Core, My Major, Electives and Recommended filters, and search by code
  or title (FR-10).
- **PDF export.** The plan opens in a print view, where the browser can save it as PDF (FR-12).

The full list with status and evidence is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Functional suitability: the degree rules match the catalogues | Credits, prerequisites and credit gates must be right. Related: FR-07, FR-08, FR-11. No automated test checks them yet (see §11). |
| 2 | Security and privacy: student data stays in the browser | No account or server is used. Related: NFR-01, NFR-05. |
| 3 | Maintainability: new programs, tabs and rules have clear places to go | `ARCHITECTURE.md` section 7 lists where each kind of change goes (inferred from the note's purpose). |
| 4 | Portability: the site works under the GitHub Pages sub-path | Related: NFR-03. |
| 5 | Usability: a clear dark-theme interface, with locked courses explained | Related: NFR-04, FR-07. |

Deployability is also a goal: a push to `main` publishes the site (NFR-02).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Student | Plan a degree, track progress and export a plan. |
| Maintainer | Keep the catalogues, the degree rules and the deployment correct. |
| Academic advisor | Confirms the plan. The PDF footer says the plan is approximate and should be confirmed with an advisor. |

**Evidence:** `README.md`, `src/data/programs/`, `src/utils/prerequisites.js`,
`src/hooks/useLocalStorage.js`, `src/utils/exportPdf.js`, `ARCHITECTURE.md`
