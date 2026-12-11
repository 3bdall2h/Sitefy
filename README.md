# Sitefy

A bilingual (English/Arabic) landing page for a small web studio focused on restaurants and cafés in Egypt.

## Project files

- `index.html` — page structure and content.
- `style.css` — layout, colors, responsive styles, and animations.
- `script.js` — language switching, demo menu, demo admin interactions, and contact-plan links.

## Run locally

1. Keep all files and folders in the same structure.
2. Open `index.html` in a modern browser.

No build step is required for this front-end preview. Google Fonts are loaded from the internet, so the page uses fallback fonts if offline.

## Publish

Upload the complete project folder (not just `index.html`) to a static website host. Keep the the `style.css` and `script.js` files in place.

## Important before accepting customers

The admin panel in this version is a front-end demonstration only. Its sample login (`admin` / `1234`) is visible in the JavaScript and is **not secure**. Product changes are held in browser memory and are not saved to a database, shared across devices, or protected by real user accounts. Do not present this demo as a production restaurant management system until it has been connected to a secure backend, database, and real authentication.

The pricing and service descriptions are editable marketing copy. Confirm that each advertised feature and price is something the business can actually deliver before publishing.

## Customization

- Change the bilingual text in the `T` object in `script.js`.
- Change the WhatsApp number, email, and Discord invite near the top/bottom of `script.js`.
- Update colors and typography in `style.css`.
