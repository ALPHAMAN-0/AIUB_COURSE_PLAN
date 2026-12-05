# Documentation index

This folder holds the project documentation for the AIUB Course Planner. It follows a docs-as-code approach: the documents live in the repository next to the code they describe.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | Architecture documentation in the arc42 structure (12 sections). |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs): one file per significant decision. |
| [adr/template.md](adr/template.md) | Blank template for a new ADR. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements linked to design, code and tests. |

The root `README.md` in the repository is the user-facing guide (features, local development, deployment). The root `ARCHITECTURE.md` is an earlier, shorter architecture note. The arc42 pages in this folder go deeper and link to it where relevant.

## Docs as code

These rules apply to every change in this repository:

1. **Docs live in the repo.** Documentation is Markdown in the same repository as the code. There is no separate wiki.
2. **Diagrams are Mermaid.** Diagrams are written as Mermaid code blocks so they render on GitHub.
3. **Docs change with the code.** A pull request that changes behaviour, structure, configuration or deployment also updates the affected document.
4. **New decisions get a new ADR.** An architectural decision is recorded as a new ADR. An accepted ADR is never rewritten. If a decision changes, write a new ADR that supersedes the old one and update the old ADR's status.
5. **Every new requirement gets an RTM row.** Add a row to [requirements/traceability-matrix.md](requirements/traceability-matrix.md) with its design, implementation and verification links.
6. **Only real facts.** Document what the code and configuration show. Mark guesses as `(inferred)`.

## Related files outside this folder

- [../README.md](../README.md): user guide and deployment steps.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): earlier architecture note with a directory map.
- [../CLAUDE.md](../CLAUDE.md): command reference and rules for the development tools.
