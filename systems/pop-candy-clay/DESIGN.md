# Design System: Pop Candy Clay（糖霜孟菲斯与波普贴纸）

> **Yunn Design Collection · `#07` (Origin `#16`)**
> 奶油粉白底、饱和电蓝、草莓红与鹅黄糖果色，搭配漫画式粗黑描边与实心偏移硬阴影 —— 像可捏的软陶与潮玩盲盒包装。

---

## 1. Visual Theme & Atmosphere

A joyful, tactile, neo-Memphis pop interface brimming with toy-packaging charm and kinetic personality. Soft creamy blush surfaces host **chunky, generously rounded sticker cards framed by `2.5px` comic-ink outlines and solid offset hard shadows**. Saturated Cobalt Blue, Strawberry Pink, and Buttercup Yellow play together like matte polymer clay pieces—energetic, approachable, and deliberately anti-corporate without ever sacrificing crisp readability.

- **Density:** `4 / 10` — Playful Airy (chunky breathing room so thick outlines and offset shadows never crowd)
- **Variance:** `8 / 10` — Sticker Collage Asymmetric (bento compartments, playful pill badges, lively scale variation)
- **Motion:** `8 / 10` — Tactile Pop Spring (bouncy yet controlled rubber-clay squishes and pops)
- **Best Suited For:** Designer toys & collectibles, social & creator apps, gamified learning, consumer lifestyle brands, creative SaaS for Gen-Z teams.

---

## 2. Color Palette & Roles

Creamy confectionary neutrals paired with bold matte-clay pop primaries locked inside crisp comic outlines.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Frosting Blush** | `#FFF2F6` | Primary canvas background — soft warm cream-pink paper |
| **Marshmallow White** | `#FFFFFF` | Primary card & sticker container fill |
| **Buttercream Tint** | `#FFF7CF` | Highlighted panel background, featured callout cards |
| **Electric Pop Blue** | `#2454FF` | Primary interactive accent — main CTAs, active switches, links |
| **Strawberry Candy** | `#FF3B6B` | Secondary pop accent — notifications, likes, vibrant focal chips |
| **Buttercup Sticker** | `#FFD43B` | Badge fill, highlight ribbons, reward/featured tags |
| **Comic Outline Ink** | `#16141E` | Primary typography, `2.5px` outlines, solid `5px 5px 0` hard shadows (never `#000000`) |
| **Plum Slate** | `#575068` | Secondary copy, helper descriptions, muted captions |

**Calibration Rules:**
- Every vibrant colored element (`#2454FF`, `#FF3B6B`, `#FFD43B`) must be grounded by a **`2px`–`2.5px solid #16141E` outline** so the pop colors stay punchy and cohesive rather than looking messy.
- Reserve `#2454FF` strictly for primary user actions so CTAs remain instantly distinguishable from decorative `#FFD43B` / `#FF3B6B` sticker accents.

---

## 3. Typography Rules

- **Display / Headlines:** `Syne` or `Cabinet Grotesk`, paired with `Noto Sans SC` (Weights `700`–`800`). Expressive, wide geometric character with playful confidence (`clamp(2.25rem, 5vw, 4.25rem)`, tracking `-0.02em`, line-height `1.08`).
- **Body Copy:** `Plus Jakarta Sans` or `Satoshi`, paired with `Noto Sans SC` (`15px`, leading `1.65`, max `62ch`). Friendly, crisp, legible.
- **Sticker Tags & Counters:** `JetBrains Mono` (`11px`–`12px`, bold uppercase, tabular numerals).
- **Banned Fonts:** `Inter`, austere traditional serifs (`Times New Roman`, `Georgia`), cold military stencil fonts.

---

## 4. Hero & Composition Architecture

- **Sticker-Pack Asymmetric Split:** `1.25fr / 1fr` layout inside `min-h-[100dvh]`. Left column stacks a Buttercup `#FFD43B` pill sticker (`STICKER POP!`), bold joyful headline, concise copy, and a chunky pill-shaped `#2454FF` CTA button with a solid `3px 3px 0 #16141E` shadow. Right column presents a Marshmallow White collector card (`22px` radius, `2.5px` ink border, `6px 6px 0 #16141E` shadow) displaying bold geometric clay circles/pills and playful live KPI counters.
- **No Overlapping Slop:** Keep sticker elements cleanly arranged in explicit spatial cells without obscuring text legibility.

---

## 5. Component Stylings

- **Geometry Standard:** Generously chunky rounded corners (`22px` cards, `14px` inputs, `999px` pill buttons and chips) combined with thick `2px`–`2.5px solid #16141E` ink outlines.
- **Buttons:**
  - *Primary:* `#2454FF` pill (`999px`), `#FFFFFF` bold text, `2px solid #16141E`, `3px 3px 0 #16141E` shadow. Hover pops upward `translate(-1px, -1px)` (`4px 4px 0`); active squishes down `translate(2px, 2px)` (`1px 1px 0`).
  - *Secondary:* `#FFFFFF` or `#FFD43B` pill, `#16141E` bold text, `2px solid #16141E`, `3px 3px 0 #16141E`.
- **Cards / Containers:** `#FFFFFF` or `#FFF7CF`, `22px` radius, `2.5px solid #16141E`, `5px 5px 0 #16141E` offset shadow.
- **Inputs & Forms:** `#FFFFFF`, `12px` radius, `2px solid #16141E`, bold label above. Focus adds a `3px 3px 0 #2454FF` offset shadow and crisp outline.
- **Badges / Tags:** `#FFD43B` or `#FF3B6B` pill chips with `1.5px solid #16141E` border.
- **Loaders:** Three bouncy outlined clay dots (`#2454FF`, `#FF3B6B`, `#FFD43B`) or outlined rounded skeleton capsules.

---

## 6. Layout & Responsive Principles

- **Asymmetric Sticker Bento:** Use CSS Grid (`1360px` max-width) with varied card proportions (`2fr 1fr`, `1fr 1.6fr`) instead of generic 3-equal-width SaaS rows.
- **Mobile Collapse (`< 768px`):** Collapse cleanly to single column, keep generous `16px`–`20px` outer padding so `5px` offset shadows never clip or trigger horizontal scroll, and enforce `44px+` chunky touch targets.

---

## 7. Motion & Interaction Philosophy

- **Tactile Clay Spring:** Lively spring physics (`stiffness: 240, damping: 16`) that delivers a cheerful tactile pop without feeling sloppy.
- **Interactive Tactility:** Buttons and sticker chips respond immediately on press with physical shadow compression (`translate(2px, 2px)`).
- **Staggered Cascade:** Bento sticker cards pop into view sequentially (`65ms` stagger, `scale(0.96) -> 1`, `opacity: 0 -> 1`). GPU-accelerated `transform` & `opacity` only.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use soft blurry drop shadows or muted grey hairline borders—thick ink outlines (`#16141E`) and hard shadows are the entire soul of this style.
- **NEVER** apply moody dark-mode neon gradients or glassmorphic blur overlays.
- **NEVER** use raw OS emojis as UI icons—draw crisp outlined vector icons with `2px` strokes matching `#16141E`.
- **NEVER** use `Inter`, pure `#000000`, generic corporate stock photos, or stiff enterprise buzzwords.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-frosting: #FFF2F6;
  --bg-card: #FFFFFF;
  --bg-butter: #FFF7CF;
  --ink-comic: #16141E;
  --ink-muted: #575068;
  --pop-blue: #2454FF;
  --pop-strawberry: #FF3B6B;
  --pop-yellow: #FFD43B;
  --accent-ink: #FFFFFF;

  --font-display: 'Syne', 'Cabinet Grotesk', 'Noto Sans SC', sans-serif;
  --font-body: 'Plus Jakarta Sans', 'Satoshi', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-card: 22px;
  --radius-input: 12px;
  --radius-pill: 999px;
  --border-comic: 2.5px solid #16141E;
  --shadow-pop-sm: 3px 3px 0px #16141E;
  --shadow-pop-lg: 5px 5px 0px #16141E;
}
```
