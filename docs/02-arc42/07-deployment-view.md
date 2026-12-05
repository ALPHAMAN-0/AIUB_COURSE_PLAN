# 7. Deployment view

The planner is built once in GitHub Actions and served as static files from GitHub Pages. The
diagram is in [C4 deployment view](../03-c4-model/05-deployment.md).

## Production deployment

```mermaid
flowchart TD
  dev["Developer pushes to main"] --> wf["Workflow deploy.yml in GitHub Actions"]
  wf --> build["Job build on ubuntu-latest with Node 20"]
  build --> install["npm ci, or npm install if that fails"]
  install --> bundle["npm run build writes dist"]
  bundle --> artifact["upload-pages-artifact from dist"]
  artifact --> deploy["Job deploy with actions deploy-pages"]
  deploy --> site["GitHub Pages site under the AIUB_COURSE_PLAN path"]
```

| Step | Detail | Source |
|------|--------|--------|
| Trigger | Push to `main`, or manual `workflow_dispatch`. | `.github/workflows/deploy.yml` |
| Permissions | `contents: read`, `pages: write`, `id-token: write`. | same |
| Concurrency | Group `pages`, with `cancel-in-progress: false`, so runs queue. | same |
| Build | Checkout (`actions/checkout@v4`), Node 20 with npm cache, install, then build. | same |
| Pages setup | `actions/configure-pages@v5` with `enablement: true`. | same |
| Artifact | The `dist` folder is uploaded with `actions/upload-pages-artifact@v3`. | same |
| Deploy | `actions/deploy-pages@v4` in the `github-pages` environment. | same |

The Pages source must be set to **GitHub Actions** in the repository settings, as `README.md`
explains.

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Production | `https://<username>.github.io/AIUB_COURSE_PLAN/` (GitHub Pages). | `README.md` |
| Local development | `npm run dev` serves `http://localhost:5173/AIUB_COURSE_PLAN/`. | `README.md`, `package.json` |
| Local preview | `npm run build`, then `npm run preview` serves `dist/`. | `package.json` |

There is no preview environment for pull requests and no staging site.

## Build and run

These commands are listed in `README.md` and `package.json`:

```bash
npm install
npm run dev        # Vite dev server
npm run build      # writes dist/
npm run preview    # serves dist/ locally
```

`npm run dev` runs `vite`, `npm run build` runs `vite build` and `npm run preview` runs `vite preview`.

## Build configuration

- `vite.config.js` sets `base` to `/AIUB_COURSE_PLAN/` and adds the React plugin.
- `.gitignore` excludes `node_modules`, `dist`, `dist-ssr`, `.vite`, `.DS_Store`, local env
  files (`.env.*.local`) and `.claude`.

## Configuration

Not applicable: the app code reads no environment variables. It reads `import.meta.env.BASE_URL`,
which is a Vite built-in, to build the logo path in `src/components/Header.jsx`. No `.env` file is
tracked in the repository.

## Runtime environment

- The app runs in any modern browser that supports localStorage and `window.print`.
- No server, database or container is needed. There is no Dockerfile or compose file in the
  repository.

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.js`, `package.json`, `README.md`,
`.gitignore`, `src/components/Header.jsx`
