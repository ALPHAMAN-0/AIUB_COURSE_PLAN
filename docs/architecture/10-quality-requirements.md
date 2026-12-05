# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  q["Quality of the planner"] --> c1["Correctness"]
  q --> c2["Privacy"]
  q --> c3["Usability"]
  q --> c4["Deployability"]
  q --> c5["Maintainability"]
  c1 --> c1a["Credits and prerequisites match the catalogue"]
  c2 --> c2a["No data leaves the browser"]
  c3 --> c3a["Locked courses explain what is missing"]
  c4 --> c4a["Push to main publishes the site"]
  c5 --> c5a["New program needs only a data file and a registration"]
```

## Quality scenarios
No performance, load or accessibility measurements exist in the repository. The scenarios below state the expected behaviour. Each one can be checked by hand. None has an automated test (see [§11](11-risks-and-technical-debt.md)).

| ID | Quality | Stimulus | Response | Measure |
|----|---------|----------|----------|---------|
| QS-01 | Correctness | A student ticks a course whose prerequisite is not ticked. | The checkbox is disabled, and the card lists the missing prerequisite. | Manual check on a locked course. |
| QS-02 | Correctness | A student reaches 100 credits. | Research Methodology unlocks (course gated at 100 credits). | Manual check with the CSE program. |
| QS-03 | Privacy | A student completes courses. | The app makes no network request to store them. | Check the browser network panel (manual). |
| QS-04 | Usability | A student reopens the site in the same browser. | The program, courses and plan are still there. | Manual check after a reload. |
| QS-05 | Usability | A student exports a plan with a blocked pop-up. | An alert asks to allow pop-ups. | Manual check. |
| QS-06 | Deployability | A commit lands on `main`. | The Pages workflow builds and deploys the site. | Workflow run in the Actions tab. |
| QS-07 | Maintainability | A maintainer adds a fourth program. | Only a new file in `src/data/programs/` and an entry in `src/data/programs/index.js` are needed. | Code review against `ARCHITECTURE.md` section 7. |
