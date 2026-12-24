# Kebab House

Kebab House is a demonstration restaurant website built with React 17. Its first screen is a kebab that the visitor puts together: choose the bread, one or two fillings, vegetables, sauces and the size, and every layer lands on the drawing while the price is worked out from the menu.

The restaurant does not exist. There is no backend, nothing is sent and nothing is paid, and the pages say so. How the price and the drawing work is described in [[Kebab Builder|Kebab-Builder]].

**Live site:** https://kebab.dawidolko.pl

**Version described here:** 2.0.0, see the [changelog](https://github.com/dawidolko/Kebab-Project-React/blob/main/CHANGELOG.md).

## Features

- Kebab builder with three breads, three fillings, six vegetables, three sauces and three sizes; a kebab can be taken apart with a name at every layer
- A price made only from the prices on the menu, with the steps of the sum written next to the total
- A kebab as an address: it can be sent as a link, opened from a guide or saved as a picture
- Cart in a drawer over any page, kept in `localStorage`, and an order page that ends in a receipt to copy or print
- Party calculator: kebabs for up to 60 guests, the cost and a shopping list for cooking at home
- A menu with a page for each of the six dishes, and four guides about bread, sauces, meat and leftovers
- Every kebab and dish is SVG drawn by the code in [`src/drawing`](https://github.com/dawidolko/Kebab-Project-React/tree/main/src/drawing); there are no photographs
- Light and dark theme, an accessibility panel, web app manifest and service worker

The menu has no allergen data, so the site shows none.

## Tech stack

From [`package.json`](https://github.com/dawidolko/Kebab-Project-React/blob/main/package.json):

| Area | Packages |
| --- | --- |
| In the browser | React 17 (`react`, `react-dom`), `react-router-dom` 5 |
| Build | `react-scripts` 5.0.1 (Create React App), `cross-env` |
| Finished HTML and pictures, in development only | `playwright-core` |
| Checks | ESLint with the `react-app` rules, Jest and Testing Library through `react-scripts` |
| Styles and icons | Plain CSS with variables in `src/styles`, own icons in `src/components/ui/Icon.js` |
| Hosting | GitHub Actions and GitHub Pages |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Kebab Builder|Kebab-Builder]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: [MIT](https://github.com/dawidolko/Kebab-Project-React/blob/main/LICENSE). The Kanit font keeps its own licence, see [CREDITS.md](https://github.com/dawidolko/Kebab-Project-React/blob/main/CREDITS.md).
