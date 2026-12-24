# Deployment

The site is a static export on GitHub Pages at https://reelcut.dawidolko.pl. The address comes from `CNAME`.

[`deploy.yml`](https://github.com/dawidolko/ReelCut-Platform/blob/main/.github/workflows/deploy.yml) runs on every push to `main` and by hand. It checks types, runs the unit tests, builds the export and makes sure that the home page, the editor and the sitemap are in it. Then it publishes `out/`: to the `gh-pages` branch and as a Pages artifact, so the site comes up with either setting of the repository.

## Another host

Run `npm ci && npm run build` and serve `out/` as static files over HTTPS. No environment variables or secrets are needed.
