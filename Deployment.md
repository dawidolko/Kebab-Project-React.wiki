# Deployment

## GitHub Actions to GitHub Pages

[.github/workflows/deploy.yml](https://github.com/dawidolko/Kebab-Project-React/blob/main/.github/workflows/deploy.yml):

| Item | Value |
| --- | --- |
| Triggers | `push` to `main` or `master`, and `workflow_dispatch` |
| Runtime | `ubuntu-latest`, Node 22 with npm cache |
| Build job | `npm ci`, then `npm run build` with `NODE_OPTIONS=--openssl-legacy-provider` |
| Artifact | `build/` via `actions/upload-pages-artifact@v5` |
| Deploy job | `actions/deploy-pages@v5` to the `github-pages` environment |
| Concurrency | Group `pages`, in-progress runs are not cancelled |

The build runs `scripts/prerender.mjs`, which launches the Chrome already installed on the runner (no browser download).

## Manual alternative

`npm run publish` runs `gh-pages -d build` and pushes a local `build/` to the `gh-pages` branch.

## Domain

[CNAME](https://github.com/dawidolko/Kebab-Project-React/blob/main/CNAME) at the repo root holds `kebab.dawidolko.pl`, and `homepage` in `package.json` is the same URL. `scripts/routes.mjs` uses it as the origin for canonical URLs and the sitemap.

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `NODE_OPTIONS` | `package.json` scripts, workflow | `--openssl-legacy-provider` for the webpack in react-scripts on newer Node |
| `INLINE_RUNTIME_CHUNK` | `.env` | Keep the runtime chunk as a file, not an inline script |
| `GENERATE_SOURCEMAP` | `.env` | Skip source maps in the build |
| `CHROME_PATH` | `scripts/prerender.mjs` | Optional path to the browser used for prerendering |

No secrets are used. The workflow relies on the built-in `GITHUB_TOKEN` permissions (`pages: write`, `id-token: write`).
