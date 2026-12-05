# 9. Architecture decisions

The decisions are kept in [../04-adr/](../04-adr/README.md). This table links each one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-react-vite-single-page-app.md) | Build the planner as a React and Vite single-page app | accepted | 2026-05-25 |
| [0003](../04-adr/0003-localstorage-persistence.md) | Keep planner state in browser localStorage | accepted | 2026-05-25 |
| [0004](../04-adr/0004-github-pages-deployment.md) | Deploy the static build to GitHub Pages with GitHub Actions | accepted | 2026-05-25 |
| [0005](../04-adr/0005-program-catalogues-as-code.md) | Keep program course catalogues as JavaScript modules | accepted | 2026-05-25 |
| [0006](../04-adr/0006-single-react-context-state.md) | Hold planner state in one React Context | accepted | 2026-05-25 |
| [0007](../04-adr/0007-pdf-export-through-print-dialog.md) | Export the plan through the browser print dialog | accepted | 2026-05-26 |

**Evidence:** `docs/04-adr/`, `git log --diff-filter=A` for the files named in each ADR
