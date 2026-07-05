# Context — Mentone Educational

Project background, architecture, tech stack, and descriptive reference. For what you must and must not do, see [[RULES]]. For visual specifications, see [[DESIGN_SYSTEM]].

---

## Project Overview

Static HTML/CSS/JS website for **Mentone Educational**, an Australian medical and educational supplies company operating since 1979. The site covers product discovery, purchasing, account management, and company information — no build tool, no framework, no server. All pages are plain files opened directly in a browser or served statically.

---

## Business Context

- **Company:** Mentone Educational, Melbourne, Australia. ABN placeholder in footer.
- **Phone:** (03) 9547 6638 | **Email:** sales@mentone-educational.com.au
- **Products:** Medical simulation, anatomical models, health education resources, Demo Dose simulated medications.
- **Key brands:** 3B Scientific, Gaumard, Prestan, SynDaver, iSimulate, SOMSO, Erler Zimmer, NASCO.
- **Audience:** Universities, hospitals, nursing schools, healthcare professionals, educators, students.
- **Tone:** Professional, trust-focused, Australian.

---

## Directory Structure

```
mentone/
├── Website/                  # All HTML pages (site root when served)
│   ├── index.html            # Homepage
│   ├── interstitial.html     # Healthcare professional gate page
│   ├── account/
│   │   ├── login.html
│   │   ├── account-dashboard.html
│   │   ├── account-orders.html
│   │   └── account-order-detail.html
│   ├── discovery/
│   │   ├── clp.html          # Category landing page (sits between nav and PLP)
│   │   ├── plp.html          # Product listing page
│   │   ├── pdp.html          # Product detail page
│   │   ├── brands.html       # All brands listing
│   │   ├── brand-landing.html# Individual brand page
│   │   └── search.html       # Search results
│   ├── error/
│   │   └── 404.html
│   ├── info/
│   │   ├── about.html
│   │   ├── contact.html
│   │   ├── shipping.html
│   │   ├── terms.html
│   │   └── qanda.html        # Q&A / FAQ page
│   ├── purchase/
│   │   ├── cart.html
│   │   ├── checkout-details.html
│   │   ├── checkout-payment.html
│   │   └── order-confirmation.html
│   └── Mentone Vault/        # All project documentation (.md files live here)
│       ├── CLAUDE.md         # Index — start here each session
│       ├── CONTEXT.md        # This file
│       ├── RULES.md
│       ├── DESIGN_SYSTEM.md
│       ├── Welcome.md
│       └── session-*.md      # Session logs
├── css/
│   ├── tokens.css            # Design tokens (colours, spacing, typography)
│   ├── global.css            # Base/reset styles
│   ├── layout.css            # Grid and layout utilities
│   ├── components.css        # Reusable UI components
│   └── home.css              # Homepage-specific styles
├── js/
│   ├── shared.js             # Header/footer injection + shared helpers
│   └── main.js               # Page-specific JS
└── assets/                   # Images and static assets
```

---

## CSS Architecture

The stylesheet is split into four core layers, loaded by every page, plus one optional file:

| File | Purpose |
|---|---|
| `tokens.css` | CSS custom properties — colours, spacing scale, typography, radii, shadows |
| `global.css` | Body reset, base typography, utility classes, badge styles, CTA button group |
| `layout.css` | Container, grid helpers, section spacing, header/footer, mega dropdown |
| `components.css` | All reusable components (cards, buttons, badges, forms, nav, footer) |
| `home.css` | Homepage-only sections (hero, trust bar, category carousel, brand strip) |

For token names and values, see [[DESIGN_SYSTEM#CSS Custom Properties — Token Reference]]. For the rules on how to link these files in new pages, see [[RULES#CSS — Adding a New Page]].

---

## Shared Header & Footer

Every page renders its header and footer via JavaScript injection into `<div id="site-header">` and `<div id="site-footer">`. Both are built by `js/shared.js` at page load.

### How `getBasePath()` works

`shared.js` calls `getBasePath()` to prefix all navigation `href` values with the correct relative path:

```js
function getBasePath() {
  const inSubdir = /\/(account|discovery|info|purchase|error)\//.test(window.location.pathname);
  return inSubdir ? '../' : '';
}
```

- Pages at the site root (e.g. `index.html`) get an empty base — links like `discovery/plp.html`.
- Pages in subdirectories get `../` — links like `../discovery/plp.html`.

This is why flat filenames must never be hardcoded in `shared.js`. For the behavioral rules governing the header and footer, see [[RULES#Shared Header & Footer]].

### Known gotchas

**Logo path (`assetBase`):** `assetBase` must be set to `base` (not `'../' + base`). The extra `../` prefix breaks the logo path on every page. Current correct value: `const assetBase = base;`

**Nav "all active" on homepage:** When the site is served from a root URL (e.g. via a local server), `window.location.pathname.split('/').pop()` returns `''`. Since `anyString.endsWith('')` is always `true`, every nav link gets the active class. Fix: the active-state logic is wrapped in `if (currentPage) { … }` to skip when no page filename is present in the URL.

---

## Mega Dropdown Navigation

The nav has three item types:
- **Mega dropdown** (`.nav-item-mega`): Simulation, Anatomy Models, Health Education
- **Compact dropdown** (`.nav-dropdown`): Brands
- **Plain link**: Q&A

### How positioning works

`.nav-item-mega` has `position: static`, so its dropdown positions relative to `.primary-nav` (which has `position: relative`), spanning the full nav width. `.mega-dropdown` is `position: absolute; left: 0; right: 0; top: 100%`. Content inside is wrapped in `.container` to align with page content.

### DOM structure per mega item

```
.mega-dropdown
  .mega-band                  ← full-width strip containing only the category title
    .container
      .mega-band-inner        ← title h3 + border-bottom, constrained to container width
  .container
    .mega-links               ← 3-column grid of sub-category links
```

For the rules about what may and may not appear in `.mega-band-inner`, and where the CSS/HTML must live, see [[RULES#Mega Dropdown Navigation]].

---

## Category Landing Page (`discovery/clp.html`)

The CLP sits between the top navigation and the PLP in the discovery funnel:

**Nav → CLP → PLP → PDP**

Currently built for the **Simulation** category. Sections:
1. **Hero** — full-width teal gradient with category name and description
2. **Breadcrumb** — Home › Simulation
3. **Sub-category tiles** — 6 tiles in a 3-col grid, each linking to `plp.html`
4. **Brands strip** — 5 brand tiles linking to `brand-landing.html`
5. **Featured products** — 4 product cards using `.product-card` classes
6. **Promo banner** — "Talk to a Specialist" CTA linking to contact/about

To create CLPs for Anatomy Models and Health Education, duplicate `clp.html` and swap the content. All styles are in a `<style>` block within `clp.html` itself — no separate CSS file needed.

---

## Component Classes — Quick Reference

| Class | Description |
|---|---|
| `.btn .btn-primary` | Filled primary button (teal) |
| `.btn .btn-accent` | Accent/CTA button (red) |
| `.btn .btn-outline` | Bordered button |
| `.btn .btn-ghost` | Text-only utility button |
| `.btn-sm / .btn-lg / .btn-full` | Size modifiers |
| `.product-card` | Product tile with image, body, footer slots |
| `.badge .badge-new / .badge-sale / …` | Product badges — see [[DESIGN_SYSTEM#Badge System — Visual Specs]] |
| `.category-card` | Homepage category tile (anchor element) |
| `.brand-logo-item` | Brand strip link |
| `.breadcrumb / .breadcrumb-item / .breadcrumb-sep` | Page breadcrumb |
| `.site-header / .primary-nav / .nav-dropdown` | Injected header structure |
| `.site-footer / .footer-grid / .footer-links` | Injected footer structure |
| `.account-layout / .account-sidebar / .account-nav` | Account page two-column layout |

---

## Badge System — Source Location

Badge styles live in `css/global.css` and pull color values from `css/tokens.css`. The reference source of truth for the component library is `Components/components/badges.html` + `Components/components/badges.css`.

For badge colors and styling decisions, see [[DESIGN_SYSTEM#Badge System — Visual Specs]]. For placement rules, see [[RULES#Product Card Rules]].

---

## Clickable Product Cards (Stretched Link Pattern)

Every product card is fully clickable to its PDP without nested `<a>` tags. Implementation in `css/components.css`:

- `.product-card` has `position: relative` — establishes the stacking context.
- `.product-card-name::after` is `position: absolute; inset: 0` — stretches the name anchor to cover the entire card.
- `.product-card-footer` and `.product-card-badges` have `z-index: 1` — lifts the CTA button and badges above the overlay so they remain independently clickable.

For the rule about `href` being the single source of truth, see [[RULES#Clickable Product Cards]].

---

## Hero Banner (`index.html`)

- **Background image:** `assets/Images/Mentone Hero BG.png` set in `css/home.css` via `background-image` with a dark teal gradient overlay for text legibility.
- **Parallax:** JS-driven in `js/main.js`. On scroll, `background-position-y` is set to `calc(50% + scrollY × 0.4px)` — the image moves up at ~60% of content scroll speed. The `0.4` multiplier can be tuned (lower = slower movement).
- `background-attachment: scroll` (not `fixed`) — required for JS parallax to work. `fixed` would pin the image to the viewport entirely.
- The right-column `.hero-image` placeholder (`🫀` emoji) is still in the HTML — candidate for replacement with a real product image or removal.

---

## Product Images

Product images live in `assets/product images/` (note the space — use `%20` in HTML `src` attributes).

Five images available: `prod-img-lrg-1.png` through `prod-img-lrg-5.png`.

Current cycling pattern:
- `plp.html` — 15 cards, images cycled 1–5 three times (each image appears exactly 3 times)
- `index.html` featured carousel — 8 cards, cycled 1–5 then 1–3

---

## Development Notes

- No build step — edit files directly and refresh the browser.
- CSS uses `file://` compatible relative paths; no root-relative (`/`) paths are used anywhere.
- The site has no backend; all forms and cart interactions are front-end only (prototype/design stage).
- `main.js` contains page-specific logic such as `addToCart()`.
- `interstitial.html` is a standalone design mockup of the healthcare professional gate modal.

---

## Current State of Product Cards by Page

*Point-in-time snapshot — update this when cards change. See [[Product Inventory]] (future) for a dedicated record.*

### `index.html` — Featured Products (8 cards, carousel)
| Product | Badge | Button |
|---|---|---|
| 4-Part Brain Model | `badge-new` New | Add to Cart |
| Full Skeleton Model | `badge-sale` Sale | Add to Cart |
| HAL Patient Simulator | — | Enquire Now |
| CPR Manikin Adult | `badge-accent` Best Seller | Add to Cart |
| Deluxe Heart Model | `badge-primary` Featured | Add to Cart |
| Blood Pressure Training Arm | — | Add to Cart |
| SynDaver Synthetic Human | — | Enquire Now |
| Classic Brain Model | `badge-sale` Sale | Add to Cart |

### `discovery/plp.html` — 15 cards
| Product | Badge | Button |
|---|---|---|
| HAL Adult Simulator | `badge-new` New | Add to Cart |
| CPR Manikin Adult | `badge-primary` Featured | Add to Cart |
| Airway Trainer | `badge-sale` Sale | Add to Cart |
| Newborn HAL S2209 | — | Enquire Now |
| IV Injection Arm | `badge-accent` Best Seller | Add to Cart |
| ALSi Monitor | — | Add to Cart |
| Laparoscopy VR | — | Enquire Now |
| Ultrasound Phantom | — | Add to Cart |
| Neuro Trainer | `badge-new` New | Add to Cart |
| CPR Child 4-Pack | `badge-muted` Out of Stock | Disabled |
| Wound Care Kit | — | Add to Cart |
| Premature Infant HAL | — | Enquire Now |
| Demo Dose Set | `badge-sale` Sale | Add to Cart |
| REALITi 360 | — | Enquire Now |
| SynDaver Dog Model | — | Enquire Now |

### `discovery/search.html` — 3 cards, no badges
### `discovery/brand-landing.html` — 4 cards, no badges

---

## Next Steps

### High priority
1. **CLP for Anatomy Models and Health Education** — `clp.html` is built for Simulation only. Duplicate and update for the other two mega dropdown categories.
2. **PDP (`pdp.html`) review** — untouched. Needs a full pass: image gallery, pricing, Add to Cart / Enquire CTA, badges, breadcrumb, consistency with card patterns.
3. **Hero image placeholder** — `.hero-image` right column still shows `🫀`. Replace with a real product image or remove the column.

### Medium priority
4. **Product images on remaining pages** — `brand-landing.html` and `search.html` still use `No_Image_Available.jpg`.
5. **Cart page** — totals and remove functionality are static. Wire up when real cart state is introduced.
6. **Checkout flow** — `checkout-details.html` and `checkout-payment.html` are design mockups. Form validation and payment UI not reviewed.
7. **Account pages** — `account-dashboard.html`, `account-orders.html`, `account-order-detail.html` are untouched.

### Low priority / polish
8. **Mobile nav** — Mega dropdowns are hidden on mobile. Consider sub-category accordion support for the hamburger menu.
9. **Parallax tuning** — `0.4` multiplier in `main.js` has no mobile breakpoint guard — consider disabling at ≤768px.
10. **Component library sync** — `Components/` has its own `tokens.css`. Token changes to `css/tokens.css` should be cross-checked there.

---

## Session Log

| Date | Summary |
|---|---|
| 16 Jun 2026 | Fixed all CSS/JS path references sitewide; distributed product images across `plp.html` and `index.html`; product card styling (white image bg, 1px divider, 1.5px border); fixed logo path and nav active-state bug in `shared.js`; built `clp.html` (Simulation CLP); built mega dropdown nav for Simulation, Anatomy Models, Health Education. |
| 4 Jul 2026 | Added Q&A page (`info/qanda.html`) with accordion FAQ; added Q&A link to nav after Brands; added stat card block above brand strip on homepage; moved all `.md` documentation to `Mentone Vault/`. Restructured CLAUDE.md into 3-file system (CONTEXT, RULES, DESIGN_SYSTEM) with Obsidian wikilinks. |

---

## Related

- [[RULES]] — behavioral do's and don'ts for working in this repo
- [[DESIGN_SYSTEM]] — visual specifications and token reference
- [[Navigation]] *(future)* — detailed nav structure and patterns
- [[Product Inventory]] *(future)* — dedicated product card record per page
- [[Pages]] *(future)* — per-page notes and status
