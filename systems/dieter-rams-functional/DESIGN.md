# Design System: Dieter Rams Functional（博朗工业与橙色指示灯）

> **Yunn Design Collection · `#02` (Origin `#06`)**
> 致敬 1960 年代博朗（Braun）工业设计准则 *“Weniger, aber besser（少，却更好）”* —— 精密哑光机身、秩序刻度与唯一的功能性橙色按键。

---

## 1. Visual Theme & Atmosphere

An obsessively disciplined, tactile industrial-design interface modeled after classic German audio hardware (Braun T3, TP1, SK 4). Every pixel justifies its existence. Surfaces emulate anodized bead-blasted aluminum and matte warm-cool engineering plastic, punctuated by crisp hairlines, dot-matrix speaker grilles, and **one singular, unmistakable signal-orange physical control**. The atmosphere is calm, truthful, and engineered to outlast trends.

- **Density:** `6 / 10` — Precision Balanced (compact instrument clarity with disciplined negative space)
- **Variance:** `4 / 10` — Modular Hardware Grid (structured asymmetric control panels aligned to an 8px chassis grid)
- **Motion:** `3 / 10` — Mechanical Precision (crisp detent clicks, zero ornamental bounce)
- **Best Suited For:** Audio/music production tools, developer utilities, productivity workspaces, hardware companion apps, fintech & precision SaaS.

---

## 2. Color Palette & Roles

Strict hardware neutrality. The entire interface operates in calibrated matte greys and charcoal inks so the single Signal Orange element commands instant operational clarity.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Anodized Chassis** | `#E5E6E8` | Primary canvas background — matte bead-blasted industrial shell |
| **Instrument Faceplate** | `#F2F3F4` | Elevated panel & module surface — lighter machined face |
| **Recessed Well** | `#DCDFE2` | Inset control tracks, input wells, depressed slider channels |
| **Braun Signal Orange** | `#EA5413` | Single primary accent — power/commit CTA, active indicator LED, primary knob marker |
| **Dial Carbon** | `#141517` | Primary typography, precision tick marks, high-contrast control icons (never `#000000`) |
| **Machined Graphite** | `#5C616A` | Secondary labels, unit readouts, helper annotations |
| **Seam Line** | `#C5C8CE` | `1px` panel join seams, subtle module dividers |

**Calibration Rules:**
- **Maximum 1 chromatic accent (`#EA5413`).** Never introduce blue, purple, or green decorative fills. If semantic confirmation is needed, use a subtle `6px` status LED dot rather than a loud colored banner.
- Keep `#EA5413` under 5% of total viewport area—it is a functional trigger, not a wallpaper.

---

## 3. Typography Rules

- **Display / Panel Titles:** `Geist` or `Satoshi`, paired with `Noto Sans SC` (Weights `500`–`600`). Tight, unsentimental Swiss-German clarity (`-0.025em` tracking), never screaming oversized headlines. Hierarchy comes from spatial alignment and crisp contrast, not giant font sizes.
- **Body & Interface Labels:** `Geist` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (`14px`–`15px`, leading `1.6`, max `65ch`).
- **Instrument Readouts & Telemetry:** `IBM Plex Mono` or `Geist Mono` (`11px`–`13px`), uppercase `0.08em` tracking, strict `font-variant-numeric: tabular-nums` for every single numeric value, timer, frequency, or counter.
- **Banned Fonts:** `Inter`, all serif fonts (`Georgia`, `Times New Roman`, `Playfair`), handwritten or expressive display scripts.

---

## 4. Hero & Composition Architecture

- **Control-Deck Split:** Present the hero like a precision audio deck. Left module (`60%`) holds an uncluttered left-aligned product statement, model designation (`MOD. 06 // SYSTEM`), and a single tactile Signal Orange primary action. Right module (`40%`) displays a recessed tactile hardware panel featuring a crisp dot-matrix grille pattern (`radial-gradient(#141517 1.2px, transparent 1.2px)`), live tabular telemetry metrics, and physical-feeling toggle/rotary controls.
- **No Decoration Without Function:** Ban floating abstract blobs, stock lifestyle overlays, or scroll-down arrows. Every mark on the canvas reads like an engraved faceplate silkscreen.

---

## 5. Component Stylings

- **Buttons:**
  - *Primary Trigger:* Pill (`999px`) or tight industrial radius (`6px`), `#EA5413` fill, `#FFFFFF` label, subtle top specular bevel (`inset 0 1px 0 rgba(255,255,255,0.28)`), crisp tactile active press (`transform: translateY(1px)`).
  - *Secondary Mechanical Key:* `#F2F3F4` surface, `1px solid #C5C8CE` seam border, `#141517` ink, soft bottom hardware shadow (`0 1px 2px rgba(20,21,23,0.08)`). Active state flips to a subtle inset well (`inset 0 1px 2px rgba(20,21,23,0.14)`).
- **Cards / Hardware Modules:** `#F2F3F4` faceplate with `8px` corner radius, `1px solid #C5C8CE` perimeter, top hairline highlight (`inset 0 1px 0 rgba(255,255,255,0.85)`). In high-density tool views, omit card boxes entirely in favor of `1px` engraved seam dividers.
- **Inputs & Sliders:** Recessed `#DCDFE2` wells (`4px` radius, `inset 0 1px 2px rgba(0,0,0,0.08)`), clear uppercase mono label directly above. Focus shows a razor-clean `1.5px` `#EA5413` border ring without outer glow.
- **Status Indicators:** Physical `6px` circular indicator dots (`#EA5413` active, `#5C616A` standby) paired with crisp monospace state labels.
- **Loading States:** Horizontal segmented precision meter or muted grey skeletal blocks matching exact control widths—no spinning rings.

---

## 6. Layout & Responsive Principles

- **8px Precision Grid:** Every padding, gap, icon, and module edge snaps cleanly to multiples of `4px` / `8px`. Max container width `1320px`.
- **Modular Panel Grouping:** Group related controls inside distinct faceplate zones separated by `1px` seams rather than generic 3-equal floating marketing cards.
- **Viewport & Mobile (`< 768px`):** Use `min-h-[100dvh]`. Collapse multi-panel decks into stacked full-width modules with `44px` minimum interactive button/switch heights and zero horizontal overflow.

---

## 7. Motion & Interaction Philosophy

- **Mechanical Detent Feel:** Crisp, ultra-fast transitions (`140ms`–`200ms`, `cubic-bezier(0.25, 0.8, 0.25, 1)` or spring `stiffness: 260, damping: 28`). Controls should snap cleanly into place like a precision aluminum toggle switch.
- **Perpetual Micro-Life:** Subtle active indicator LED breathing (`opacity: 0.65 -> 1`, `2.4s` ease-in-out) or live ticking tabular readout when active.
- **Hardware-Only Transforms:** Animate exclusively `transform` and `opacity`.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use neon outer glows, purple-blue gradients, or glossy glassmorphism.
- **NEVER** introduce a second bright accent color competing with Braun Signal Orange (`#EA5413`).
- **NEVER** use decorative emojis, `Inter`, serif typography, or pure `#000000`.
- **NEVER** build generic 3-column centered SaaS feature cards with floating drop shadows.
- **NEVER** write inflated marketing hype ("Revolutionize", "Unleash", "AI-Powered Magic") — copy must be concise, factual, and engineering-grade.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-chassis: #E5E6E8;
  --bg-faceplate: #F2F3F4;
  --bg-recessed: #DCDFE2;
  --ink-primary: #141517;
  --ink-secondary: #5C616A;
  --accent-signal: #EA5413;
  --accent-ink: #FFFFFF;
  --border-seam: #C5C8CE;

  --font-display: 'Geist', 'Satoshi', 'Noto Sans SC', sans-serif;
  --font-body: 'Geist', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'IBM Plex Mono', 'Geist Mono', monospace;

  --radius-module: 8px;
  --radius-control: 4px;
  --radius-pill: 999px;
  --shadow-faceplate: inset 0 1px 0 rgba(255, 255, 255, 0.85), 0 6px 18px rgba(20, 21, 23, 0.06);
  --shadow-recessed: inset 0 1px 2px rgba(20, 21, 23, 0.09);
}
```
