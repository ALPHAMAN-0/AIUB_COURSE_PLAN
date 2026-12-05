# 1. Introduction and goals

## Purpose
The AIUB Course Planner helps students of the AIUB BSc programs plan their degree. The README describes it as a web app that helps students "plan their 148-credit BSc degree based on their target career". The app supports three programs:

- BSc in Computer Science & Engineering (CSE, shortName `cse`)
- BSc in Data Science (DS, shortName `dataScience`)
- BSc in Computer Network & Cyber Security (CNCS, shortName `cncs`)

## Key features
- **Program picker and switcher.** The first screen asks for a program. The header switches between programs. Progress is kept per program.
- **Career paths.** Each program has its own career list: CSE has 17, DS has 6 and CNCS has 6 (declared in `src/data/programs/`). Picking a career selects a major track and flags recommended courses.
- **Completed-course tracker.** Students check off finished courses. A dashboard shows credits earned, credits remaining, core courses done and the percentage toward the degree.
- **Prerequisite locking.** Courses with unmet prerequisites are disabled, with a note that lists what is missing. Two courses are gated by credits completed (100 and 139).
- **Semester planner.** Courses are dragged into semester columns. Each column shows its credits. A projection estimates the graduation term from credit targets per season.
- **Filters and search.** Filters for core, major, electives and recommended courses. Search matches the course code or title.
- **PDF export.** The plan opens in a print view, where the browser can save it as PDF.

## Top quality goals
1. **Accuracy of degree rules.** Credits, prerequisites and credit gates must match the program data. (Derived from the feature list and `src/utils/prerequisites.js`.)
2. **Privacy.** Student progress stays in the browser. No account or server is used. (README and `src/hooks/useLocalStorage.js`.)
3. **Simple to run and deploy.** A static build with one CI workflow. (`.github/workflows/deploy.yml`.)
4. **Easy to extend.** New programs, tabs and rules have clear places to go. (`ARCHITECTURE.md` section 7.)
5. **Clear, dark-theme UI.** (README: custom dark theme with CSS variables.)

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Students of the three programs | Plan a degree, track progress, export a plan. |
| Repository maintainers | Keep catalogues, rules and deployment correct. |
| Academic advisors | The PDF footer says the plan is approximate and should be confirmed with an advisor. |
