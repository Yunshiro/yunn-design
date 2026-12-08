# Design System: Tadao Ando Concrete（清水混凝土与天光）

> **Yunn Design Collection · `#08` (Origin `#21`)**
> 致敬安藤忠雄的清水混凝土建筑语言 —— 冷暖水泥灰层级、模版拉杆孔阵、深炭阴影与一束划破静谧空间的高纯度天光白。

---

## 1. Visual Theme & Atmosphere

A meditative, architecturally austere interface sculpted entirely from poured-concrete tonal gradations, deep charcoal shadow planes, and **one decisive shaft of pure skylight white (`#FFFFFF`)**. Inspired by Tadao Ando's Church of the Light and Chichu Art Museum, the interface replaces loud color with spatial proportion, grid silence, subtle formwork tie-rod dots (`36px` cadence), and calm monumental typography. It feels sacred, disciplined, and intellectually serene.

- **Density:** `2 / 10` — Gallery & Sanctuary Airy (monumental breathing space; silence is the primary material)
- **Variance:** `7 / 10` — Architectural Cantilever (asymmetric light-and-shadow planes, deliberate offset alignment)
- **Motion:** `3 / 10` — Contemplative Slow Drift (unhurried light shifts, zero frantic springs)
- **Best Suited For:** Architecture & spatial design, art museums, minimalist industrial hardware, contemplative writing/reading tools, luxury real estate.

---

## 2. Color Palette & Roles

Strictly achromatic architectural light and shadow. Color is replaced entirely by luminance calibration.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Poured Concrete** | `#D4D3CE` | Primary canvas background — raw matte architectural concrete wall |
| **Lit Concrete Plane** | `#DFDED9` | Elevated surface — subtly brighter poured wall plane catching daylight |
| **Shadowed Formwork** | `#C7C6C0` | Recessed niches, secondary containers, subtle architectural insets |
| **Skylight White** | `#FFFFFF` | Pure architectural light accent — razor light shafts, active highlights, crisp contrast beams |
| **Monolith Charcoal** | `#1C1C1A` | Primary typography, solid primary CTA blocks, deep architectural shadow ink (never `#000000`) |
| **Weathered Stone** | `#5A5955` | Secondary prose, metadata, technical measurements |
| **Formwork Seam** | `rgba(28, 28, 26, 0.16)` | Hairline `1px` architectural grid joints and concrete formwork panels |

**Calibration Rules:**
- Zero chromatic hue accents. Hierarchy is sculpted exclusively through contrast between **Skylight White (`#FFFFFF`)**, **Poured Concrete (`#D4D3CE`)**, and **Monolith Charcoal (`#1C1C1A`)**.
- Background tie-rod dot matrix (`radial-gradient(rgba(28,28,26,0.16) 1.2px, transparent 1.2px)` at `36px × 36px`) sits on a fixed pseudo-element—quiet, geometric, and unmistakably architectural.

---

## 3. Typography Rules

- **Display / Architectural Titles:** `Geist` or `Satoshi`, paired with `Noto Sans SC` (Weights `400`–`500`). Restrained, unhurried elegance—hierarchy emerges from wide negative space and clean proportion rather than heavy bold shouting (`clamp(2rem, 4.4vw, 3.8rem)`, tracking `0.01em`, line-height `1.12`).
- **Body Copy:** `Satoshi` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (`15px`, generous leading `1.75`, max `60ch`).
- **Coordinates / Dimensions / Timestamps:** `IBM Plex Mono` (`11px`, uppercase `0.14em` tracking, tabular numerals, e.g., `09:00 // LIGHT SHAFT`).
- **Banned Fonts:** `Inter`, playful display fonts, heavy comic/brutalist fonts, ornate decorative serifs.

---

## 4. Hero & Composition Architecture

- **Light-Shaft Asymmetric Split:** Inside `min-h-[100dvh]`, compose a quiet left-aligned typographic sanctuary (`58%`) paired with a geometric architectural light-panel (`42%`) where a crisp diagonal beam of pure `#FFFFFF` slices across layered concrete planes (`#6E6D69` / `#FFFFFF` / `#B5B4AE`).
- **Absolute Restraint:** Maximum one sharp Monolith Charcoal CTA button (`0px` radius). No scroll arrows, no marketing hype badges, no overlapping text on visuals.

---

## 5. Component Stylings

- **Geometry Standard:** Razor-clean architectural rectangles (`0px`–`2px` radius). Soft rounded corners break the poured-concrete illusion.
- **Buttons:**
  - *Primary:* Solid `#1C1C1A` monolith fill, `#F7F7F5` text, `0px` radius, generous horizontal padding (`24px`). Hover shifts subtly to `#30302C` with crisp `1px` vertical lift.
  - *Secondary:* Transparent over concrete with `1px solid rgba(28,28,26,0.42)`, `#1C1C1A` ink. Hover floods cleanly with `#FFFFFF` skylight fill.
- **Cards / Wall Planes:** `#DFDED9` panels bounded by `1px solid rgba(28,28,26,0.16)`. Prefer flat architectural paneling and hairline joints over floating drop shadows; where depth is needed, cast a soft directional architectural shadow (`0 18px 40px rgba(28,28,26,0.08)`).
- **Inputs & Forms:** Recessed `#C7C6C0` or crisp `#FFFFFF` architectural slits (`0px` radius), uppercase mono label above. Focus highlights bottom or full border in crisp `#1C1C1A`.
- **Loaders:** Slow horizontal light-bar glide (`#FFFFFF` beam traversing `#C7C6C0`)—serene and meditative.

---

## 6. Layout & Responsive Principles

- **Architectural Panel Grid:** CSS Grid (`1320px` max-width) organized into calm rectangular bays separated by `1px` formwork seams. Generous outer margins and vertical section rhythm (`clamp(4rem, 9vw, 8rem)`). Never use cramped 3-equal SaaS feature boxes.
- **Mobile Collapse (`< 768px`):** Collapse effortlessly into serene vertical planes while preserving generous breathing room, `44px` minimum touch targets, and zero horizontal scroll.

---

## 7. Motion & Interaction Philosophy

- **Architectural Stillness:** Unhurried, weighty easing (`cubic-bezier(0.22, 1, 0.36, 1)`, `420ms`–`650ms`; spring `stiffness: 75, damping: 24`). No energetic bouncing.
- **Light Transitions:** Hover and scroll reveals should feel like sunlight shifting slowly across a concrete wall (`opacity` + gentle `translateY(12px)`).
- **Performance:** Strictly GPU `transform` and `opacity`; tie-rod grid pattern remains fixed and un-animated.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** introduce bright colors, neon accents, or saturated gradients.
- **NEVER** use rounded pill buttons (`999px`) or bouncy cartoon micro-interactions.
- **NEVER** crowd the viewport with dense badges, widgets, or emojis.
- **NEVER** use `Inter`, pure `#000000`, generic 3-card grids, or hype-filled SaaS copywriting.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-concrete: #D4D3CE;
  --bg-plane-lit: #DFDED9;
  --bg-plane-shadow: #C7C6C0;
  --accent-skylight: #FFFFFF;
  --ink-monolith: #1C1C1A;
  --ink-stone: #5A5955;
  --accent-cta-bg: #1C1C1A;
  --accent-cta-ink: #F7F7F5;
  --border-formwork: rgba(28, 28, 26, 0.16);

  --font-display: 'Geist', 'Satoshi', 'Noto Sans SC', sans-serif;
  --font-body: 'Satoshi', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;

  --radius-architectural: 2px;
  --radius-none: 0px;
  --shadow-cast: 0 16px 36px rgba(28, 28, 26, 0.08);
}
```
