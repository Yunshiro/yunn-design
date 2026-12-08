# Design System: Bauhaus Primary（包豪斯原色拼贴）

> **Yunn Design Collection · `#05` (Origin `#12`)**
> 源自 1919 魏玛包豪斯学派的构成主义平面语言 —— 暖画布底、粗黑结构网格与钴蓝 / 镉黄 / 铅丹三原色的极致碰撞。

---

## 1. Visual Theme & Atmosphere

An exuberant yet rigorously structured modernist interface rooted in 1920s Bauhaus poster design and De Stijl grid composition. Every page reads like an exhibition print: **thick black architectural rules slice a warm gallery canvas into asymmetric geometric compartments**, punctuated by unapologetic primary color blocks (Cobalt Blue, Cadmium Yellow, Vermilion Red). Form follows function, yet composition dares to be bold, iconic, and unforgettable.

- **Density:** `5 / 10` — Exhibition Poster Balanced (strong structural compartments with intentional negative space)
- **Variance:** `9 / 10` — Avant-Garde Asymmetric (Mondrian-inspired grid subdivisions, dramatic scale contrasts)
- **Motion:** `5 / 10` — Geometric Kinetic (crisp sliding blocks, rotating primary primitives, decisive snaps)
- **Best Suited For:** Design conferences, art & education platforms, creative studio portfolios, publishing/cultural institutions, editorial web apps.

---

## 2. Color Palette & Roles

This style intentionally breaks the single-accent minimalist norm in favor of the **historic Bauhaus Primary Triad**, held in strict discipline by a warm archival canvas and thick black structural ink.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Gallery Canvas** | `#F4F1EA` | Primary page background — warm archival poster stock |
| **Studio Paper** | `#FFFFFF` | Clean content compartment fill inside black-framed grid cells |
| **Bauhaus Cobalt** | `#1246A8` | Primary interactive accent — main CTAs, links, dominant geometric block |
| **Cadmium Yellow** | `#F2C200` | Secondary highlight fill — featured callout panels, badges, active tabs |
| **Vermilion Red** | `#D92B2B` | Alert & punctuation accent — status dots, key numeric callouts, geometric accents |
| **Structural Ink** | `#111111` | Primary text, `2.5px` structural grid lines, solid offset shadows (never pure `#000000`) |
| **Graphite Secondary** | `#454545` | Secondary explanatory body text and captions |

**Calibration Rules:**
- **Never blend primaries into gradients.** Cobalt, Cadmium, and Vermilion must meet cleanly across crisp `#111111` structural borders.
- Keep at least 65% of any viewport in Gallery Canvas (`#F4F1EA`) and Studio Paper (`#FFFFFF`) so the primary color compartments carry poster-level impact rather than visual fatigue.

---

## 3. Typography Rules

- **Display / Poster Headlines:** `Archivo Black` or `Syne`, paired with `Noto Sans SC` (Weight `900`). Extreme scale contrast (`clamp(2.5rem, 6vw, 5.25rem)`), tight tracking (`-0.03em`), line-height `1.02`. Bold, geometric, commanding.
- **Body Copy:** `Satoshi` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (`15px`, leading `1.62`, max `62ch`).
- **Grid Indices & Catalog Numbers:** `JetBrains Mono` (`11px`–`12px`, uppercase, `0.12em` tracking, e.g., `FIG. 05 / WEIMAR 1919`).
- **Banned Fonts:** `Inter`, cursive scripts, soft rounded kid fonts, generic system serifs.

---

## 4. Hero & Composition Architecture

- **Modular Poster Grid Hero:** Never center-align a Bauhaus hero. Divide the viewport (`min-h-[100dvh]`) using visible `2.5px solid #111111` CSS Grid borders into 3–4 asymmetric compartments: a massive typographic title block on `#F4F1EA`, a bold `#F2C200` Cadmium Yellow visual panel with geometric circle/triangle/bar primitives, a `#1246A8` Cobalt CTA cell, and a crisp `#FFFFFF` editorial brief block.
- **No Overlapping Chaos:** Every graphic primitive and text block respects its exact structural cell boundaries.

---

## 5. Component Stylings

- **Geometry Standard:** `0px` corner radius on all structural cards, grids, inputs, and buttons. Pure circles (`50%`) are reserved strictly for geometric graphic accents (dots, circular index stamps, toggle knobs).
- **Buttons:**
  - *Primary:* Solid `#1246A8` fill, `#FFFFFF` bold uppercase text, `2px solid #111111`, `0px` radius, `4px 4px 0 #111111` shadow. Active state presses `translate(3px, 3px)` into the shadow.
  - *Secondary:* `#F2C200` or `#FFFFFF` fill, `#111111` text, `2px solid #111111`. Hover swaps fill cleanly.
- **Cards / Compartments:** `#FFFFFF` or `#F4F1EA` cells framed by `2.5px solid #111111`. Prefer **gapless shared-border CSS Grids** (collapsing adjacent borders) or bold `6px 6px 0 #111111` offset cards.
- **Inputs & Forms:** `#FFFFFF` fill, `2px solid #111111`, `0px` radius, bold uppercase label above. Focus transitions border shadow to `4px 4px 0 #1246A8`.
- **Loaders:** Geometric triad loader (square, circle, triangle cycling cleanly in Cobalt/Yellow/Red) or sharp rectangular skeletal blocks.

---

## 6. Layout & Responsive Principles

- **Visible Structural Grid:** CSS Grid is the visual star—use asymmetric column tracks (`2fr 1fr`, `5fr 7fr`, `1fr 2fr 1fr`) up to `1400px` max-width. Ban generic 3-equal SaaS cards with thin grey borders.
- **Mobile Collapse (`< 768px`):** Stack compartments into a bold vertical poster strip, preserving crisp `2px` black separators, `44px` minimum touch targets, and zero horizontal scroll.

---

## 7. Motion & Interaction Philosophy

- **Geometric Snap Physics:** Decisive modernist spring (`stiffness: 190, damping: 22`).
- **Staggered Block Reveal:** Grid compartments reveal sequentially (`50ms` cascade) via clean `translateY(14px)` + `opacity`.
- **Perpetual Micro-Interaction:** Subtle geometric accent rotation or horizontal ticker bar in the header index strip. Strictly `transform` and `opacity`.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** apply gradients between red, yellow, and blue—primaries stay flat and pure.
- **NEVER** use soft blurry drop shadows, frosted glassmorphism, or muted pastel washes.
- **NEVER** round card corners (`border-radius > 0` on panels/buttons).
- **NEVER** use `Inter`, emojis, pure `#000000`, or generic AI filler copy.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-canvas: #F4F1EA;
  --bg-surface: #FFFFFF;
  --ink-primary: #111111;
  --ink-secondary: #454545;
  --primary-cobalt: #1246A8;
  --primary-yellow: #F2C200;
  --primary-red: #D92B2B;
  --accent-ink: #FFFFFF;

  --font-display: 'Archivo Black', 'Syne', 'Noto Sans SC', sans-serif;
  --font-body: 'Satoshi', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-none: 0px;
  --border-grid: 2.5px solid #111111;
  --shadow-poster: 6px 6px 0px #111111;
}
```
