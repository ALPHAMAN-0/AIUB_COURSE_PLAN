# C4 model

The C4 model (https://c4model.com) shows the planner's architecture as maps at different zoom
levels. Each level answers a different question, and the same names are used on every page.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The planner as one box, its users and the external systems | Everyone |
| 2 | [02-container.md](02-container.md) | The web app, the browser storage and the external systems around them | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the web app | Developers |
| 4 | [04-code.md](04-code.md) | The core planner data model | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the build runs and where the site is served | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets and, for containers and components, its
   technology.
2. Every arrow has a label that says what it does and the protocol or technology.
3. Every diagram has a heading with its level and scope.
4. A diagram shows at most about 15 to 20 elements.
5. A name is the same on every page, in arc42, in the ADRs and in the RTM.
6. Only what the code shows is drawn. Platform behaviour that the code calls is allowed, and
   is marked `(inferred)` when it is not stated in the code.

**Names used on every page:** Student, Maintainer, AIUB Course Planner, Planner Web App,
Browser localStorage, GitHub Pages, GitHub Actions, GitHub repository, Browser print dialog,
Entry, App, Planner State, Storage Hook, UI Components, Program Catalogues, Planning Rules,
PDF Export.
