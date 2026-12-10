# Design System: Linear Graphite Dark（深石墨高光暗调）

> **Yunn Design Collection · `#14`**
> 汲取现代精密生产力工具（Linear）的极静暗黑哲学 —— 微冷深石墨灰底、顶边 1px 微弱高光描边、低光晕冷银文字与丝滑安静的长期工作体验。

---

## 1. Visual Theme & Atmosphere

A whisper-quiet, ultra-refined dark graphite workspace built for deep focus and prolonged daily use. Softer and more dimensional than stark pure-black void themes, every surface is machined from **cool dark graphite tones (`#08090A` → `#141518` → `#1C1E22`) kissed along the top edge by a razor-thin `1px` specular sheen (`rgba(255,255,255,0.07)`)**. Typography stays crisp and glare-free, while color is withheld down to micro-status indicators—creating a serene, high-craft digital instrument.

- **Density:** `6 / 10` — Focused Workspace Balanced (structured list clarity without cockpit clutter)
- **Variance:** `5 / 10` — Clean Asymmetric Modular (purposeful split panels, keyboard-first list rhythm)
- **Motion:** `5 / 10` — Silky Damped Precision (fluid spring physics, zero bouncy distraction)
- **Best Suited For:** Issue trackers, productivity & engineering workspaces, AI agent interfaces, desktop-class web apps, dark-mode SaaS products.

---

## 2. Color Palette & Roles

Cool-tinted dark graphite neutrals calibrated for zero eye halation and effortless multi-hour legibility.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Deep Graphite Canvas** | `#08090A` | Primary application background — calm cool-black base (never `#000000`) |
| **Subtle Recess** | `#0F1012` | Secondary canvas bands, sidebar wells, input backgrounds |
| **Machined Panel** | `#141518` | Primary surface cards, modal sheets, interactive windows |
| **Hover Graphite** | `#1C1E22` | Active list rows, hovered secondary controls, subtle pills |
| **Glass Hairline** | `rgba(255, 255, 255, 0.08)` | Ultra-delicate `1px` panel edges and horizontal list rules |
| **Active Rim** | `rgba(255, 255, 255, 0.16)` | Hovered borders and focused interactive perimeters |
| **Dim Label** | `#62666D` | Keyboard shortcuts (`⌘ K`), timestamps, subtle placeholders |
| **Cool Silver Body** | `#8A8F98` | Secondary descriptions, long-form copy, metadata |
| **Crisp Alabaster** | `#F7F8F8` | Primary headlines, active text, inverted primary CTA fills |
| **Micro Indigo Dot** | `#5E6AD2` | Strictly `< 1%` tiny active/in-progress status indicator only |

**Calibration Rules:**
- **Top-Edge Specular Sheen:** Elevated panels gain subtle physical presence from `inset 0 1px 0 rgba(255,255,255,0.07)` rather than thick bright borders or colored glows.
- Keep `#5E6AD2` strictly as a micro-dot or subtle status badge—never flood primary hero buttons or page headers with purple gradients.

---

## 3. Typography Rules

- **Display / Headings:** `Geist` paired with `Noto Sans SC` (Weights `500`–`600`). Refined, controlled scale (`clamp(2.1rem, 4.8vw, 3.6rem)`), tight tracking (`-0.03em`), line-height `1.1`. Authority comes from restraint, not shouting font weight.
- **Body & Workspace Text:** `Geist` paired with `Noto Sans SC` (`14.5px`–`15.5px`, leading `1.68`, max `64ch`, rendered in `#8A8F98`).
- **IDs / Shortcuts / Metrics:** `Geist Mono` (`11.5px`–`12.5px`, tabular numerals, crisp `kbd` badges).
- **Banned Fonts:** `Inter`, traditional serifs, heavy brutalist block fonts.

---

## 4. Hero & Composition Architecture

- **Quiet Asymmetric Product Hero:** Left-aligned editorial introduction (`55%`) paired with a tactile `#141518` workspace window mockup (`45%`) featuring a `1px` top specular rim, calm hairline list rows, keyboard shortcut hints (`⌘ K`), and crisp active status dots.
- **No Visual Fireworks:** Ban glowing neon spotlights, floating 3D spheres, or decorative gradient fog behind the hero headline.

---

## 5. Component Stylings

- **Geometry Standard:** Smooth precision corners (`6px` small controls, `10px` panels/buttons, `14px` primary app frames).
- **Buttons:**
  - *Primary:* Solid `#F7F8F8` fill, `#08090A` medium text (`500`), `8px` radius, `44px` height. Hover eases to `#E0E2E5`; active translates `1px` down.
  - *Secondary:* `#141518` fill, `1px solid rgba(255,255,255,0.1)`, `#F7F8F8` text, top specular rim (`inset 0 1px 0 rgba(255,255,255,0.07)`). Hover brightens to `#1C1E22`.
- **Cards & Panels:** `#141518` fill, `1px solid rgba(255,255,255,0.08)`, `10px`–`14px` radius, `inset 0 1px 0 rgba(255,255,255,0.07), 0 12px 32px rgba(0,0,0,0.45)`. In dense lists, rely on `1px` `rgba(255,255,255,0.06)` dividers without nested cards.
- **Inputs & Command Bars:** `#0F1012` recessed fill, `1px solid rgba(255,255,255,0.1)`, `8px` radius, clear label above. Focus raises border opacity cleanly to `rgba(255,255,255,0.32)`.
- **Loaders:** Quiet `#1C1E22` rounded skeletal strips with slow horizontal luminance sheen.

---

## 6. Layout & Responsive Principles

- **Structured Workspace Grid:** CSS Grid (`1160px`–`1320px` max-width) favoring asymmetric `60 / 40` splits and clean horizontal list views. Ban generic 3-equal-column glowing marketing cards.
- **Mobile Collapse (`< 768px`):** Single-column collapse, `44px` minimum tap targets, `min-h-[100dvh]`, zero horizontal overflow.

---

## 7. Motion & Interaction Philosophy

- **Silky Precision Spring:** Refined spring (`stiffness: 190, damping: 26`, `160ms`–`240ms`). Every hover, modal open, and row selection feels instantaneous and frictionless.
- **Performance:** Exclusively GPU `transform` and `opacity`.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** saturate dark panels with glowing purple/pink radial spotlights or cheap neon drop shadows.
- **NEVER** use pure `#000000` flat backgrounds or bright `#FFFFFF` borders that feel harsh and amateurish.
- **NEVER** use `Inter`, emojis, heavy serif headings, or inflated AI marketing copy.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-graphite: #08090A;
  --bg-recess: #0F1012;
  --bg-panel: #141518;
  --bg-hover: #1C1E22;
  --ink-primary: #F7F8F8;
  --ink-secondary: #8A8F98;
  --ink-muted: #62666D;
  --border-glass: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.16);
  --btn-bg: #F7F8F8;
  --btn-ink: #08090A;
  --accent-dot: #5E6AD2;

  --font-display: 'Geist', 'Noto Sans SC', sans-serif;
  --font-body: 'Geist', 'Noto Sans SC', sans-serif;
  --font-mono: 'Geist Mono', monospace;

  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --shadow-panel: inset 0 1px 0 rgba(255, 255, 255, 0.07), 0 12px 32px rgba(0, 0, 0, 0.45);
}
```
