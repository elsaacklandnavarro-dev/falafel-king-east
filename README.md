# Falafel King East

A fast, mobile-first, single-page website for **Falafel King East** — Middle Eastern street food in Broomhill, Sheffield.

- **Preview:** https://elsaacklandnavarro-dev.github.io/falafel-king-east/
- **Address:** 140 Whitham Rd, Broomhill, Sheffield S10 2SR
- **Phone shown:** 0121 824 7217 — see “Confirm before launch” below
- **Hours shown:** Monday–Saturday 10am–8pm · Sunday 10am–7pm
- **Google rating shown:** 4.8 stars across 128+ reviews
- **Food hygiene:** 5 — Very Good, Sheffield City Council, July 2025

No build step, no framework and no dependencies. GitHub Pages serves `main` from the repository root, so every push to `main` updates the preview.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, content, menu tabs, open-now logic and click-to-load map |
| `styles.css` | All styling (mobile-first, responsive) |
| `README.md` | This file |
| `.nojekyll` | Serves files as-is without Jekyll processing |
| `images/` | Food/shop photos (SVG-wrapped JPEGs, see below) |
| `404.html` | Not-found page (paths assume the `/falafel-king-east/` Pages sub-path — update if a custom domain is added) |
| `robots.txt` | Blocks indexing while this is a preview — remove at launch, with the `noindex` meta tag |
| `site.webmanifest` / `icon.svg` | Web app manifest and favicon |

## Version 2 changes

- Removed customer-facing “Demo Preview” and “Social Proof” wording.
- Added popular falafel, halloumi, chicken and mixed wraps without inventing in-store prices.
- Added vegetarian options and clearer allergen/halal prompts.
- Added the verified 5-star food hygiene rating and Instagram link.
- Changed opening hours to UK format (`10am–8pm`).
- Made the price table fit small phones without horizontal scrolling.
- Replaced the always-loaded Google Map with a click-to-load map for speed and privacy.
- Removed the external Google Font; the page now uses fast system fonts.
- Improved menu-tab keyboard support and local-business schema.

## Version 3 changes

- Added a premium hero photo using the existing real-food gallery asset, with preload and high fetch priority.
- Added a three-step ordering strip and a clear vegetarian / halal / allergen guidance note without inventing business facts.
- Added a “Before you order” FAQ covering vegetarian options, halal/allergens, ordering and hours.
- Improved social sharing metadata, image decoding, card hover states and reduced-motion handling.
- Kept `noindex, nofollow` and all launch-confirmation items below.

## Confirm before launch

Do not remove the `noindex, nofollow` robots meta tag (or `robots.txt`) until the business approves the site; remove both at launch.

Confirm these directly with the owner:

1. **Phone number.** Public listings consistently show **0121 824 7217**, even though Sheffield numbers usually start 0114. The 0114 number found for this address belonged to the previous business there, so it was not used. Ask the owner to confirm the correct order number.
2. **Full menu and prices.** Lamb board prices came from Elsa’s Oct 2026 menu-board photos. Falafel/chicken/halloumi items are listed without prices because delivery-platform prices may differ from in-store prices.
3. **Meal deal.** Confirm what “make it a meal for +£3.50” includes.
4. **Hours, halal status, allergens and delivery/collection** options.
5. **Photos.** The gallery uses the shop’s own photos from its Google/Instagram/Facebook listings. Confirm the owner is happy for them to be used before launch; no stock or AI food photos are used.
6. **Reviews.** Add named review quotes only from real, attributable reviews.
7. **Social-share image.** Done locally on `preview/overnight-2`: `og:image`/`twitter:image` now point at a plain `images/og-image.jpg` (900×526, extracted from the salad-counter photo), so apps like WhatsApp should show the photo in link previews once this branch is merged.

## Branching workflow

- `main` is production (GitHub Pages deploys from it). Please do not push experimental or unreviewed changes directly to `main`.
- Do new work on a branch named `preview/<feature-name>`, push that branch, and open a Pull Request against `main` for review.
- GitHub Pages does not generate a live preview URL for Pull Requests by itself; preview locally with the command below.
- Photos in `images/` are SVG files with the JPEG embedded (the tooling used to add them could only push text files). They render as normal images; replacing them with plain `.jpg` files later is a drop-in change.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
