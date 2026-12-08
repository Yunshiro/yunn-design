# Design System: Thermal Receipt（电子墨水与热敏小票）

> **Yunn Design Collection · `#04` (Origin `#09`)**
> 汲取 80mm 便利店热敏小票、电子墨水屏（E-Ink）与反装饰极客打印单据的美学 —— 零色相、等宽数字、虚线撕纸与绝对清晰。

---

## 1. Visual Theme & Atmosphere

An ultra-lightweight, anti-ornamental monochrome interface inspired by 80mm thermal paper receipts and high-DPI e-ink displays. Every decorative cliché—gradients, blurs, shadows, rounded pills, chromatic gimmicks—is stripped away. Meaning is conveyed solely through **razor-crisp monochrome typography, dashed perforation dividers, inverted black-block highlights, tabular receipt columns, and barcode strips**. It feels refreshingly honest, tactile, fast, and unmistakably indie-geek.

- **Density:** `7 / 10` — Compact Ledger (crisp itemized scannability, zero wasted chrome)
- **Variance:** `6 / 10` — Asymmetric Ticket Ledger (narrow print-column discipline paired with bold barcode/stamp breaks)
- **Motion:** `2 / 10` — E-Ink Refresh (instant crisp state flips, zero floaty animations)
- **Best Suited For:** Expense trackers, indie developer portfolios, ticketing/event passes, invoicing & checkout tools, minimalist note/todo utilities.

---

## 2. Color Palette & Roles

Strictly achromatic thermal paper and carbon print ink. Zero chromatic hue leakage.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Thermal Roll Paper** | `#F1F2EE` | Primary canvas background — subtly cool off-white receipt stock |
| **Fresh Print Slip** | `#FAFBF8` | Elevated ticket/card fill — brighter thermal surface |
| **Dithered Ash** | `#E7E8E3` | Secondary fill — subtle row zebra striping, inset code/receipt blocks |
| **Thermal Carbon** | `#111111` | Primary text, solid borders, inverted CTA fills, barcode bars (never pure `#000000`) |
| **Faded Toner** | `#555752` | Secondary captions, timestamps, dashed subtotal metadata |
| **Perforation Ink** | `rgba(17, 17, 17, 0.35)` | Subtle dotted row rules and secondary tabular gridlines |

**Calibration Rules:**
- **Zero chromatic accent colors.** Emphasis is achieved exclusively through **polarity inversion** (`#111111` fill with `#FAFBF8` text), dashed boxes, or double-rule underlines.
- Maintain a minimum `10:1` primary text contrast ratio—every character must read like crisp thermal ink on matte paper.

---

## 3. Typography Rules

- **Display / Receipt Headers:** `JetBrains Mono` or `Space Mono`, paired with `Noto Sans SC` (Weights `700`–`800`). Uppercase headers with `0.06em` tracking or bold condensed numeric totals (`clamp(2rem, 4.5vw, 3.75rem)`).
- **Body & Itemized Lines:** `IBM Plex Mono` or `JetBrains Mono`, paired with `Noto Sans SC` (`13.5px`–`14.5px`, leading `1.65`, max `62ch`).
- **Numeric Discipline:** Mandatory `font-variant-numeric: tabular-nums` on every price, date, index, and quantity. Use right-aligned values separated by dotted leaders (`............`) where ledger lists appear.
- **Banned Fonts:** `Inter`, decorative serifs, cursive scripts, playful rounded fonts.

---

## 4. Hero & Composition Architecture

- **Itemized Ticket Header:** Asymmetric 2-column print layout (`1.3fr / 0.9fr`). Left side acts as a bold manifesto masthead (`TERM // 80MM`, crisp statement, single inverted `#111111` CTA). Right side renders an authentic thermal receipt specimen box with dashed horizontal perforations, itemized key-value rows, a timestamp, and a vector SVG barcode strip at the bottom.
- **No Gloss, No Fluff:** Never include hero background photos with gradient overlays, scroll arrows, or marketing badges.

---

## 5. Component Stylings

- **Geometry Standard:** `0px` corner radius everywhere—every container, button, badge, and input is a razor-sharp printed rectangle.
- **Borders:** Signature `1.5px dashed #111111` perforation lines for major section breaks and container edges; `1px solid #111111` for primary interactive inputs and buttons.
- **Buttons:**
  - *Primary:* Solid `#111111` fill, `#FAFBF8` uppercase mono label, `0px` radius. Hover inverts to `#FAFBF8` fill with `#111111` text and `1.5px solid #111111` border (instant e-ink polarity flip).
  - *Secondary:* Transparent/`#FAFBF8` fill, `1px dashed #111111` border, `#111111` ink. Hover upgrades border to `1.5px solid #111111`.
- **Cards / Slips:** `#FAFBF8` background with `1.5px dashed #111111` border and flat paper separation (no hazy drop shadows; optional subtle `0 2px 0 rgba(17,17,17,0.08)` paper stack line).
- **Inputs & Forms:** Crisp `1px solid #111111` box on `#FAFBF8`, monospace label above (`[ FIELD_NAME ]`). Focus switches to `2px solid #111111` with an `#E7E8E3` active paper tint.
- **Loading States:** Monospace ASCII progress bars (`[██████░░░░] 62%`) or crisp stepped rectangular blocks—never smooth spinning rings.
- **Empty & Error States:** Framed `[ 0 RECORDS PRINTED ]` receipt slip; errors print inline in inverted `#111111` banner text (`ERR: INVALID INPUT`) with zero red neon noise.

---

## 6. Layout & Responsive Principles

- **Print-Column Grid:** CSS Grid capped at `1240px` (or narrow `520px` single-slip mode for focused ledger apps). Replace 3-equal SaaS cards with itemized ledger tables or 2-column split manifest views.
- **Viewport Safety:** Always `min-h-[100dvh]`, never `h-screen`.
- **Mobile Collapse (`< 768px`):** Collapses naturally into an authentic vertical 80mm mobile receipt column with `44px` minimum touch targets and zero horizontal overflow.

---

## 7. Motion & Interaction Philosophy

- **E-Ink Instantaneity:** Deliberately minimal motion (`80ms`–`120ms` crisp step/snap transitions). Avoid sluggish springs, parallax scrolling, or floaty hover lifts—an e-ink screen snaps cleanly to the next frame.
- **Perpetual Micro-Interaction:** Classic blinking terminal block cursor (`█`, `1s` step-end) next to active prompts or live timestamps.
- **Performance:** Only `transform` and `opacity` (plus crisp color polarity swaps).

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** add gradients, glassmorphism, soft shadows, or rounded corners (`border-radius > 0`).
- **NEVER** inject chromatic accent colors (blue links, green badges, purple buttons)—stay 100% faithful to thermal monochrome.
- **NEVER** use `Inter`, emojis, stock photos with heavy overlays, or pure `#000000`.
- **NEVER** pad screens with AI marketing clichés ("Seamless Experience", "Next-Gen Platform").

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-roll: #F1F2EE;
  --bg-slip: #FAFBF8;
  --bg-dither: #E7E8E3;
  --ink-carbon: #111111;
  --ink-toner: #555752;
  --accent-invert-bg: #111111;
  --accent-invert-ink: #FAFBF8;
  --border-perforation: #111111;

  --font-display: 'JetBrains Mono', 'Space Mono', 'Noto Sans SC', monospace;
  --font-body: 'IBM Plex Mono', 'JetBrains Mono', 'Noto Sans SC', monospace;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-none: 0px;
  --border-dashed: 1.5px dashed #111111;
  --border-solid: 1.5px solid #111111;
}
```
