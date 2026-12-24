# Deployment

The site is deployed to GitHub Pages at **https://kebab.dawidolko.pl**.

## Workflow: `deploy.yml` (Deploy to GitHub Pages)

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/Kebab-Project-React/blob/main/.github/workflows/deploy.yml)

- **Triggers:** push to `main` or `master`, `workflow_dispatch`
- **Node:** 24, with the npm cache
- **Job `build`:** `npm ci`, `npm run lint`, `npm test`, `npm run build`, `npm run check:build`, then upload of `build` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5` to the `github-pages` environment
- **Concurrency:** group `pages`; a running deployment is not cancelled

When a check fails, nothing is uploaded and the site stays as it was. Pull requests do not start the workflow, so run `npm run verify` before opening one.

The build needs a Chrome for the prerender step. It uses the one already installed on the runner and downloads none.

The repository's Pages source must be set to **GitHub Actions** (Settings > Pages > Source).

## Domain

The address is written in three places:

- [`CNAME`](https://github.com/dawidolko/Kebab-Project-React/blob/main/CNAME) in the root of the repository. It is not copied into `build/`, so the custom domain has to be set in Settings > Pages.
- `homepage` in `package.json`
- `origin` in [`src/routes.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/routes.js), used for canonical addresses, share pictures and the sitemap

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `CHROME_PATH` | `scripts/prerender.mjs`, `scripts/readme-pictures.mjs` | Path to the browser. The build can do without it when Chrome is installed |
| `OG_IMAGES` | `scripts/prerender.mjs` | When set, the build draws the share pictures again |
| `NODE_OPTIONS` | Scripts in `package.json` | `--openssl-legacy-provider`, set by the scripts themselves |

The workflow sets none of them and uses no secrets.

## After a release

The service worker fetches pages from the network first, so a new version appears without clearing the cache. To drop all old caches, raise `VERSION` in [`public/sw.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/public/sw.js).

When the content changes, change the date `updated` in `src/routes.js`. The sitemap takes it from there.
