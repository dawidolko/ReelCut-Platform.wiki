# Deployment

ReelCut is hosted on GitHub Pages at https://reelcut.dawidolko.pl (custom domain from `CNAME`, also present as `public/CNAME`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/ReelCut-Platform/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main`
- `workflow_dispatch` (manual run)

There is no scheduled run; the site has no data to refresh.

**Job `build`** (ubuntu-latest, Node 20 with npm cache)

1. `npm ci`
2. `npm run typecheck`
3. `npm run build` (static export into `out/`)
4. Checks that `out/index.html` exists and contains the `main-content` landmark.
5. Copies `CNAME` into `out/`, adds `.nojekyll` and force-pushes `out/` to the `gh-pages` branch.
6. Uploads `out/` as a Pages artifact.

**Job `deploy`** publishes the artifact with `actions/deploy-pages@v4`. It is marked `continue-on-error`, so the run stays green when the repository's Pages source is set to the `gh-pages` branch instead of GitHub Actions. Either Pages setting works.

Concurrency group: `pages-reelcut` (runs are queued, not cancelled).

## Environment variables and secrets

- No environment variables are read by the app.
- `secrets.GITHUB_TOKEN` (provided by GitHub) is used to push the `gh-pages` branch.

## Headers

GitHub Pages cannot set response headers, so the Content Security Policy is delivered as a meta tag from `src/app/csp.ts`.
