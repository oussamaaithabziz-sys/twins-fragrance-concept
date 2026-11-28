# TWINS — L'empreinte invisible

An independent fragrance storefront redesign by Oussama, episode 002 of the Basic → Premium series. The existing TWINS storefront inspired a luminous editorial experience in ivory, absinthe and chrome.

## Experience

- Original campaign art, expressive serif typography and a scroll-linked hero narrative.
- Six reference products with searchable names, category/budget filters, price sorting and visit-only favourites.
- Product dialogs, a working demonstration basket, quantity controls and demo completion.
- A three-step discovery flow that matches the selected category and price range.
- Responsive layouts, native keyboard-accessible dialogs, reduced-motion handling and locally bundled assets.

This is an **independent design concept**, not an official TWINS website, client commission or live commerce integration. The basket takes no payments and sends no orders. Product links explicitly lead to the original store for real shopping. The artistic TWINS bottle in the hero is a concept visual, not an advertised product SKU.

## Run

Node.js 20 or later. No dependencies, build step, API keys or backend required.

```sh
npm run dev
```

Open http://localhost:4175. Set `PORT` to change the port. Deploy the folder as a static website; `vercel.json` supplies security headers.

## Content and credits

Product names, 10 ml formats, price snapshots and product photographs were read from https://twinfragrance.shop/ on 2026-11-28. The curated snapshot and source links are in `products.json`; it is not live stock or pricing. Original product photography and brand names remain the property of their respective owners and are not licensed as original code. No affiliation or endorsement is claimed.

The hero artwork is an original AI-generated campaign concept created for this redesign. Bodoni Moda and Manrope are bundled with their SIL Open Font License files under `assets/`. Source code by Oussama; see `LICENSE` for the scope of the code license. Third-party visual assets and trademarks are excluded from that license.

## Validation

Both local baseline and premium passed browser checks at 390, 768 and 1440 px: filters, ascending prices, wishlist state, search-to-product flow, Escape to close dialogs, basket arithmetic, demo completion, preference finder results, mobile navigation and no horizontal overflow. Hero scroll states and reduced motion were checked. Real browser screenshots were visually inspected.
