# Design System: Acid Swiss Neo-Brutal（酸性瑞士海报）

> **Yunn Design Collection · `#06` (Origin `#15`)**
> 高电压荧光黄绿铺底、超粗瑞士国际主义排版、纯白反相卡片与电光紫硬撞 —— 极客音乐节、黑客松与先锋工作室的高压冲击美学。

---

## 1. Visual Theme & Atmosphere

An unapologetically high-voltage, confrontational Swiss-brutalist system engineered to seize attention within 0.2 seconds. The viewport opens with a blinding **Acid Chartreuse (`#D7FF00`)** canvas cut by thick jet-charcoal structural rules, stark white Swiss typography blocks, high-contrast inverted black stamps, and sharp **Electric Violet (`#6C1AFF`)** command triggers. Zero gentleness, zero polite corporate pastel—pure typographic dominance and kinetic adrenaline.

- **Density:** `6 / 10` — Poster Tension (tight brutalist grid framing oversized grotesque headlines)
- **Variance:** `9 / 10` — High-Voltage Asymmetric (oversized typographic banners colliding with inverted metadata boxes)
- **Motion:** `7 / 10` — Kinetic Strobe-Free Snap (razor-fast mechanical slams, continuous marquee tickers, instant hover inversions)
- **Best Suited For:** Hackathons, avant-garde design studios, music festivals, disruptive developer/AI launches, experimental creative tools.

---

## 2. Color Palette & Roles

Extreme contrast architecture built on Acid Chartreuse + Stark White + Jet Charcoal + Electric Violet. Never dilute with soft greys or blurred glows.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Acid Chartreuse** | `#D7FF00` | Primary full-bleed background canvas — unmistakable high-voltage identity |
| **Stark Swiss White** | `#FFFFFF` | Primary card and readable content container fill |
| **Jet Charcoal** | `#0A0A0A` | Primary typography, `2.5px` borders, inverted pill badges, hard `7px` offset shadows (never pure `#000000`) |
| **Electric Violet** | `#6C1AFF` | High-contrast action accent — primary CTA buttons, featured highlight bands, focus states |
| **Dark Asphalt** | `#262626` | Secondary body copy inside white content blocks |
| **Signal White** | `#FAFAFA` | Text inside `#0A0A0A` and `#6C1AFF` solid blocks |

**Calibration Rules:**
- Long-form reading sections MUST live inside `#FFFFFF` containers framed by `2.5px solid #0A0A0A` borders so `#D7FF00` energizes the margins without tiring the reader's eyes.
- Electric Violet (`#6C1AFF`) is strictly flat and solid—**never** add blurry purple neon drop-shadows or glossy SaaS gradients.

---

## 3. Typography Rules

- **Display / Poster Headlines:** `Archivo Black` or `Syne`, paired with `Noto Sans SC` (Weight `900`). Ultra-tight tracking (`-0.04em`), compressed line-height (`0.98`–`1.04`), bold uppercase Latin headlines (`clamp(2.75rem, 6.5vw, 5.5rem)`).
- **Body & Interface Text:** `Space Grotesk`, paired with `Noto Sans SC` (`14.5px`–`15.5px`, leading `1.58`, max `62ch`).
- **System Labels / Badges / Marquee:** `JetBrains Mono` (`11px`–`12px`, bold uppercase, `0.1em` tracking, tabular numerals).
- **Banned Fonts:** `Inter`, delicate serifs, thin hairline fonts (`weight < 400`), decorative scripts.

---

## 4. Hero & Composition Architecture

- **Swiss Poster Split:** Asymmetric `1.4fr / 0.85fr` brutalist layout inside `min-h-[100dvh]`. Left panel showcases an oversized ultra-bold headline directly over `#D7FF00` (or locked inside a massive `#FFFFFF` card with `7px 7px 0 #0A0A0A` shadow), paired with an inverted `#0A0A0A` pill tag (`MAX VOLTAGE // 06`) and a single `#6C1AFF` CTA block. Right panel houses a stark white spec card topped with a diagonal hazard-stripe header (`#0A0A0A` / `#6C1AFF` / `#D7FF00`).
- **Zero Softness:** Never overlay translucent glass cards or blurred shapes on the hero.

---

## 5. Component Stylings

- **Geometry Standard:** Strict `0px` corner radius across every component. Sharp brutalist edges only.
- **Buttons:**
  - *Primary:* Solid `#6C1AFF` fill, `#FFFFFF` heavy uppercase text, `2.5px solid #0A0A0A` border, `4px 4px 0 #0A0A0A` hard shadow. Hover inverts to `#0A0A0A` fill with `#D7FF00` text; active translates `(3px, 3px)`.
  - *Secondary:* `#D7FF00` fill, `#0A0A0A` bold text, `2.5px solid #0A0A0A`.
- **Cards / Panels:** `#FFFFFF` background, `2.5px solid #0A0A0A` border, `7px 7px 0 #0A0A0A` hard offset shadow.
- **Badges / Chips:** Polarity-inverted `#0A0A0A` fill with `#D7FF00` monospace text—instant poster sticker readability.
- **Inputs & Forms:** `#FFFFFF` box, `2.5px solid #0A0A0A`, heavy uppercase label above. Focus applies `4px 4px 0 #6C1AFF` hard offset shadow.
- **Loaders:** Stepped solid-block progress bar (`#0A0A0A` blocks filling inside a `#FFFFFF` frame) or hard-edged diagonal stripe bar.

---

## 6. Layout & Responsive Principles

- **Swiss Structural Grid:** Rigid `12-column` CSS Grid (`1400px` max-width) with thick `2.5px` dividers and dramatic asymmetric splits (`8 / 4`, `5 / 7`). Ban polite 3-equal-column SaaS feature cards.
- **Mobile Collapse (`< 768px`):** Stack into full-width brutalist blocks, clamp hard shadows to `4px 4px 0`, enforce `44px` minimum tap targets, and verify zero horizontal overflow.

---

## 7. Motion & Interaction Philosophy

- **Snap-Slam Physics:** Ultra-responsive spring (`stiffness: 300, damping: 26`, `120ms`–`180ms`). Zero soft ease-in-out drifting.
- **Perpetual Micro-Interactions:** Continuous smooth horizontal marquee strip (`translateX` GPU loop) carrying bold Swiss metadata along section seams.
- **Performance:** Only `transform` and `opacity`; no repainted blurs or box-shadow blur animations.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** add purple neon outer glows (`box-shadow: 0 0 25px #6C1AFF`) — shadows must always be flat, solid, and `#0A0A0A`.
- **NEVER** soften corners into friendly pills (`border-radius: 16px+`) or apply glassmorphism blur.
- **NEVER** put long multi-paragraph prose directly on `#D7FF00` without a `#FFFFFF` container.
- **NEVER** use `Inter`, emojis, pure `#000000`, generic corporate stock imagery, or soft AI clichés.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-acid: #D7FF00;
  --bg-card: #FFFFFF;
  --ink-primary: #0A0A0A;
  --ink-secondary: #262626;
  --accent-violet: #6C1AFF;
  --accent-ink: #FFFFFF;
  --chip-bg: #0A0A0A;
  --chip-ink: #D7FF00;

  --font-display: 'Archivo Black', 'Syne', 'Noto Sans SC', sans-serif;
  --font-body: 'Space Grotesk', 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  --radius-none: 0px;
  --border-brutal: 2.5px solid #0A0A0A;
  --shadow-brutal-sm: 4px 4px 0px #0A0A0A;
  --shadow-brutal-lg: 7px 7px 0px #0A0A0A;
}
```
