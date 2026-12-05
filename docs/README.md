# AIUB Course Planner: documentation

The AIUB Course Planner is a browser-only React and Vite app. Students of the three AIUB BSc
programs (CSE, Data Science, CNCS) use it to pick a career path, tick finished courses, check
prerequisites and plan semesters. It has no server, and its progress is kept in localStorage.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. They are the project's own notes, and they are not changed by
this documentation:

- [../README.md](../README.md): the user guide, with local development and deployment steps.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): an earlier, shorter architecture note with a directory map.
- [../CLAUDE.md](../CLAUDE.md): command reference and rules for the development tools.
- Root notes (`App.md`, `Components.md`, `Entry.md`, `Hooks.md`, `Instruction.md`,
  `PlannerContext.md`, `ProgramData.md`, `Utils.md`): short notes outside this documentation.
  Their overlap with these docs is listed as R-14 in [arc42 §11](02-arc42/11-risks-and-technical-debt.md).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `365481a` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) to the five pillars. Facts re-checked against the code at this commit. |
| 2026-12-05 | `365481a` | Whole repository. First version, in the older layout. |
