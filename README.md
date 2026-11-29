# jakubsurowiec312-commits.github.io

The public storefront behind https://jakubsurowiec312-commits.github.io/ — one page listing every product (invoicing tool, printable planners, AI prompt packs) with prices, short pitches and direct checkout links.

Built as a single static `index.html`: no framework, no build step, no third-party scripts, no tracking. Fonts are the system stack, so the page loads instantly and works offline.

## Editing

- Product cards live in the `#products` section of `index.html`.
- Prices and links must match the Payhip product pages.
- The top promo bar is the first `.promo-bar` element.

Push to `main` and GitHub Pages republishes automatically.
