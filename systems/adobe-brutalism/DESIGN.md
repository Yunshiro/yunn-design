# Design System: Adobe Brutalism（沙漠陶土与正午白）

> **Yunn Design Collection · `#01` (Origin `#04`)**
> 灵感源自墨西哥现代主义建筑大师路易斯·巴拉干（Luis Barragán）的烈日光影墙面与粗野主义几何体块。

---

## 1. Visual Theme & Atmosphere

A sun-baked, architectural, and unapologetically geometric interface inspired by desert adobe monoliths under harsh midday light. Rather than relying on soft translucency or misty gradients, the surface language communicates depth purely through **flat tonal planes, monumental terracotta color blocks, and razor-sharp, zero-blur cast shadows**. Every screen should feel like standing inside an open-air sunlit courtyard—warm, dry, tactile, and structurally resolute.

- **Density:** `4 / 10` — Architectural Spacious (generous sunlit breathing room around heavy geometric blocks)
- **Variance:** `8 / 10` — Bold Asymmetric (monumental split blocks, staggered editorial margins)
- **Motion:** `4 / 10` — Weighted Mechanical (decisive architectural snaps, zero bouncy jelly)
- **Best Suited For:** Architecture & interior studios, independent consumer brands, boutique hospitality, design agencies, editorial portfolios.

---

## 2. Color Palette & Roles

Stick strictly to this warm earthen daylight palette. Never mix cool slate or bluish-grey neutrals into this system.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Noon Limestone** | `#F6EFE4` | Primary canvas background — sun-bleached warm plaster |
| **Sunbaked Sand** | `#ECDEC9` | Secondary card and panel fill — recessed stucco surface |
| **Deep Dune** | `#E3CFB2` | Tertiary surface for active containers, subtle table headers |
| **Adobe Terracotta** | `#C8582E` | Primary accent — primary CTAs, focal architectural blocks, active indicators |
| **Dry Sage** | `#6D7F63` | Supporting natural status tone — secondary tags, positive indicators, botanical contrast |
| **Scorched Espresso** | `#2C170E` | Primary display and body ink — rich dark earth (never pure `#000000`) |
| **Canyon Umber** | `#6E4B3A` | Secondary text, captions, metadata, muted labels |
| **Shadow Bark** | `#3A2014` | Structural `2px` borders and zero-blur hard cast shadows (`6px 6px 0 #3A2014`) |

**Calibration Rules:**
- Maintain a **70 / 20 / 10** distribution: 70% Noon Limestone & Sunbaked Sand, 20% Scorched Espresso typography & borders, 10% Adobe Terracotta punch.
- Dry Sage is strictly a quiet supporting voice; never compete with Adobe Terracotta on the same button row.

---

## 3. Typography Rules

- **Display / Headlines:** `Cabinet Grotesk` or `Space Grotesk`, paired with `Noto Sans SC` (Weights `700`–`800`). Tight tracking (`-0.03em`), line-height `1.06`. Scale smoothly via `clamp(2.25rem, 5vw, 4.5rem)`. Headlines feel chiseled into plaster walls—wide, confident, and grounded.
- **Body Copy:** `Satoshi` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (Weights `400`–`500`). Relaxed leading (`1.68`), constrained to `65ch` max-width for effortless reading.
- **Technical / Metadata / Indices:** `Space Mono` or `IBM Plex Mono` (`0.75rem`–`0.875rem`), uppercase with `0.12em` tracking, tabular numerals (`font-variant-numeric: tabular-nums`).
- **Banned Fonts:** `Inter`, `Roboto`, `Arial`, `Times New Roman`, `Georgia`.

---

## 4. Hero & Composition Architecture

- **Asymmetric Architectural Split:** Centered hero layouts are forbidden. Use a `1.35fr / 1fr` asymmetric grid where the left side presents a stark typographic manifesto on Noon Limestone, and the right side anchors a solid terracotta/sage geometric block or high-contrast sunlit architectural photograph framed in a `2px solid #3A2014` border with an `8px 8px 0 #3A2014` cast shadow.
- **Inline Visual Punctuation:** Optional rectangular (`0px` radius) inline architectural crop embedded directly inside display headlines at cap-height.
- **Spatial Separation:** Never overlap text directly on top of busy photography. Every block occupies its own clean, walled-off zone.
- **CTA Restraint:** One dominant Adobe Terracotta CTA button per hero. No vague "Learn more" ghost links or "Scroll down" chevrons.

---

## 5. Component Stylings

- **Geometry Standard:** Zero border-radius (`0px`) across cards, buttons, inputs, and badges. Every corner is architecturally sharp.
- **Buttons:**
  - *Primary:* Solid `#C8582E` fill, `#FFF8F0` text, `2px solid #3A2014` border, `4px 4px 0 #3A2014` hard offset shadow. Hover shifts `translate(-1px, -1px)` with `5px 5px 0`; active presses down `translate(3px, 3px)` reducing shadow to `1px 1px 0`.
  - *Secondary:* `#F6EFE4` fill, `#2C170E` text, `2px solid #3A2014` border, no shadow until hover (`3px 3px 0 #3A2014`).
- **Cards & Containers:** Flat `#ECDEC9` or `#F6EFE4` fills framed with `2px solid #3A2014`. Reserve hard shadows (`6px 6px 0 #3A2014`) strictly for primary interactive or elevated cards; use crisp `1.5px` horizontal dividing rules inside dense lists.
- **Inputs & Forms:** Always place uppercase mono labels above inputs. Inputs use `#F6EFE4` fill, `2px solid #3A2014`, `0px` radius, minimum `46px` height. Focus shifts background to `#FFFDF9` and adds a `3px 3px 0 #C8582E` shadow. Never use floating labels.
- **Badges & Tags:** Sharp rectangular stamps (`0px` radius) in `#6D7F63` (with `#FFF8F0` text) or outlined in `#3A2014`.
- **Loading States:** Flat solid warm-sand (`#E3CFB2`) rectangular skeleton blocks matching exact layout geometry with a slow tonal opacity pulse—never circular spinners.
- **Empty & Error States:** Composed architectural wireframe boxes with direct monospace guidance; inline errors appear below inputs in `#C8582E` with a solid left `3px` bar.

---

## 6. Layout & Responsive Principles

- **Grid System:** Native CSS Grid (`12-column` desktop grid inside a `1360px` max-width container). Avoid generic 3-equal-card feature strips—prefer asymmetric `7 / 5` splits, zig-zag editorial bands, or offset bento blocks.
- **Full-Viewport Sections:** Always use `min-h-[100dvh]`, never `h-screen`.
- **Mobile Collapse (`< 768px`):** Every multi-column layout collapses strictly to a single column. Reduce hard cast shadows from `8px` to `4px` on small viewports to prevent horizontal overflow.
- **Touch & Scale:** All clickable controls maintain at least `44px × 44px` tap targets. Vertical section spacing scales via `clamp(3rem, 7vw, 6.5rem)`.

---

## 7. Motion & Interaction Philosophy

- **Physics Profile:** Heavy architectural settle (`cubic-bezier(0.2, 0.9, 0.2, 1)`, `220ms`–`320ms`; spring equivalent `stiffness: 160, damping: 24`). No elastic overshoot.
- **Tactile Press:** Interactive blocks physically depress into their hard cast shadow (`transform: translate(3px, 3px)`), mimicking heavy stone switches.
- **Scroll Reveals:** Staggered masked vertical reveals (`opacity` + `translateY(16px)`), cascade delay `60ms`.
- **Performance:** Animate strictly `transform` and `opacity`. Never animate `box-shadow` blur or layout dimensions (`width`, `height`, `top`, `left`).

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** apply soft, blurry drop shadows (`box-shadow: 0 10px 30px rgba(...)`) — shadows must be crisp, directional, and zero-blur.
- **NEVER** use rounded pill buttons (`999px`) or large soft card radii (`16px+`).
- **NEVER** use glassmorphism (`backdrop-filter: blur`), neon glows, or cool blue/purple gradients.
- **NEVER** use pure `#000000` or pure `#FFFFFF` — stay anchored in `#2C170E` and `#F6EFE4`.
- **NEVER** include emojis, `Inter`, generic 3-column card grids, centered hero clichés, or AI buzzwords ("Elevate", "Seamless", "Unleash", "Next-Gen").

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-canvas: #F6EFE4;
  --bg-surface: #ECDEC9;
  --bg-surface-alt: #E3CFB2;
  --ink-primary: #2C170E;
  --ink-muted: #6E4B3A;
  --accent-primary: #C8582E;
  --accent-ink: #FFF8F0;
  --accent-support: #6D7F63;
  --border-structural: #3A2014;

  --font-display: 'Cabinet Grotesk', 'Space Grotesk', 'Noto Sans SC', sans-serif;
  --font-body: 'Satoshi', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'Space Mono', 'IBM Plex Mono', monospace;

  --radius-none: 0px;
  --border-width: 2px;
  --shadow-hard-sm: 3px 3px 0px #3A2014;
  --shadow-hard-lg: 8px 8px 0px #3A2014;
}
```
