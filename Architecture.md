# Architecture

A React application whose pages are written as finished HTML after the build. React then takes over that markup in the browser. The data, the rules, the texts and the drawings are plain JavaScript files that the application and the Node.js scripts share.

## Folder structure

```text
public/              drawings/, og/ (share pictures), fonts/, a11y/, support/, icons,
                     index.html, theme.js, manifest.json, sw.js, pwa.js, robots.txt, llms.txt
scripts/
  drawings.mjs         writes public/drawings
  prerender.mjs        writes every page as HTML, 404.html and sitemap.xml
  share.css            look of the share pictures
  readme-pictures.mjs  takes the pictures of the README
src/
  index.js           start in the browser
  App.js             header, page, footer, cart drawer
  routes.js          every address with its title, description and structured data
  data/              menu.js, ingredients.js
  lib/               rules without a page: price, cart, party, storage
  content/           texts of dishes and guides
  drawing/           the SVG engine
  context/           CartContext.js
  components/        builder, layout, menu, Support; controls are in components/ui
  pages/             one component for each kind of page
  styles/            plain CSS with variables for both themes
tests/
  build-check.mjs    reads the built pages and fails when one breaks a rule
```

Unit tests stand beside the files they test, for example `src/lib/build.test.js`.

## Main modules

| File | What it does |
| --- | --- |
| [`src/data/menu.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/data/menu.js) | Six dishes with prices in cents, the only prices of the site |
| [`src/lib/build.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/lib/build.js) | What may go in a kebab, its price, name and address |
| [`src/lib/cart.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/lib/cart.js) | Lines, quantities, reading a saved cart, the order as text |
| [`src/lib/party.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/lib/party.js) | Splits guests between fillings, counts the cost and the raw meat |
| [`src/drawing/kebab.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/kebab.js) | Order and height of the layers, whole and taken apart |
| [`src/routes.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/routes.js) | The table read by the application, the prerender step and the checks |

The first two and the drawing are explained in [[Kebab Builder|Kebab-Builder]].

These files are also loaded by Node.js, so their imports carry the `.js` extension and nothing in them touches `window` while loading.

## Build flow

```mermaid
flowchart LR
  D[src/data, src/lib<br>src/content, src/drawing] --> A[src/pages<br>src/components]
  D -->|npm run drawings| F[public/drawings<br>SVG files]
  A -->|react-scripts build| B[build/<br>empty page, scripts, styles]
  F --> B
  R[src/routes.js] --> P[scripts/prerender.mjs<br>headless Chrome]
  B --> P
  P --> O[build/<br>HTML of every page,<br>404.html, sitemap.xml]
  O --> C[tests/build-check.mjs]
  O --> G[GitHub Pages]
```

The prerender step fails the build when a page does not have exactly one `<h1>`.

## Addresses

| Address | Page |
| --- | --- |
| `/` | Kebab builder |
| `/menu/`, `/menu/<dish>/` | Menu and dishes |
| `/party-calculator/` | Party calculator |
| `/guides/`, `/guides/<guide>/` | Guides |
| `/about/` | About the demonstration |
| `/checkout/` | Order and receipt, marked `noindex` and left out of the sitemap |

## In the browser

- Every page has its own chunk of script and styles, listed in [`src/lib/pages.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/lib/pages.js). The guides do not download the builder.
- The cart is a reducer in [`CartContext.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/context/CartContext.js), saved in `localStorage` as `kebab-cart-v1` and kept the same in all open tabs. The theme is saved as `kebab-theme`.
- `public/theme.js` sets the light or dark theme before the first paint.
- A Content-Security-Policy in every page allows scripts, fonts and requests from the site itself only.
- The service worker fetches pages from the network first and uses its cache when there is no connection.
