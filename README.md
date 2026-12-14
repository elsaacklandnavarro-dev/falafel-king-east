# Falafel King East

A fast, mobile-first, single-page website for **Falafel King East** — authentic Middle Eastern street food in Broomhill, Sheffield.

- **Address:** 140 Whitham Rd, Broomhill, Sheffield S10 2SR
- **Phone:** [0121 824 7217](tel:01218247217)
- **Hours:** Monday–Saturday 10:00 AM – 8:00 PM · Sunday 10:00 AM – 7:00 PM
- **Google rating:** 4.8 stars across 128+ Google reviews

No build step, no framework, no dependencies to install. Just three files:

| File | Purpose |
| --- | --- |
| `index.html` | Page structure, content, menu tabs and open-now logic |
| `styles.css` | All styling (mobile-first, responsive) |
| `README.md` | This file |

All paths are relative (`styles.css`, `#menu`, …), so the site works at the root of a GitHub Pages domain, in a project sub-path (`username.github.io/repo-name/`), and opened locally.

## Deploy free with GitHub Pages

1. Create a new **public** repository on GitHub (for example `falafel-king-east`).
2. Upload `index.html` and `styles.css` to the root of the repository's `main` branch (drag-and-drop on github.com works, or `git push`).
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait a minute or two. GitHub shows the live URL at the top of the Pages settings, e.g. `https://<username>.github.io/falafel-king-east/`.

Every later push to `main` redeploys automatically.

### Using git from your computer

```bash
git init
git add index.html styles.css README.md
git commit -m "Falafel King East website — Phase 1"
git branch -M main
git remote add origin https://github.com/<username>/falafel-king-east.git
git push -u origin main
```

Then complete steps 3–5 above.

### Custom domain (optional, later)

In **Settings → Pages → Custom domain**, enter the domain and follow GitHub's DNS instructions, then enable **Enforce HTTPS** once the certificate is issued.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. (Opening `index.html` directly in a browser also works.)

## Phase 2: adding the real menu

Menu items in `index.html` are placeholders. Each one is marked with an HTML comment:

```html
<!-- MENU_ITEM_SLOT -->
<article class="menu-item">
  <div class="menu-item-top"><h4>Classic Falafel Wrap</h4><span class="price">£—</span></div>
  <p>Crispy falafel with fresh salad and sauce, wrapped to order.</p>
</article>
```

To publish the exact menu:

1. Replace each item's name and description with the verified Google Maps menu wording.
2. Replace each `£—` placeholder with the exact price (for example `£7.50`).
3. Add or remove `<article class="menu-item">` blocks as needed — the grid reflows automatically.
4. Update or remove the "Prices shown as £— are placeholders" note under the menu.
5. Remove the **Demo Preview** badge in the footer when the site goes live for real.

Only publish prices and items that have been verified with the business. Do not invent prices or reviews.

## Notes

- The "Open now / Closed" status is calculated in the visitor's browser using `Europe/London` time and the hours above, so it stays correct for visitors in other time zones.
- The map is a lazy-loaded Google Maps embed centred on 140 Whitham Rd, Sheffield S10 2SR.
- The only external requests are Google Fonts (Plus Jakarta Sans) and the Google Maps embed.
