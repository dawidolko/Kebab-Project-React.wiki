# Kebab House

![Kebab House: a picture of the project above a band with its logo, its name and kebab.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Kebab-Project-React/images/banner.jpg)

Kebab House is a demo restaurant page built with React 17 and styled-components: a kebab menu, a desserts menu and a cart panel with live totals. There is no backend; the cart lives in a React context in memory.

The production build is prerendered to static HTML and published to GitHub Pages.

**Live demo:** https://kebab.dawidolko.pl

## Features

- One-page layout: hero, kebab menu (`#menu`), featured section, desserts menu (`#desserts`), footer
- Menu driven by [src/components/Products/data.js](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/components/Products/data.js) (two lists of three items)
- Cart button in the navbar with an item count badge; the cart panel opens on every "add", lists items with +, - and remove buttons, shows the total and has "Clear cart"
- Cart panel closes on Escape (focus returns to the cart button) or on a click outside
- Mobile sidebar navigation, skip link to `#main-content`
- Service worker with an offline fallback and an "Install app" button (`public/sw.js`, `public/pwa.js`)
- Accessibility panel (text size, contrast, font, motion)

![Kebab on a desktop screen](https://raw.githubusercontent.com/dawidolko/Kebab-Project-React/main/docs/readme/desktop.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/Kebab-Project-React/blob/main/package.json):

- React 17, react-dom 17, react-scripts 5.0.1 (Create React App)
- styled-components 5, react-icons 3, react-router-dom 5
- gh-pages 6, cross-env 7, playwright-core (prerender step)
- Testing Library (jest-dom, react, user-event) via `react-scripts test`

Fonts: Kanit under the SIL Open Font License, see [CREDITS.md](https://github.com/dawidolko/Kebab-Project-React/blob/main/CREDITS.md). Code licence: MIT ([LICENSE](https://github.com/dawidolko/Kebab-Project-React/blob/main/LICENSE)).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
