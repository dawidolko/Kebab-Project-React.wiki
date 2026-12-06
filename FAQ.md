# FAQ

### `npm run build` fails with a browser launch error.

The build ends with `node scripts/prerender.mjs`, which uses `playwright-core` and launches the installed Google Chrome (`channel: "chrome"`). Install Chrome or set `CHROME_PATH` to a Chrome or Chromium binary. `npm start` does not need a browser.

### The build fails with "has 0 h1 elements".

The prerender step checks that the rendered page has exactly one `<h1>` and exits with an error otherwise. Keep a single `<h1>` if you change the hero.

### Which Node version should I use?

There is no `engines` pin. The workflow builds on Node 22; the README says 16 or newer. The scripts set `--openssl-legacy-provider` because the webpack inside react-scripts needs it on Node 17 and later.

### Why does `npm test` fail?

`src/App.test.js` is the Create React App placeholder that looks for a "learn react" link, and this app renders no such text. Replace it with a real test.

### Why is my cart empty after a reload?

The cart is only in React state (`CartContext`). Nothing is saved to `localStorage`.

### The README mentions routing and a sliding cart sidebar. Where are they?

`App.js` wraps the page in a `BrowserRouter` but defines no routes; it is one page with anchor links (`#menu`, `#desserts`). The `Sidebar` component is the mobile navigation menu. The cart is a panel that opens from the cart button in the navbar.

### `.env` is in `.gitignore`, but it is committed.

Git keeps tracking a file once it has been committed, whatever `.gitignore` says. It only holds the two build flags `INLINE_RUNTIME_CHUNK` and `GENERATE_SOURCEMAP`. Do not put secrets there.

### Does `npm run publish` keep the custom domain?

The `CNAME` file sits at the repo root, not in `public/`, so it is not copied into `build/` and the `gh-pages` branch will not contain it. The live site is deployed by the Actions workflow instead (see [[Deployment]]).
