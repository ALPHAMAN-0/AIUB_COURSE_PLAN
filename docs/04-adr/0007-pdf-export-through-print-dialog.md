---
status: accepted
date: 2026-05-26
decision-makers: project maintainers
---

# Export the plan through the browser print dialog

## Context and Problem Statement

Students want to keep their semester plan as a PDF. The app is a static site with no server,
and it has no PDF library in its dependencies. How should the plan be turned into a PDF?

## Decision Drivers

* No server-side rendering is available
* No extra runtime dependency
* The output must be readable and printable on any modern browser

## Considered Options

* Open a print-styled page in a new window and let the browser save it as PDF
* A client-side PDF library
* Render the plan as an image

## Decision Outcome

Chosen option: "Open a print-styled page in a new window and let the browser save it as PDF",
because it needs no dependency and no server, and the browser's own dialog creates the PDF.

### Consequences

* Good, because `src/utils/exportPdf.js` adds no library to `package.json`.
* Good, because the print styles are plain CSS in the generated page.
* Bad, because a blocked pop-up stops the export. The app shows an alert in that case.
* Bad, because the saved file depends on the browser's print settings.

### Confirmation

`src/utils/exportPdf.js` opens a window, writes escaped HTML with `document.write` and calls
`window.print()` after 100 ms. `package.json` lists no PDF dependency.

## Pros and Cons of the Options

### A client-side PDF library

* Good, because the PDF layout is fixed by code and does not depend on print settings.
* Bad, because it adds a dependency and more code to maintain (inferred).

### Render the plan as an image

* Good, because it is simple to capture.
* Bad, because the result is not text and is hard to read or print well (inferred).

## More Information

New record, written on 2026-12-06 from the code, for a decision that had no ADR before. Evidence:
`src/utils/exportPdf.js`, `src/components/SemesterPlanner.jsx`, `package.json`; the export was
added in commit `0325c4f` (2026-05-26). Points marked (inferred) are the author's reconstruction
of the options. Related: [arc42 §8](../02-arc42/08-crosscutting-concepts.md#pdf-export).
