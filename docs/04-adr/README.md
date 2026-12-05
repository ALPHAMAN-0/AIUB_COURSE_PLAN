# Architecture Decision Records

This folder records the significant technical decisions of the AIUB Course Planner in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-react-vite-single-page-app.md) | Build the planner as a React and Vite single-page app | accepted | 2026-05-25 |
| [0003](0003-localstorage-persistence.md) | Keep planner state in browser localStorage | accepted | 2026-05-25 |
| [0004](0004-github-pages-deployment.md) | Deploy the static build to GitHub Pages with GitHub Actions | accepted | 2026-05-25 |
| [0005](0005-program-catalogues-as-code.md) | Keep program course catalogues as JavaScript modules | accepted | 2026-05-25 |
| [0006](0006-single-react-context-state.md) | Hold planner state in one React Context | accepted | 2026-05-25 |
| [0007](0007-pdf-export-through-print-dialog.md) | Export the plan through the browser print dialog | accepted | 2026-05-26 |

Dates for ADR-0002 to ADR-0007 are the earliest git evidence for the decision (the commit that
first added the code). ADR-0001 was first recorded on 2026-12-05.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
