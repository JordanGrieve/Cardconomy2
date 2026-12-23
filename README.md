# Cardonomy

A clickable prototype of a UK trading card marketplace, where collectors buy, sell and trade
with each other and with their local game shops.

**Status:** prototype. The screens, navigation and saved state work, apart from some Digimon
listings (see below). The listings, prices, shops, payments and card scanning are made up.
There's no backend, and accounts aren't real.

## What you can try

- **Buy:** search and filter, open a listing with its price history, then add it to your cart
  or make an offer. There's a checkout and a watchlist. Auctions have a page but no
  listings yet.
- **Sell:** list one card with a step-by-step form, scan many cards in a batch, or sell to a
  local shop: scan the pile, check the results, send it, then accept the shop's offer in a
  message thread.
- **Trade:** match card for card, see how fair a trade looks, and agree where to meet.
- **Run a shop:** a storefront, a sales dashboard, an inbox for checking the collections people
  want to sell to the shop, and a sign-up flow for new shops.

Card pictures are real. They load from public card databases for Magic, Pokémon,
Yu-Gi-Oh! and One Piece, and fall back to a drawn placeholder if one can't be found. Digimon cards
currently show the placeholder, and opening nine of the Digimon listings crashes the desktop
site. The same nine can crash the mobile app too: one when you open it from search,
the others when you tap them in your cart.

## Run it

There's nothing to install. Serve the folder with any static server:

```bash
npx serve .
```

Then open one of the two versions:

| Page | What it is |
| --- | --- |
| `index.html` | The mobile app, in a phone frame |
| `Desktop.html` | The desktop site. Below about 760px wide it hands over to the mobile app |

On Linux, the mobile page's Desktop button only works in the built version, so open
`Desktop.html` directly.

You need to be online, because React and the card images load from the web. The first load is
slow because the JSX is compiled in the browser.

To compile it ahead of time into `dist/`, which is what `vercel.json` is set up to deploy:

```bash
npm install
npm run build
```

## How it's put together

React 18 with no framework and no bundler. Each `.jsx` file puts its components on `window`,
so the order of the script tags in `index.html` matters. State is kept in `localStorage`.

| Files | What they hold |
| --- | --- |
| `app.jsx`, `screen_*.jsx` | The mobile app and its screens |
| `desktop*.jsx` | The desktop site and its pages |
| `components.jsx` | Shared UI: card art, icons, navigation, theme colours |
| `data.jsx` | All the made-up listings, sets, shops and traders |
| `card_images.jsx` | Finds and caches the real card pictures |
| `build.js` | The build that compiles the JSX into `dist/` |

## More detail

- [HANDOVER.md](HANDOVER.md): the goals, the architecture and the conventions
- [docs/user-flows-and-features.md](docs/user-flows-and-features.md): every screen and how
  they connect
- [docs/tcg-market-research-uk-eu.md](docs/tcg-market-research-uk-eu.md): the market
  research, with sources

## Credits and licence

Card images, game names and logos belong to their owners. This project isn't connected to or
endorsed by any of them. There's no licence file, so the code isn't licensed for reuse.
