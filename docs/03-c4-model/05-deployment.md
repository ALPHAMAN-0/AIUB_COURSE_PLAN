# C4 Deployment view, AIUB Course Planner

This supplementary diagram shows where the Planner Web App is built and where it runs. The
evidence is the deploy workflow in the repository. It is for developers and operators.

```mermaid
flowchart TB
    dev(["<b>Maintainer</b><br/>[Person]<br/>Pushes to main"])
    subgraph gh ["GitHub [Deployment node: hosted platform]"]
        subgraph runner ["Build job [Deployment node: ubuntu-latest runner]"]
            buildI["<b>Planner Web App build</b><br/>[Container: npm run build with Node 20]<br/>Writes dist"]
        end
        subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
            siteI["<b>Planner Web App</b><br/>[Container: static files under /AIUB_COURSE_PLAN/]"]
        end
    end
    viewer(["<b>Student</b><br/>[Person]<br/>Opens the site in a browser"])

    dev -->|"Pushes to main<br/>[Git]"| buildI
    buildI -->|"Uploads dist, then deploys<br/>[GitHub Pages artifact]"| siteI
    viewer -->|"Loads the site<br/>[HTTPS]"| siteI

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class dev,viewer c4person
    class buildI,siteI c4container
    style gh fill:none,stroke:#444444
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
```

Notes:

- The workflow runs on push to `main` and on manual dispatch. It installs with `npm ci`, falls
  back to `npm install` if that fails, and then runs `npm run build`.
- Pages must be set to **GitHub Actions** as the source (see `README.md`).
- Local runs use `npm run dev` on `http://localhost:5173/AIUB_COURSE_PLAN/`, which is not a
  deployment.

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.js`, `README.md`, `.gitignore`
