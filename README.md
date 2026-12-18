# 3D cosmetics demo (Nilu)

Concept demo of an interactive cosmetics site: cut-out product photos float over a white stage, with Float, Shelf, Focus and Routine views and a receipt-style order slip.

- "Nilu" is a fictional brand name.
- Photos are placeholders and show third-party labels; replace them with the client's own photos in `img/` before showing it outside.
- Prices are shown as `[price]`; the "Preview with sample prices" toggle uses sample numbers, not real ones.

Run it: open `index.html` in a browser, or deploy the folder as a static site (for example on Vercel).

## Folders

- `public/` is the shop. This is the only folder that is deployed (see `vercel.json`).
- `admin/` is the admin page. It is NOT deployed, so visitors cannot reach it. Open `admin/admin.html` on your own computer (double-click it).
- `public/catalog.js` is the product list every visitor sees.

## Adding products

1. Open `admin/admin.html` on your computer. Add products with a photo (a plain light background is removed in the browser), edit names, types and prices, hide items.
2. In "Publish to every visitor", copy the code and replace the contents of `public/catalog.js` with it.
3. Commit and push. The deployed shop shows the new catalog.

Admin edits made on your computer are saved in that browser only; `catalog.js` is what the public sees. For a login-protected admin shared across devices, a backend (for example Supabase) is needed.

## Liza Herbs concept (`public/liza/`)

Bilingual (Amharic and English) concept site for Liza Herbs, using the client's product photos. Deployed at `/liza`. Prices are `[price]` unless "Preview with sample prices" is switched on; sample prices are not real. The Amharic copy should be reviewed by a native speaker before it is shown to the client.
