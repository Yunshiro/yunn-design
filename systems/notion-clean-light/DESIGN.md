# Design System: Notion Clean Light（温润纸感黑白）

> **Yunn Design Collection · `#12`**
> 汲取现代知识工作台（Notion）的极简黑白美学 —— 纯净通透白底、极微暖 1% 的 `#F7F7F5` 模块底色、敦实炭黑标题与轻盈无压迫的长期阅读体验。

---

## 1. Visual Theme & Atmosphere

An effortlessly calm, approachable, and ultra-readable monochrome workspace aesthetic. While still 98% crisp black-and-white, the neutral ladder shifts **a whisper (1%) warmer** than sterile engineering grids—replacing visible structural gridlines with **generous open whitespace, soft `#F7F7F5` content blocks, friendly modern `10px`–`14px` radii, and barely-there layered ambient shadows**. It feels as clear as a fresh sheet of quality paper, engineered for reading and writing hours on end without fatigue.

- **Density:** `4 / 10` — Calm Document Airy (open margins, effortless scanning, zero visual pressure)
- **Variance:** `5 / 10` — Modular Workspace Asymmetric (clean document/sidebar rhythms, staggered showcase blocks)
- **Motion:** `4 / 10` — Gentle Tactile (soft hover lifts, crisp fade-in transitions, zero jitter)
- **Best Suited For:** Knowledge bases, note-taking & writing apps, personal blogs, creator storefronts, modern B2C/B2B SaaS websites.

---

## 2. Color Palette & Roles

Pure bright canvas paired with subtly warm stone-neutrals so black-and-white feels human and inviting rather than cold.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Pure Paper Canvas** | `#FFFFFF` | Primary page background — open, airy, spotless |
| **Warm Stone Surface** | `#F7F7F5` | Sidebar fills, callout boxes, elevated calm containers |
| **Soft Hover Stone** | `#EFEFED` | Interactive list hover, active sidebar item, pill chips |
| **Whisper Divider** | `rgba(25, 25, 24, 0.09)` | Ultra-light `1px` borders and document separators |
| **Active Outline** | `rgba(25, 25, 24, 0.18)` | Secondary button edges and interactive focus boundaries |
| **Muted Caption** | `#918C86` | Timestamps, secondary breadcrumbs, subtle hints |
| **Warm Slate Body** | `#615D59` | Body descriptions, subheadings, secondary interface text |
| **Notion Charcoal** | `#191918` | Primary headlines, solid primary buttons, core document ink (never `#000000`) |
| **Micro Link Blue** | `#0075DE` | Optional `< 2%` semantic status dot or inline text link only |

**Calibration Rules:**
- Keep **95%+ of the interface in `#FFFFFF`, `#F7F7F5`, `#615D59`, and `#191918`**.
- Never add visible dark borders around cards—let the subtle step from `#FFFFFF` to `#F7F7F5` (or a whisper dual-layer shadow) define hierarchy softly.

---

## 3. Typography Rules

- **Display / Headlines:** `Geist` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (Weights `600`–`700`). Confident, sturdy geometric proportions with tight tracking (`-0.035em`), line-height `1.1`, scaled via `clamp(2.25rem, 5vw, 3.85rem)`.
- **Body & Long-Form Reading:** `Geist` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (`15.5px`–`16px`, generous leading `1.72`, strict `62ch`–`66ch` max-width for comfortable long-form reading).
- **Metadata / Shortcuts / Code:** `Geist Mono` or `IBM Plex Mono` (`12px`, tabular numerals, crisp inline pills on `#F1F1EF`).
- **Banned Fonts:** `Inter`, overly theatrical luxury serifs, harsh military stencils.

---

## 4. Hero & Composition Architecture

- **Open Document Hero:** Clean asymmetric or structured split (`1.2fr / 1fr`) on a spotless `#FFFFFF` canvas without visible outer grid rails. Left side presents a direct, sturdy headline in `#191918`, warm-slate subcopy in `#615D59`, and one dominant `#191918` CTA button. Right side displays a crisp, soft-shadowed `#F7F7F5` interactive workspace preview frame (`14px`–`16px` radius).
- **Zero Decorative Noise:** Ban floating gradient spheres, bouncing scroll arrows, or cluttered trust-badge walls.

---

## 5. Component Stylings

- **Geometry Standard:** Modern, approachable rounded geometry (`8px` small inputs/buttons, `12px` cards, `16px` showcase windows).
- **Buttons:**
  - *Primary:* Solid `#191918` fill, `#FFFFFF` medium-bold text, `8px` radius, `44px` height. Hover eases to `#323230`; active depresses `translateY(1px)`.
  - *Secondary:* `#F7F7F5` or `#FFFFFF` fill, `1px solid rgba(25,25,24,0.12)`, `#191918` text. Hover shifts to `#EFEFED`.
- **Cards & Callouts:** Soft `#F7F7F5` surface with `12px` radius and no heavy border—or `#FFFFFF` floating workspace panels with a clean whisper shadow (`0 1px 2px rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.04)`). In lists and indexes, omit card boxes in favor of light `rgba(25,25,24,0.09)` row dividers.
- **Inputs & Forms:** `#FFFFFF` fill, `1px solid rgba(25,25,24,0.14)`, `8px` radius, clear label above. Focus transitions cleanly to `#191918` border.
- **Loaders:** Warm `#F1F1EF` rounded skeleton bars mirroring exact document line lengths.

---

## 6. Layout & Responsive Principles

- **Airy Content Containment:** CSS Grid capped at `1120px` (and `66ch` for reading views), with generous vertical rhythm (`clamp(3.5rem, 8vw, 6.5rem)`). Prefer 2-column asymmetric splits (`60% / 40%`) or clean vertical stacks over generic 3-equal SaaS feature cards.
- **Mobile Collapse (`< 768px`):** Single-column collapse, `44px` minimum tap targets, `min-h-[100dvh]` full-height sections, zero horizontal scroll.

---

## 7. Motion & Interaction Philosophy

- **Soft Calm Spring:** Smooth, unobtrusive spring (`stiffness: 170, damping: 24`, `180ms`–`260ms`).
- **Tactile Hover:** List rows and workspace modules subtly tint (`#FFFFFF -> #F7F7F5`) with zero jarring jumps.
- **Performance:** Exclusively GPU `transform` and `opacity`.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use harsh black `2px` brutalist borders or heavy dark drop shadows.
- **NEVER** wash the page in neon gradients, purple AI buttons, or gaudy saturated banners.
- **NEVER** use pure `#000000`, `Inter`, raw OS emojis as primary UI chrome, or filler AI marketing clichés.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-canvas: #FFFFFF;
  --bg-surface: #F7F7F5;
  --bg-hover: #EFEFED;
  --ink-primary: #191918;
  --ink-secondary: #615D59;
  --ink-muted: #918C86;
  --border-whisper: rgba(25, 25, 24, 0.09);
  --border-strong: rgba(25, 25, 24, 0.18);
  --btn-bg: #191918;
  --btn-ink: #FFFFFF;
  --accent-link: #0075DE;

  --font-display: 'Geist', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-body: 'Geist', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'Geist Mono', 'IBM Plex Mono', monospace;

  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --shadow-ambient: 0 1px 2px rgba(0, 0, 0, 0.04), 0 8px 24px rgba(0, 0, 0, 0.04);
}
```
