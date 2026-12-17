# 3D cosmetics demo (Nilu)

Concept demo of an interactive cosmetics site: cut-out product photos float over a white stage, with Float, Shelf, Focus and Routine views and a receipt-style order slip.

- "Nilu" is a fictional brand name.
- Photos are placeholders and show third-party labels; replace them with the client's own photos in `img/` before showing it outside.
- Prices are shown as `[price]`; the "Preview with sample prices" toggle uses sample numbers, not real ones.

Run it: open `index.html` in a browser, or deploy the folder as a static site (for example on Vercel).

## Admin

Open `admin.html` directly (there is no public link; in the shop, tap the "nilu" wordmark 5 times quickly). Add a product with a photo (a plain light background is removed in the browser), edit names, types and prices, hide items. Changes are saved in that browser and show in the shop at once.

To show the catalog to every visitor: copy the code from the "Publish to every visitor" box, save it as `catalog.js` in this folder (replacing the empty one) and deploy. This is a static demo with no login or server, so the admin page is not access-controlled; a real shop needs a backend (for example Supabase) for shared, protected data.
