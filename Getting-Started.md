# Getting Started

## Prerequisites

- Node.js and npm. `package.json` has no `engines` field; the deploy workflow uses Node 22, the README says Node 16 or newer.
- Google Chrome installed, or `CHROME_PATH` pointing to a Chrome or Chromium binary, for `npm run build` (see [[FAQ]]).

## Clone and install

```bash
git clone https://github.com/dawidolko/Kebab-Project-React.git
cd Kebab-Project-React
npm ci        # or npm install
```

## Scripts

| Command | What it runs |
| --- | --- |
| `npm start` | `react-scripts start` with `NODE_OPTIONS=--openssl-legacy-provider`; dev server on http://localhost:3000 |
| `npm run build` | `react-scripts build`, then `node scripts/prerender.mjs` |
| `npm test` | `react-scripts test` (Jest in watch mode) |
| `npm run publish` | `gh-pages -d build` (pushes `build/` to the `gh-pages` branch) |
| `npm run eject` | Create React App eject (one-way) |

<img src="https://raw.githubusercontent.com/dawidolko/Kebab-Project-React/main/docs/readme/mobile.webp" alt="Kebab on a phone" width="300">

## Lint

There is no separate lint script. ESLint runs inside `react-scripts` with the `react-app` and `react-app/jest` configs from `package.json`.

## Build settings

The committed [.env](https://github.com/dawidolko/Kebab-Project-React/blob/main/.env) sets two Create React App build flags:

- `INLINE_RUNTIME_CHUNK` - set to false so the runtime chunk is a separate file instead of an inline script
- `GENERATE_SOURCEMAP` - set to false so no source maps are written to `build/`
