# TWINS — La galerie des sillages

An independent fragrance storefront concept by Oussama, episode 002 of the Basic → Premium series.

[Live experience](https://twins-fragrance-by-oussama.vercel.app)

## Experience

Choose one of seven TWINS collections in an interactive 3D gallery before discovering its perfumes. Drag the scene, select a bottle, or use the labelled category controls. Each collection opens a dark gallery of illuminated display niches, with product details, scoped search, price sorting, favourites and a demonstration basket.

The catalogue contains 241 unique products and their actual collection memberships, sourced from the public TWINS shop on 2026-11-29. Products can appear in multiple collections. Prices and availability are snapshots, not a live commerce integration. Product links lead to the original store. No payments or orders are submitted.

The seven 3D bottles are original geometric collection illustrations, not accurate models of the products for sale. Actual products retain the original shop photographs; the sold format is shown separately.

## Run

Node.js 20 or later; no install, build step, API key or backend required. Run npm run dev, then open http://localhost:4175. Set PORT to change the port. Run npm run check for syntax verification. Deploy this directory as a static website. Three.js r170 is bundled locally; vercel.json provides security headers.

## Accessibility and performance

Category selection also works with standard keyboard-accessible buttons. Reduced motion skips the 3D interpolation; a CSS fallback keeps navigation available without WebGL. The scene renders on demand and pauses while browsing products. Product images are paginated and lazy loaded. Native dialogs support Escape and focus containment.

## Content and credits

Category names, product titles, formats, prices and photographs were obtained from [TWINS](https://twinfragrance.shop/). Snapshot provenance is recorded in categories.json and products.json. Third-party photography and trademarks retain their original ownership and are excluded from the source-code license. No affiliation or endorsement is claimed.

Three.js carries its MIT license in vendor/THREE-LICENSE.txt. Bodoni Moda and Manrope include their SIL Open Font Licenses under assets/. The retained earlier campaign image is an original generated concept illustration. Source code by Oussama; see LICENSE.

## Validation

Browser checks cover all seven category memberships, category-first navigation, search, sorting, favourites, pagination, product details, basket arithmetic, mobile layouts at 390/768 px, desktop at 1440 px, reduced motion, browser Back and WebGL fallback. Screenshots were visually reviewed. This remains a portfolio demonstration, not a production checkout.
