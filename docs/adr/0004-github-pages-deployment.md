# ADR-0004: Deploy the static build to GitHub Pages with GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The planner is static files after `vite build`. The repository is on GitHub. The README documents GitHub Pages as the host, with the site at the project's GitHub Pages address (the README gives the pattern with the username as a placeholder). The app must work under a sub-path, so `vite.config.js` sets `base: '/AIUB_COURSE_PLAN/'`.

## Decision
We build with `npm run build` in `.github/workflows/deploy.yml` and deploy the `dist` folder to GitHub Pages. The workflow runs on every push to `main` and on manual dispatch. The Pages source is GitHub Actions.

## Alternatives Considered
### Alternative 1: Deploy to Vercel or Netlify
- **Pros**: Preview deployments and simple setup.
- **Cons**: Another account and another service to manage.
- **Why not**: (inferred) The repository already uses GitHub Actions, and Pages needs no extra account.

### Alternative 2: Commit the built `dist` folder
- **Pros**: No build in CI.
- **Cons**: Build output in Git. Easy to get out of date.
- **Why not**: `.gitignore` lists `dist`, so build output is not committed.

## Consequences
### Positive
- Every push to `main` publishes the site with no manual step.
- The build runs on Node 20 in CI, as set in the workflow.

### Negative
- The `base` path is tied to the repository name. A fork or rename needs a change in `vite.config.js`, as the README notes.

### Risks
- The install step is `npm ci || npm install`. If `npm ci` fails, the build silently uses `npm install`, which can pick newer versions than the lock file.
- Actions are referenced by major tag (for example checkout v4), not by commit SHA.
