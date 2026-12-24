# Getting Started

## Prerequisites

- Node.js 22.18 or newer (`engines` in `package.json`); the workflow uses Node.js 24
- npm
- Google Chrome, or `CHROME_PATH` with the path to a Chrome or Chromium binary, for `npm run build`

`npm start`, `npm run lint` and `npm test` need no browser.

## Clone and install

```bash
git clone https://github.com/dawidolko/Kebab-Project-React.git
cd Kebab-Project-React
npm install
```

## Run

```bash
npm start        # development server on http://localhost:3000
```

## Build

```bash
npm run build    # react-scripts build, then scripts/prerender.mjs
```

Output goes to `build/`. The second step opens every page in a headless Chrome and stores it as finished HTML. The repository has no command that serves `build/`; any static server that opens `index.html` in a folder will do.

## Checks

| Command | What it does |
| --- | --- |
| `npm run lint` | ESLint for `src`, `scripts` and `tests`; a warning fails it too |
| `npm test` | Unit tests of the price, cart, party and drawing rules, and of the application |
| `npm run check:build` | Reads the pages in `build/`: titles, descriptions, headings, links, structured data, sitemap, share pictures, and whether the drawing files are up to date |
| `npm run verify` | Lint, tests, build and the check of the built pages, in this order |

Run `npm run verify` before a pull request. The workflow runs the same four steps.

## Pictures

| Command | What it writes |
| --- | --- |
| `npm run drawings` | The SVG files of dishes, guides and ingredients in `public/drawings` |
| `OG_IMAGES=1 npm run build` | A normal build, and the share pictures in `public/og` again |
| `npm run pictures` | The pictures of the README in `docs/readme` and `docs/screenshots` |

`npm run pictures` reads a served build from `http://localhost:8161` and needs `CHROME_PATH`, `cwebp` and `img2webp`. Another address can be given after two dashes: `npm run pictures -- http://localhost:3000`.

These files are committed. When a drawing changes, run `npm run drawings`, or `npm run check:build` fails.

## Change the menu or an ingredient

See [[Kebab Builder|Kebab-Builder]].
