# 10. Quality requirements

The quality goals from §1 are broken down here into scenarios. No performance, load or
accessibility measurements exist in the repository, so each scenario is a manual check. None has
an automated test (see [§11](11-risks-and-technical-debt.md)).

## Quality tree

```mermaid
flowchart LR
  q["Quality of the planner"] --> c1["Functional suitability"]
  q --> c2["Security and privacy"]
  q --> c3["Usability"]
  q --> c4["Deployability"]
  q --> c5["Maintainability"]
  c1 --> s1["QS-01, QS-02"]
  c2 --> s2["QS-03, QS-04"]
  c3 --> s3["QS-04, QS-05"]
  c4 --> s4["QS-06"]
  c5 --> s5["QS-07"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Functional suitability | Source: a student. Stimulus: ticks a course whose prerequisite is not ticked. Response: the checkbox is disabled, and the card lists the missing prerequisite. | Manual check on a locked course. Target not defined. | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Functional suitability | Source: a student in CSE. Stimulus: reaches 100 credits. Response: Research Methodology unlocks. | Manual check with the CSE program. Target not defined. | FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Security and privacy | Source: a student. Stimulus: completes courses. Response: the app makes no network request to store them. | Browser network panel, checked by hand. Target not defined. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Usability | Source: a student. Stimulus: reopens the site in the same browser. Response: the program, courses and plan are still there. | Manual check after a reload. Target not defined. | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Usability | Source: a student. Stimulus: exports a plan while pop-ups are blocked. Response: an alert asks the student to allow pop-ups. | Manual check. Target not defined. | FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Deployability | Source: the maintainer. Stimulus: a commit lands on `main`. Response: the Pages workflow builds and deploys the site. | Workflow run in the Actions tab. Target not defined. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Maintainability | Source: the maintainer. Stimulus: adds a fourth program. Response: only a new file in `src/data/programs/` and an entry in `src/data/programs/index.js` are needed. | Code review against `ARCHITECTURE.md` section 7. Target not defined. | None (quality scenario only) |

**Evidence:** `src/utils/prerequisites.js`, `src/components/CourseCard.jsx`,
`src/hooks/useLocalStorage.js`, `.github/workflows/deploy.yml`, `ARCHITECTURE.md`
