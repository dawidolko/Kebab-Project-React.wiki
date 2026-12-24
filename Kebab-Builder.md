# Kebab Builder

A kebab is a small object: bread, size and a list of parts.

```js
{ bread: 'wrap', size: 'large', parts: ['tomato', 'chicken', 'falafel', 'hummus'] }
```

The builder on the home page, the cart, the party calculator, the drawing files and the tests all work on this object. The rules are in [`src/lib/build.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/lib/build.js), the lists of parts in [`src/data/ingredients.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/data/ingredients.js).

## What can go in

| Choice | Values | Rule |
| --- | --- | --- |
| Bread | `flatbread`, `pita`, `wrap` | Exactly one |
| Filling | `lamb`, `chicken`, `falafel` | One or two. The last one stays, a third takes the place of the first |
| Vegetables | `lettuce`, `cabbage`, `cucumber`, `tomato`, `pickles`, `onion` | Any |
| Sauces | `garlic`, `spicy`, `hummus` | Any |
| Size | `small`, `regular`, `large` | Exactly one |

`cleanBuild()` turns anything into a kebab that follows these rules. It is used for a kebab read from an address and for a cart read from storage, so a damaged value never breaks the page.

## Price

Prices come only from [`src/data/menu.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/data/menu.js), in whole cents:

1. A filling costs what its dish costs: lamb $12.99, chicken $11.49, falafel $10.99.
2. Two fillings cost the middle of both.
3. Bread, vegetables and sauces are included.
4. The size takes its share: small 0.75, regular 1, large 1.5. The result is rounded to a cent.

| Kebab | Sum | Price |
| --- | --- | --- |
| Lamb, regular | 12.99 | $12.99 |
| Lamb, small | 12.99 × 0.75 | $9.74 |
| Chicken and falafel, regular | (11.49 + 10.99) / 2 | $11.24 |
| Chicken and falafel, large | (11.49 + 10.99) / 2 × 1.5 | $16.86 |

`priceSteps()` gives the same sum in parts for the text beside the total. A test checks that the steps always add up to the price.

## Address

```text
https://kebab.dawidolko.pl/?bread=wrap&size=large&in=tomato,chicken,falafel,hummus
```

`toQuery()` writes the address and `fromQuery()` reads it. The button "Copy a link" uses it, and so do the guides and the menu when they open the builder. Unknown parts are dropped, and an address without a filling gets lamb.

## Cart

- A kebab that equals the Classic Lamb Kebab or the Chicken Kebab Wrap goes to the cart as that dish. Otherwise the kebab itself is stored.
- The same kebab added twice is one line. One line holds up to 50.
- Prices are not saved with the cart. They are worked out from the menu each time.

## Drawing

Every kebab is SVG made of layers. [`layersOf()`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/kebab.js) puts them in order from the back of the bread to the front and gives each one two heights: one for the whole kebab and one for the kebab taken apart. The browser moves the layers between the two.

| File in `src/drawing` | What it holds |
| --- | --- |
| [`pen.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/pen.js) | Shapes, curves, gradients and the repeatable random source |
| [`breads.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/breads.js) | Back and front of the three breads, the printed paper, the shadow |
| [`fillings.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/fillings.js) | One function for each vegetable, filling and sauce |
| [`kebab.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/kebab.js) | Order and height of the layers, a finished picture as a string |
| [`dishes.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/drawing/dishes.js) | Falafel plate, desserts and the pictures of the guides |

The random source starts from a fixed seed, so the same kebab always looks the same. Only the builder draws live. Other pages load the files of `public/drawings`.

## Change a price

Edit `price` in `src/data/menu.js`. The builder, the cart and the calculator follow. Prices written in texts do not: look for the old amount in `src/content`, `public/llms.txt` and the tests.

## Add an ingredient

1. Add it to `vegetables` or `sauces` in `src/data/ingredients.js`.
2. Draw it in `src/drawing/fillings.js` as a function with the same name as its `id`.
3. Give it a place in `ORDER` and a height in `TALL` in `src/drawing/kebab.js`; a sauce also goes to `SAUCES`.
4. Add its small picture to `bits` in [`scripts/drawings.mjs`](https://github.com/dawidolko/Kebab-Project-React/blob/main/scripts/drawings.mjs) and run `npm run drawings`.
5. Run `npm run verify`.

A new filling also needs a `dish` in `mains`, because its price comes from the menu, and a place in `MAINS`.

## Add a dish

1. Add an entry to `src/data/menu.js`. It needs a `build`, which is drawn as a kebab and can be opened in the builder, or a `drawing`, the name of a picture in `src/drawing/dishes.js`, or both.
2. Add its title, description, sections, questions and related pages to [`src/content/dishes.js`](https://github.com/dawidolko/Kebab-Project-React/blob/main/src/content/dishes.js) under the same `slug`.
3. Run `npm run drawings`, then `OG_IMAGES=1 npm run build` for its share picture.
4. Run `npm run verify`.

The page, its address and its line in the sitemap follow from the entry.
