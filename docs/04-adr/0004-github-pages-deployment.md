---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Deploy the static build to GitHub Pages with GitHub Actions

## Context and Problem Statement

After `vite build` the planner is static files, and the repository is on GitHub. Where and how
should the built site be published, given that it must work under a sub-path?

## Decision Drivers

* Free static hosting in the same repository
* Publishing with no manual step after a push
* The app must be served from `/AIUB_COURSE_PLAN/`

## Considered Options

* GitHub Pages, deployed by a GitHub Actions workflow
* Vercel or Netlify
* Commit the built `dist` folder

## Decision Outcome

Chosen option: "GitHub Pages, deployed by a GitHub Actions workflow", because the repository
already runs on GitHub, Pages needs no extra account, and the workflow publishes every push to
`main` with no manual step.

### Consequences

* Good, because every push to `main` builds and publishes the site.
* Good, because `vite.config.js` sets `base: '/AIUB_COURSE_PLAN/'`, so assets load under the
  sub-path.
* Bad, because the `base` path is tied to the repository name. A fork or rename needs a change
  in `vite.config.js`, as the README notes.
* Bad, because the install step is `npm ci || npm install`. If `npm ci` fails, the build falls
  back to `npm install`, which can pick other versions than the lock file (see
  [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-07).

### Confirmation

`.github/workflows/deploy.yml` runs on push to `main` and on manual dispatch, builds with Node
20, and deploys `./dist` with `actions/upload-pages-artifact@v3` and `actions/deploy-pages@v4`.
`.gitignore` lists `dist`, so build output is not committed.

## Pros and Cons of the Options

### Vercel or Netlify

* Good, because they offer preview deployments and simple setup.
* Bad, because they add another account and another service to manage (inferred).

### Commit the built `dist` folder

* Good, because CI does not need to build.
* Bad, because build output would live in Git and go out of date easily (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.github/workflows/deploy.yml` (first added in commit `27bbe94`, 2026-05-25; Pages setup in
commit `7995d03`, same day), `vite.config.js`, `.gitignore`, `README.md`. The original reasoning
was not recorded; points marked (inferred) are reconstructed. Related:
[arc42 §7](../02-arc42/07-deployment-view.md).
