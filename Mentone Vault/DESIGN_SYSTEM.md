# Design System — Mentone Educational

Visual and styling reference: tokens, typography, spacing, component styling conventions, and brand rules. For behavioral rules about how to apply these, see [[RULES]].

---

## CSS Custom Properties — Token Reference

Defined in `css/tokens.css`. These are the authoritative names to use in all CSS — never hardcode raw values when a token exists.

```css
/* Colours */
--color-primary         /* Mentone teal/blue — brand primary */
--color-accent          /* CTA accent colour (red) */
--color-success / --color-info / --color-warning / --color-error
--color-text / --color-text-muted / --color-text-light
--color-bg / --color-bg-subtle / --color-bg-muted
--color-border

/* Spacing (4px base scale) */
--space-1 … --space-16

/* Typography */
--font-size-xs … --font-size-4xl
--font-weight-normal / --font-weight-medium / --font-weight-semibold / --font-weight-bold
--line-height-tight / --line-height-base / --line-height-relaxed

/* Shape & elevation */
--radius-sm / --radius-base / --radius-md / --radius-lg / --radius-xl / --radius-full
--shadow-sm / --shadow-md / --shadow-lg / --shadow-xl
```

---

## Product Card Visual Specs

Defined in `css/components.css`.

| Property | Value |
|---|---|
| Card background | `var(--color-bg)` |
| Card image area background | `#ffffff` (white) |
| Card border | `1.5px solid var(--color-border)` |
| Image/content divider | `1px solid var(--color-border)` (border-bottom on `.product-card-image`) |

For the rule requiring these specs to be consistent across every card on every page, see [[RULES#Product Card Rules]].

---

## CTA Button Visual Specs

Applies to `.btn-primary`, `.btn-accent`, `.btn-outline`. Does **not** apply to `.btn-ghost` (utility button, not a CTA).

| Property | Value |
|---|---|
| Font weight | `var(--font-weight-bold)` |
| Text transform | `uppercase` |
| Letter spacing | `0.05em` |
| Vertical padding | `var(--space-4)` |

**Product card exception:** `.product-card-footer .btn` overrides vertical padding back to `var(--space-3)` in `css/components.css` to keep cards compact. Bold and uppercase still apply.

For the rules governing when and how to use these styles — including where they live in the codebase and what you may not override — see [[RULES#CTA Button Rules]].

---

## Carousel Arrow Visual Specs

All carousel navigation arrows must match the PLP pagination buttons (`.pagination-btn`).

| Property | Value |
|---|---|
| Size | `40px × 40px` |
| Shape | `border-radius: var(--radius-md)` — slightly rounded square, **not** circular |
| Default background | `var(--color-bg)` |
| Default border | `1.5px solid var(--color-border)` |
| Default color | `var(--color-text)` |
| Hover border | `var(--color-primary)` |
| Hover color | `var(--color-primary)` |
| Hover background | no fill change |
| Box shadow | none |

For placement and mobile behavior rules, see [[RULES#Carousel Arrow Rules]].

---

## Badge System — Visual Specs

Badges live in `css/global.css` and pull color values from `css/tokens.css`.

| Class | Colour | Intended use |
|---|---|---|
| `.badge-new` | Green (`--color-success`) | New arrivals |
| `.badge-sale` | Red (`--color-sale`) | Sale / discounted |
| `.badge-primary` | Teal (`--color-primary`) | Featured |
| `.badge-accent` | Amber (`--amber-500`) | Best Seller |
| `.badge-info` | Teal (`--color-info`) | Coming Soon |
| `.badge-muted` | Grey (`--color-bg-muted`) | Out of Stock |
| `.badge-pill` | Shape modifier | Rounds badge to `radius-full` — order status only |

**Key styling decisions:**

- `--badge-radius` is `--radius-sm` (2px). Badges are **not** pill-shaped by default — use `.badge-pill` only for order status badges.
- `.badge-accent` intentionally uses `--amber-500`, **not** `--color-accent` (which is red). Red is already used by `.badge-sale`; amber distinguishes Best Seller from Sale visually.
- Out of Stock (`.badge-muted`) cards: the button remains visible but receives `disabled`. Styling: `opacity: 0.45`, `cursor: not-allowed` via `.product-card-footer .btn:disabled` in `css/components.css`.

For badge placement and behavioral rules (which card types may show badges), see [[RULES#Badge Rules]].

---

## Related

- [[RULES]] — behavioral do's and don'ts for applying these styles
- [[CONTEXT]] — where the CSS files live, how they load, and architectural context
- [[Components]] *(future)* — component library reference (`Components/` folder)
- [[Tokens]] *(future)* — extended token documentation and brand palette rationale
