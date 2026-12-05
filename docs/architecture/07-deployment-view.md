# 7. Deployment view

## Local development

```bash
npm install
npm run dev        # Vite dev server, opens at http://localhost:5173/AIUB_COURSE_PLAN/
npm run build      # writes dist/
npm run preview    # serves dist/ locally
```

These commands are listed in `README.md` and `package.json`. `npm run dev` runs `vite`, `npm run build` runs `vite build`, and `npm run preview` runs `vite preview`.

## Production deployment

```mermaid
flowchart TD
  dev["Developer pushes to main"] --> wf["Workflow deploy.yml in GitHub Actions"]
  wf --> build["Job build on ubuntu-latest with Node 20"]
  build --> install["npm ci or npm install fallback"]
  install --> bundle["npm run build writes dist"]
  bundle --> artifact["upload-pages-artifact from dist"]
  artifact --> deploy["Job deploy with actions deploy-pages"]
  deploy --> site["GitHub Pages site under AIUB_COURSE_PLAN path"]
```

| Step | Detail | Source |
|------|--------|--------|
| Trigger | Push to `main`, or manual `workflow_dispatch`. | `.github/workflows/deploy.yml` |
| Permissions | `contents: read`, `pages: write`, `id-token: write`. | same |
| Concurrency | Group `pages`, with `cancel-in-progress: false`, so runs queue. | same |
| Build | Checkout, Node 20 with npm cache, install, then build. | same |
| Pages setup | Action configure-pages v5 with `enablement: true`. | same |
| Artifact | The dist folder is uploaded with action upload-pages-artifact v3. | same |
| Deploy | Action deploy-pages v4 in the `github-pages` environment. | same |

The Pages source must be set to **GitHub Actions** in the repository settings, as the README explains.

## Build configuration
- `vite.config.js` sets the base path to /AIUB_COURSE_PLAN/ and adds the React plugin.
- `.gitignore` excludes `node_modules`, `dist`, `dist-ssr`, `.vite`, `.DS_Store`, local env files and `.claude`.

## Environment variables
Not applicable: the app code reads no environment variables. It reads `import.meta.env.BASE_URL` (a Vite built-in) to build the logo path in `src/components/Header.jsx`. No `.env` file is part of the repository.

## Runtime environment
- The app runs in any modern browser that supports localStorage and `window.print`.
- No server, database or container is needed. There is no Dockerfile or compose file in the repository.
