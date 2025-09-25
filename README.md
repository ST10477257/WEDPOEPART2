Kota Corner - Local site edits

This README documents the edits made to the Kota Corner static site and how to test them locally.

Summary of changes

1. Header and Branding
- Added a brand logo to the top-left of the home header:
  - File: `index.html`
  - Inserted `<img src="images/LOGO.png" id="site-logo" loading="lazy">` inside the `.brand` block.
  - CSS: `style.css` updated with `.brand` and `.brand-logo img#site-logo` rules to size and align the logo.

2. Contact page map image
- Added map image to contact page:
  - File: `contact.html`
  - Inserted a `<picture>` element using `images/OIP.Webp.png` with lazy-loading and caption.

3. Menu sorting
- Implemented client-side sorting of menu items by price.
  - File: `js/app.js`
  - Sorting runs on DOMContentLoaded. Items in `#menu-grid` are reordered by price.
  - Default sort order currently set to ascending (lowest price first).

4. Add-to-cart / Ordering behavior
- Implemented an in-memory cart to simulate ordering online:
  - File: `js/app.js`
  - Clicking `.add-to-cart` adds item to cart, updates `.cart-count` across pages, and opens the cart modal.
  - Cart rendering includes quantity +/- controls, Remove buttons, and a Checkout stub (alerts total and clears cart).
  - Works across pages that include cart modal variants (`#cart-modal`, `#cart-modal-2`).
  - Cart is in-memory only (not persisted); localStorage persistence can be added.

5. Images and placeholders
- Added several SVG placeholders for product images (kept in `images/` where present).
- Existing user-supplied photos are used via `<picture>` fallbacks where present (e.g., `Pork-Rib-Kota-7.jpeg`, `kotaburrito-scaled-1.jpg`, etc.).

6. Contact and accessibility improvements
- Standardized header and nav across pages (index, menu, about, contact, specials, enquiry).
- Promo banners added to pages.
- Accessibility: cart modal uses `aria-hidden`, add-to-cart and controls are keyboard accessible and focusable.

How to test locally

1. Open `index.html` in your browser (double-click in File Explorer or use "Open File" in your browser).
2. Verify the logo appears at the top-left. If you replaced `images/LOGO.png` with a transparent version, it will show without a background.
3. Go to the Menu page (`menu.html`) and check that items are ordered by price (ascending). The client-side sorting runs on load.
4. Click "Add to cart" on any product card. The cart count should update and the cart modal should appear with the item. Use + and - to adjust quantity and Remove to delete.
5. On the Contact page (`contact.html`) verify the map image is present and responsive.

Image background removal (optional)

If you want to create a transparent version of `images/LOGO.png`, use ImageMagick locally. Example PowerShell commands:

magick convert images/LOGO.png -fuzz 10% -transparent white images/LOGO-transparent.png
magick convert images/LOGO.png -alpha set -background none -fuzz 10% -trim +repage images/LOGO-transparent.png

Alternatives: use Windows Paint 3D (Magic Select) or online tools like remove.bg or Photopea.

Next recommended steps

- Normalize `data-price` attributes in `menu.html` so parsed prices exactly match the displayed prices.
- Add localStorage persistence for the cart.
- Add responsive `srcset` / WebP variants for images for better performance.
- Improve modal focus management (trap focus inside modal while open).

If you want any of the next steps implemented, tell me which one and I'll proceed.

Screenshots (responsiveness)

- Three screenshots were added to demonstrate responsive layouts across devices:
  - `screenshot/Desktop.png` — Desktop layout
  - `screenshot/Tablet.png`  — Tablet layout
  - `screenshot/Mobile.png`  — Mobile layout

These images show the site at representative viewport sizes to confirm the responsive CSS.
