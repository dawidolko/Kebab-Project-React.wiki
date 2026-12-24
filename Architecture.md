# Architecture

## Folder structure

```text
Kebab-Project-React/
├── public/            # index.html, 404.html, manifest, sw.js, pwa.js, fonts, a11y/, support/
├── scripts/
│   ├── routes.mjs     # route table, titles, descriptions, JSON-LD for prerendering
│   └── prerender.mjs  # renders the built app in headless Chrome and writes static HTML
└── src/
    ├── App.js         # page layout, skip link, CartProvider
    ├── GlobalStyle.js # global styled-components reset
    ├── context/
    │   └── CartContext.js
    └── components/
        ├── Hero/      # header area, holds Navbar and the mobile Sidebar
        ├── Navbar/    # navigation and the Cart button
        ├── Cart/      # cart button, count badge and cart panel
        ├── Sidebar/   # mobile navigation menu
        ├── Products/  # menu grid and data.js
        ├── Feature/   # featured section
        ├── Footer/
        └── Support/   # sponsor links in the navigation
```

Source on GitHub: [src/](https://github.com/dawidolko/Kebab-Project-React/tree/main/src), [scripts/](https://github.com/dawidolko/Kebab-Project-React/tree/main/scripts).

## Cart state

[CartContext.js](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/context/CartContext.js) holds `{ items, isOpen }` in a `useReducer` with the actions `add`, `remove`, `decrement`, `clear`, `open` and `close`. Items are keyed by product name. Prices are stored as strings like `$12.99` and parsed to numbers for the total. The `useCart()` hook exposes items, count, total and the action callbacks.

- `Products` calls `addItem` (which also opens the panel).
- `Cart` reads items, count and total and calls the other actions.

Nothing is written to `localStorage`, so the cart resets on reload.

## Build and prerender

```mermaid
flowchart LR
  A[react-scripts build] --> B[build/index.html shell]
  B --> C[prerender.mjs<br/>local HTTP server]
  C --> D[headless Chrome<br/>playwright-core]
  D --> E[build/index.html with rendered markup,<br/>head tags and inline CSS]
  E --> F[build/sitemap.xml]
```

`scripts/routes.mjs` lists one route (`/`). The prerender step fails the build if a page does not render exactly one `<h1>`.
