# Rules — Mentone Educational

Behavioral do's and don'ts for working in this repo. These are constraints on how Claude Code (and any contributor) should act. For the visual specs these rules reference, see [[DESIGN_SYSTEM]]. For architectural context, see [[CONTEXT]].

---

## Documentation Location

All project `.md` files live in `Mentone Vault/`. When starting a new session, read from `Mentone Vault/CLAUDE.md`. Do not look in `md/` — that folder no longer exists.

---

## CSS — Adding a New Page

When creating a new HTML page:
- Link all four core CSS files with the correct relative path.
- Pages in subdirectories (`discovery/`, `info/`, `account/`, `purchase/`, `error/`) use `../css/`.
- Root-level pages (`index.html`, `interstitial.html`) use `css/` (no prefix).
- **Never use `../../css/`** — all pages sit at most one level deep from `Website/`.

See [[CONTEXT#CSS Architecture]] for the purpose of each CSS file.

---

## Shared Header & Footer

> **Never add header or footer HTML directly to individual page files.**

- All header/footer **HTML structure** lives exclusively in `js/shared.js`. Edit there only — changes propagate to every page automatically.
- All header/footer **CSS styling** lives exclusively in `css/layout.css`.
- **Never hardcode flat filenames** (e.g. `cart.html`) in `shared.js`. Always use `${base}purchase/cart.html` style paths so links resolve correctly from every page location.
- **Never use `../../`** in any page's `<link>` or `<script>` tags — one level deep is the maximum.

### Adding a new subdirectory

If a new folder is added (e.g. `blog/`):
1. Add it to the regex in `getBasePath()` inside `shared.js`.
2. Reference scripts and styles in those pages with `../`.

See [[CONTEXT#Shared Header & Footer]] for how `getBasePath()` works.

---

## Mega Dropdown Navigation

- The title heading in `.mega-band-inner` is the **only** element in that band — no product counts, no CTAs, no coloured backgrounds.
- The divider line (`border-bottom: 2px solid var(--color-border)`) sits on `.mega-band-inner`, **not** `.mega-band` — so it stays constrained to container width.
- All mega dropdown **CSS** lives in `css/layout.css` under the `/* Mega Dropdown */` comment block. No other file.
- All mega dropdown **HTML** lives in `js/shared.js` inside `buildHeader()`. No other file.
- Mega dropdowns are hidden on mobile (`display: none !important` at ≤768px) — do not attempt to surface them on small screens.

See [[CONTEXT#Mega Dropdown Navigation]] for the DOM structure and how positioning works.

---

## Link Conventions

All internal links in HTML pages use **relative paths from that file's location** — never root-relative (`/`) paths, as the site must work over `file://`.

| From | Example target | Correct path |
|---|---|---|
| `Website/index.html` | PLP | `discovery/plp.html` |
| `Website/discovery/pdp.html` | Same folder | `plp.html` |
| `Website/discovery/pdp.html` | Cart | `../purchase/cart.html` |
| `Website/account/*.html` | Orders (same folder) | `account-orders.html` |
| `Website/error/404.html` | Homepage | `../index.html` |

Breadcrumbs in discovery and info pages follow this same pattern.

---

## CTA Button Rules

For the visual specs (font weight, text transform, padding values), see [[DESIGN_SYSTEM#CTA Button Visual Specs]].

Behavioral rules:
- **Never override** bold, uppercase, or letter-spacing per-page or per-component. These cascade from `css/global.css` and apply universally.
- If a new button variant behaves as a CTA, add it to the CTA group in `css/global.css` — not as a one-off override.
- **Product card button labels must be exact:** "Add to Cart" (not "Add"), "Enquire Now" (not "Enquire").
- `.btn-ghost` is a utility/secondary button — do not apply CTA styling to it.

---

## Product Card Rules

> **Any UI change to a product card must be applied to every product card across the entire site.**

Product cards appear across multiple pages: `index.html`, `discovery/plp.html`, `discovery/search.html`, `discovery/brand-landing.html`. They must always be visually consistent.

When modifying product card markup or styles:
1. Search all HTML files for `.product-card` before making changes.
2. Apply the same structural change (add/remove elements, reorder children) to **every** card in **every** file.
3. CSS changes to `.product-card` and sub-elements live in `css/components.css` — they apply sitewide automatically. No per-page overrides for shared styles.
4. Per-page layout overrides (e.g. column count on `plp.html`) are the **only** acceptable page-level exceptions.

### Badge placement rule

- Badges (`.product-card-badges`) may only appear on cards whose primary action is **"Add to Cart"**.
- **Never place a badge on an "Enquire Now" card.**
- Out of Stock cards: keep the badge (`.badge-muted`) and keep the button — add the `disabled` attribute. **Never remove the button.**

See [[DESIGN_SYSTEM#Badge System — Visual Specs]] for badge colors and styling.

---

## Carousel Arrow Rules

For the visual specs (size, shape, colors), see [[DESIGN_SYSTEM#Carousel Arrow Visual Specs]].

Behavioral rules:
- Arrows are placed in the **section header** alongside the section title — **not** flanking the carousel track.
- On mobile (≤768px) arrows are hidden — touch swipe handles navigation. Do not surface them at small breakpoints.

---

## Clickable Product Cards

> **The `href` on `.product-card-name` is the single source of truth for where a card links.**

Always set it to the correct PDP path. Do not add separate click handlers or wrapper anchors.

See [[CONTEXT#Clickable Product Cards]] for the CSS implementation (stretched link pattern).

---

## Badge Behavioral Rules

- Out of Stock cards: button stays, gains `disabled` attribute. **Never remove the button from the DOM.**
- `.badge-pill` is for order status only — never use it on product cards.

---

## Related

- [[DESIGN_SYSTEM]] — visual specs for all the components these rules govern
- [[CONTEXT]] — architectural context and how things are implemented
- [[Navigation]] *(future)* — nav-specific rules and structure detail
- [[Product Cards]] *(future)* — full product card reference
