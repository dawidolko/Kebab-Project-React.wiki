# FAQ

### Can I order a kebab?
No. The restaurant is invented. The order ends as a receipt on the screen, nothing is sent and nothing is paid.

### Where does the price come from?
From the three kebabs on the menu. The rule and examples are in [[Kebab Builder|Kebab-Builder]].

### Why are there no allergens?
The menu data has none, and guessing them could hurt somebody. The site says so.

### `npm run build` fails with a browser error.
The build ends with `scripts/prerender.mjs`, which opens the pages in a headless Chrome. Install Google Chrome or set `CHROME_PATH` to a Chrome or Chromium binary. `npm start` does not need a browser.

### The build says that a page "has 0 h1 elements".
Every page must have exactly one `<h1>`. Check the page named in the message.

### `npm run check:build` says that a drawing is out of date.
The code in `src/drawing` changed and the files in `public/drawings` did not. Run `npm run drawings` and build again.

### `npm run check:build` says "no share picture".
Every page in `src/routes.js` needs a picture in `public/og`. Run `OG_IMAGES=1 npm run build`.

### Which Node version?
22.18 or newer, as `engines` in `package.json` says. The workflow uses Node.js 24.

### Is my cart kept after a reload?
Yes, since version 2.0.0. It stays in the `localStorage` of the browser. A damaged line or a dish that left the menu is dropped when the cart is read.

### Where did the photographs go?
They were removed in version 2.0.0. Some showed another dish than the one they stood for, and one had the watermark of a picture bank. Everything is drawn by the code now.

### What happened to `npm run publish`?
It was removed together with `gh-pages`. The workflow publishes the site, see [[Deployment]].

### Does the site use styled-components?
Not since version 2.0.0. The styles are plain CSS in `src/styles`, with variables for both themes.

### Can the site be read without JavaScript?
The menu and the guides can, because they arrive as finished HTML. The builder and the cart need scripts.

### Which languages are available?
Only English.
