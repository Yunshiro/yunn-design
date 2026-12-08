# Design System: Clinical Sterile Lab（医院无菌实验室）

> **Yunn Design Collection · `#09` (Origin `#22`)**
> 冷调医用无菌白、生理盐水淡蓝、消毒薄荷绿与极小面积生物警示红标 —— 极致洁净、理性且自带微妙未来疏离感的科研实验室界面。

---

## 1. Visual Theme & Atmosphere

An ultra-clean, ISO-5 cleanroom interface balancing clinical trustworthiness with cool futuristic precision. Surfaces radiate sterile clarity: **crisp medical ice-white over a barely-there `20px` laboratory measurement grid**, paired with Saline Cyan primary controls, Surgical Mint operational verification states, and razor-restrained Bio-Alert Crimson micro-tags. Every screen communicates scientific rigor, zero ambiguity, and hygienic calm.

- **Density:** `6 / 10` — Clinical Precision (structured instrument readability with hygienic open margins)
- **Variance:** `5 / 10` — Laboratory Modular (clean asymmetric diagnostic panels, disciplined instrument alignment)
- **Motion:** `4 / 10` — Calibrated Smoothness (clean linear-free micro-transitions, diagnostic pulse feedback)
- **Best Suited For:** Biotech & genomics platforms, precision medicine/healthtech, scientific data SaaS, lab instrumentation dashboards, cleanroom AI research tools.

---

## 2. Color Palette & Roles

Calibrated cool-clinical whites and blues. Never drift into warm beige or playful consumer purples.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Cleanroom Ice** | `#F1F6FA` | Primary canvas background — sterile cool laboratory surface |
| **Sterile White** | `#FFFFFF` | Elevated diagnostic cards, form panels, data tables |
| **Saline Tint** | `#E5F0F7` | Subtle recessed wells, secondary table headers, active row hovers |
| **Saline Clinical Blue** | `#0088CC` | Primary accent — primary CTAs, active tabs, telemetry waveforms, focus rings |
| **Surgical Mint** | `#12B886` | Verified/nominal semantic status — cleanroom OK states, healthy metrics |
| **Bio-Hazard Crimson** | `#C92A2A` | Micro-alert tag accent — strictly reserved for tiny critical indicators (`#FFE3E3` chip fill) |
| **Lab Deep Navy** | `#0F2332` | Primary typography and high-contrast data figures (never pure `#000000`) |
| **Specimen Slate** | `#587285` | Secondary descriptions, units, axis metadata |
| **Calibrated Hairline** | `#CFE0EC` | Crisp `1px` container borders and subtle `20px` laboratory grid lines |

**Calibration Rules:**
- Keep **Bio-Hazard Crimson (`#C92A2A`)** under 2% of screen area (small micro-badges or inline error messages) so its contrast against sterile white creates sharp clinical tension.
- Never mix warm greys or cream tones into this cold sterile palette.

---

## 3. Typography Rules

- **Display / Clinical Headings:** `Space Grotesk` or `Geist`, paired with `Noto Sans SC` (Weights `500`–`700`). Crisp, geometric, dispassionate precision (`clamp(2rem, 4.2vw, 3.6rem)`, tracking `-0.02em`, line-height `1.12`).
- **Body & Protocol Copy:** `Geist` or `Plus Jakarta Sans`, paired with `Noto Sans SC` (`14px`–`15px`, leading `1.65`, max `65ch`).
- **Assay Codes, Measurements & Timestamps:** `JetBrains Mono` (`11px`–`13px`, uppercase `0.08em` tracking, mandatory `font-variant-numeric: tabular-nums` on every clinical value, e.g., `ISO-5 // 99.4%`).
- **Banned Fonts:** `Inter`, all serif fonts, hand-drawn or decorative display fonts.

---

## 4. Hero & Composition Architecture

- **Diagnostic Split Layout:** Asymmetric `1.25fr / 1fr` hero inside `min-h-[100dvh]`. Left zone displays an `ISO-5 // BIO-SAFE 01` micro-tag, razor-clear scientific headline, structured summary, and a single Saline Blue CTA button. Right zone displays a crisp Sterile White diagnostic monitor card framed in `#CFE0EC`, featuring a subtle saline-to-mint calibration graphic, live tabular telemetry cells, and a tiny crimson specimen tag.
- **Hygienic Separation:** Every metric, chart, and label lives inside its own clean bordered zone—zero overlapping text or decorative clutter.

---

## 5. Component Stylings

- **Geometry Standard:** Crisp, controlled technical corners (`4px`–`8px` radius). Never puffy bubbly pills or brutalist zero-radius thick black frames.
- **Buttons:**
  - *Primary:* `#0088CC` fill, `#FFFFFF` medium-bold text, `4px` radius, crisp flat finish. Active translates `1px` downward—no neon blue outer glow.
  - *Secondary:* `#FFFFFF` fill, `1px solid #CFE0EC` border, `#0F2332` ink. Hover tints surface to `#E5F0F7` and sharpens border to `#0088CC`.
- **Cards / Diagnostic Panels:** `#FFFFFF` over `#F1F6FA` grid canvas, `1px solid #CFE0EC` border, `8px` radius, ultra-subtle cool shadow (`0 6px 20px rgba(15, 35, 50, 0.05)`). In high-density lab tables, use crisp `1px` horizontal borders instead of nested cards.
- **Inputs & Forms:** `#FFFFFF` fill, `1px solid #CFE0EC`, `4px` radius, crisp mono label above (`SPECIMEN_ID`). Focus shows a clean `1.5px` `#0088CC` border and subtle `2px` saline halo. Errors render inline below in `#C92A2A`.
- **Status Badges:** Crisp rectangular tags (`4px` radius) — Nominal (`#E6FCF5` / `#087F5B`), Info (`#E5F0F7` / `#0077B3`), Alert (`#FFE3E3` / `#C92A2A`).
- **Loaders:** Clinical horizontal assay progress bar or cool `#E5F0F7` skeletal blocks mirroring exact data-table rows.

---

## 6. Layout & Responsive Principles

- **Measurement Grid Architecture:** `12-column` CSS Grid (`1400px` max-width) aligned to an `8px` spacing scale over the faint `20px` laboratory grid background. Replace generic 3-column marketing cards with diagnostic `2-column` split sheets or structured parameter tables.
- **Mobile Collapse (`< 768px`):** Strictly collapse to single column with `44px` minimum tap targets, scrollable responsive data tables (no page-level horizontal overflow), and `min-h-[100dvh]` sections.

---

## 7. Motion & Interaction Philosophy

- **Calibrated Precision:** Clean, damped spring (`stiffness: 180, damping: 24`, `180ms`–`240ms`). Smooth, sanitary, zero bouncy playfulness.
- **Perpetual Micro-Interactions:** Subtle clinical heartbeat/waveform pulse or calm status LED breathing on active monitoring indicators (`opacity` / `transform` only).
- **Performance:** Laboratory grid background stays on a fixed pseudo-element; animate strictly `transform` and `opacity`.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use warm earthy browns, playful candy colors, or neon cyberpunk purple glows.
- **NEVER** use serif fonts, emojis, `Inter`, or pure `#000000`.
- **NEVER** clutter diagnostic screens with decorative blobs, stock smiling doctor banners, or vague AI buzzwords.
- **NEVER** overuse crimson red for large fills—keep `#C92A2A` surgically rare so alerts retain real clinical urgency.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-cleanroom: #F1F6FA;
  --bg-sterile: #FFFFFF;
  --bg-saline: #E5F0F7;
  --ink-navy: #0F2332;
  --ink-slate: #587285;
  --accent-saline: #0088CC;
  --accent-mint: #12B886;
  --accent-alert: #C92A2A;
  --accent-alert-bg: #FFE3E3;
  --accent-ink: #FFFFFF;
  --border-calibrated: #CFE0EC;

  --font-display: 'Space Grotesk', 'Geist', 'Noto Sans SC', sans-serif;
  --font-body: 'Geist', 'Plus Jakarta Sans', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-panel: 8px;
  --radius-control: 4px;
  --shadow-clinical: 0 6px 20px rgba(15, 35, 50, 0.05);
}
```
