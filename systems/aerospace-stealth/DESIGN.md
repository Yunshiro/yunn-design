# Design System: Aerospace Stealth（裸露钛金属与碳纤维）

> **Yunn Design Collection · `#03` (Origin `#08`)**
> 汲取隐形航空器机身、Grade-5 喷砂钛合金与斜纹碳纤维的极限轻量化美学 —— 深邃哑光暗底、冷冽金属边缘与航空警戒红。

---

## 1. Visual Theme & Atmosphere

A razor-sharp, stealth-engineered dark interface built around raw aerospace materials: matte woven carbon composite, bead-blasted Grade-5 titanium, cool instrument-white telemetry, and high-visibility aviation hazard red. Unlike cliché cyberpunk dark themes, there is **zero neon bloom or purple vaporwave glow**—depth is sculpted strictly through dark tonal layering, fine machined bevel hairlines, and taut geometric precision.

- **Density:** `7 / 10` — Cockpit Engineered (high signal-to-noise data readability, crisp technical alignment)
- **Variance:** `6 / 10` — Tactical Asymmetric (HUD-inspired structural grids, cantilevered data strips)
- **Motion:** `5 / 10` — Ballistic Crisp (fast, zero-overshoot servo transitions)
- **Best Suited For:** Robotics & drone interfaces, automotive/EV telemetry, security & DevOps consoles, technical outdoor/hardware brands, performance analytics.

---

## 2. Color Palette & Roles

Cool machined dark neutrals anchored by a single disciplined aviation-red alert/action channel.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Matte Carbon Hull** | `#101215` | Primary background — stealth carbon composite base (never pure `#000000`) |
| **Machined Titanium** | `#181B20` | Primary module surface — elevated dark alloy plate |
| **Gunmetal Bay** | `#22262E` | Interactive hover surfaces, secondary buttons, nested telemetry wells |
| **Aviation Hazard Red** | `#E63946` | Single primary accent — critical triggers, armed states, primary CTA, active index markers |
| **Brushed Alloy** | `#9BA5B1` | Secondary technical lines, inactive gauges, structural ticks |
| **Instrument White** | `#EEF1F5` | Primary typography, high-priority telemetry figures |
| **Radar Slate** | `#8A939E` | Muted metadata, axis captions, secondary descriptions |
| **Machined Seam** | `rgba(155, 165, 177, 0.22)` | Crisp `1px` panel edges and technical hairlines |

**Calibration Rules:**
- Background textures use an ultra-subtle `45deg` carbon micro-weave (`rgba(255,255,255,0.022)`) on a fixed pseudo-element—never distracting from data legibility.
- Reserve Aviation Hazard Red (`#E63946`) for deliberate high-priority calls to action and live status indicators.

---

## 3. Typography Rules

- **Display / Headlines:** `Space Grotesk` or `Cabinet Grotesk`, paired with `Noto Sans SC` (Weights `600`–`700`). Slightly tight technical letter-spacing (`-0.015em`), crisp uppercase section headers (`+0.08em`).
- **Body Copy:** `Satoshi` or `Geist`, paired with `Noto Sans SC` (`14px`–`15px`, leading `1.62`, max `65ch`).
- **Telemetry & All Numeric Data:** `JetBrains Mono` or `IBM Plex Mono` — mandatory `font-variant-numeric: tabular-nums` across every metric, coordinate, timestamp, and table column.
- **Banned Fonts:** `Inter`, all serif fonts, playful rounded sans-serifs.

---

## 4. Hero & Composition Architecture

- **Stealth HUD Split:** Asymmetric `1.2fr / 1fr` layout inside `min-h-[100dvh]`. Left zone displays a crisp mission-spec eyebrow (`TI-6AL-4V // REV 08`), assertive dark-alloy headline, concise engineering copy, and a single sharp Aviation Red CTA. Right zone renders a live-styled telemetry bulkhead card with metallic diagonal sheen, corner registration ticks, and 3 crisp tabular readouts (`MACH`, `TEMP`, `LOAD`).
- **Clean Spatial Separation:** Strict non-overlapping zones bounded by `1px` machined hairlines.

---

## 5. Component Stylings

- **Geometry Standard:** Tight technical corners (`2px`–`4px` radius; optional `clip-path` chamfer on hero feature frames). Never puffy `24px` consumer bubbles.
- **Buttons:**
  - *Primary Armed Trigger:* `#E63946` fill, `#FFFFFF` crisp bold text, `2px` radius, subtle top highlight (`inset 0 1px 0 rgba(255,255,255,0.2)`). Active state translates `1px` downward—no neon outer glow.
  - *Secondary Titanium Button:* `#22262E` fill, `1px solid rgba(155,165,177,0.32)`, `#EEF1F5` text. Hover brightens border to `#EEF1F5`.
- **Cards / Bulkhead Modules:** `#181B20` surface with `1px solid rgba(155,165,177,0.22)` border and top `1px` brushed specular rim (`rgba(255,255,255,0.08)`). For dense data dashboards, replace nested cards with crisp horizontal `1px` hairline dividers.
- **Inputs & Controls:** `#101215` recessed input track, `1px solid rgba(155,165,177,0.28)`, uppercase mono label above. Focus highlights border in `#EEF1F5` with a crisp `1px` `#E63946` left accent bar.
- **Loaders:** Linear radar-sweep bar or dark titanium skeletal rectangles (`#22262E` shimmer) matching layout footprint.

---

## 6. Layout & Responsive Principles

- **Technical Grid Architecture:** CSS Grid with explicit hairline gutters (`1px` gap grids showing `#101215` seam lines work exceptionally well for telemetry modules). Max width `1400px`.
- **Ban Generic 3-Column Feature Cards:** Use a 2-column asymmetric spec sheet (`65% / 35%`), staggered technical callouts, or structured data-grid rows.
- **Mobile Collapse (`< 768px`):** Collapse cleanly to single-column stacked modules, maintaining `44px` minimum tap targets and zero horizontal scroll.

---

## 7. Motion & Interaction Philosophy

- **Servo Calibration:** Taut, zero-bounce spring (`stiffness: 220, damping: 26`) or `cubic-bezier(0.16, 1, 0.3, 1)` at `180ms`–`260ms`.
- **Perpetual Micro-Interactions:** Live status beacon blink (`#E63946` sharp duty cycle) and subtle incremental telemetry tick on active readouts.
- **Performance:** Only animate `transform` and `opacity`; carbon texture lives strictly on a non-repainting fixed pseudo-element.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use neon cyan/purple outer glows or cyberpunk "hacker matrix" clichés.
- **NEVER** use pure `#000000` flat void backgrounds without tonal surface hierarchy.
- **NEVER** use bubbly pill cards, emojis, `Inter`, serif typography, or soft pastel gradients.
- **NEVER** use vague marketing filler or fake round stats like `99.99%` / `100%`.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-carbon: #101215;
  --bg-titanium: #181B20;
  --bg-gunmetal: #22262E;
  --ink-primary: #EEF1F5;
  --ink-muted: #8A939E;
  --accent-hazard: #E63946;
  --accent-alloy: #9BA5B1;
  --accent-ink: #FFFFFF;
  --border-machined: rgba(155, 165, 177, 0.22);

  --font-display: 'Space Grotesk', 'Cabinet Grotesk', 'Noto Sans SC', sans-serif;
  --font-body: 'Satoshi', 'Geist', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', 'IBM Plex Mono', monospace;

  --radius-sharp: 2px;
  --radius-panel: 4px;
  --shadow-depth: 0 14px 36px rgba(0, 0, 0, 0.52);
}
```
