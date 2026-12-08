# Design System: Dunhuang Mineral（敦煌矿物颜料与风沙）

> **Yunn Design Collection · `#10` (Origin `#24`)**
> 取色于莫高窟千年壁画天然矿物颜料 —— 风化沙岩米、石青蓝、孔雀石绿、氧化朱砂与风化残金，厚重、颗粒感与恢弘东方色彩张力。

---

## 1. Visual Theme & Atmosphere

A deeply textured, culturally resonant editorial design system drawn from the weathered earthen murals and crushed mineral pigments of the Mogao Caves in Dunhuang. Rather than glossy digital lacquer or cliché red-and-gold chinoiserie, the palette honors **sun-dried sandstone neutrals anchored by matte mineral pigments: Azurite Blue, Malachite Green, Oxidized Cinnabar, and Antique Gold Leaf**. Subtle fine-grain mineral speckles and classic serif typography imbue every screen with historic gravitas, tactile craft, and majestic calm.

- **Density:** `4 / 10` — Scroll & Exhibition Airy (generous sandstone margins letting rich mineral accents breathe)
- **Variance:** `7 / 10` — Narrative Editorial Asymmetric (horizontal scroll rhythms, offset caption margins, balanced ceremonial framing)
- **Motion:** `4 / 10` — Unfurling Scroll (unhurried, dignified transitions evoking silk scrolls and shifting desert light)
- **Best Suited For:** Cultural & museum digital exhibitions, heritage/craft brands, narrative game websites, literary & arts platforms, Eastern luxury storytelling.

---

## 2. Color Palette & Roles

Natural matte mineral pigments calibrated to weathered sandstone—never neon, never plastic-glossy.

| Descriptive Name | Hex Code | Functional Role |
| :--- | :--- | :--- |
| **Weathered Sandstone** | `#E7DAC2` | Primary canvas background — sun-cured earthen plaster wall |
| **Warm Hemp Parchment** | `#F1E6D2` | Elevated card & reading panel fill — lighter mineral-washed surface |
| **Desert Silt** | `#DCC9A8` | Secondary inset containers, subtle callout bands, recessed borders |
| **Mineral Azurite** | `#1D5A7A` | Primary interactive accent — main CTAs, active navigation, primary links |
| **Oxidized Cinnabar** | `#B8422B` | Ceremonial highlight accent — seal stamps, key editorial callouts, alert markers |
| **Malachite Green** | `#2D7A64` | Secondary mineral pigment — status tags, botanical/archival accents |
| **Antique Gold Leaf** | `#C49A3A` | Subtle decorative hairline borders, numeral highlights, fine mineral speckles |
| **Burnt Umber Ink** | `#2A1D14` | Primary display and body typography — rich dark earthen ink (never `#000000`) |
| **Loess Shadow** | `#6C533E` | Secondary captions, annotations, historical metadata |

**Calibration Rules:**
- **Sandstone Dominance:** Keep 70%+ of the viewport in Weathered Sandstone (`#E7DAC2`) and Warm Hemp Parchment (`#F1E6D2`). Mineral pigments (`#1D5A7A`, `#B8422B`, `#2D7A64`, `#C49A3A`) act as deliberate mural strokes—never flood the entire screen with heavy saturated fills simultaneously.
- Use subtle gold-dust grain (`radial-gradient(rgba(196,154,58,0.14) 1px, transparent 1px)` at `14px`) on a fixed background pseudo-element to evoke mineral plaster texture.

---

## 3. Typography Rules

- **Display / Mural Headings:** `Noto Serif SC` paired with `Playfair Display` or `Fraunces` (Weights `600`–`700`). Dignified calligraphic proportion (`clamp(2.25rem, 4.8vw, 4.25rem)`, line-height `1.14`, slight positive tracking `0.02em` for Chinese characters).
- **Body Copy:** `Noto Sans SC` paired with `Plus Jakarta Sans` (`15px`, relaxed leading `1.75`, max `62ch`) so long cultural narratives remain crisp and effortless on screens.
- **Archival Indices / Cave Numbers:** `IBM Plex Mono` (`11px`–`12px`, uppercase `0.12em` tracking, tabular numerals, e.g., `CAVE 220 // PIGMENT SPEC`).
- **Banned Fonts:** `Inter`, generic system defaults (`SimSun`/`Times New Roman` without editorial calibration), sci-fi techno display fonts.

---

## 4. Hero & Composition Architecture

- **Mural-Band Asymmetric Split:** Inside `min-h-[100dvh]`, pair a dignified left-aligned serif narrative column (`56%`) with a framed mineral pigment composition (`44%`) inspired by Dunhuang mural bands (layered Azurite, Malachite, Antique Gold, and Oxidized Cinnabar strips framed in a fine `#9C7426` double-line border).
- **Seal & Index Accents:** Small square Oxidized Cinnabar seal tags (`2px` radius) serve as quiet visual punctuation—never giant cheesy dragon watermarks or blurred stock overlays.

---

## 5. Component Stylings

- **Geometry Standard:** Refined architectural corners (`3px`–`6px` radius) bordered by crisp `1px`–`1.5px` earthen/gold-ochre lines (`rgba(74, 48, 28, 0.26)`).
- **Buttons:**
  - *Primary:* Solid Mineral Azurite (`#1D5A7A`) fill, `#F9F2E4` warm cream label, `3px` radius, fine `1px solid #16445C` edge. Active translates `1px` down cleanly.
  - *Secondary:* Warm Hemp Parchment (`#F1E6D2`) fill, `1.5px solid #9C7426` antique gold border, `#2A1D14` text. Hover deepens fill to `#DCC9A8`.
- **Cards / Archival Plates:** `#F1E6D2` fill, `1.5px solid rgba(74, 48, 28, 0.24)`, subtle warm-umber depth shadow (`0 10px 28px rgba(66, 42, 20, 0.12)`). Optional `3px` top mineral pigment accent stripe (`#1D5A7A` or `#B8422B`).
- **Inputs & Forms:** `#F1E6D2` surface, `1.5px solid rgba(74, 48, 28, 0.28)`, clear serif or mono label above. Focus borders shift cleanly to Mineral Azurite (`#1D5A7A`).
- **Badges / Stamps:** Square-edged mineral stamps (`3px` radius) in Oxidized Cinnabar (`#B8422B`), Malachite (`#2D7A64`), or Antique Gold outline.
- **Loaders:** Warm Desert Silt (`#DCC9A8`) skeletal plates with a gentle antique-gold shimmer—never bright blue Material spinners.

---

## 6. Layout & Responsive Principles

- **Editorial Exhibition Grid:** `12-column` CSS Grid (`1340px` max-width) favoring asymmetric museum-plate layouts (`7 / 5`, `4 / 8`) and horizontal exhibition galleries rather than generic 3-column SaaS feature cards.
- **Mobile Collapse (`< 768px`):** Stack cleanly into single-column archival scrolls with generous `20px` side padding, `44px` minimum touch targets, and zero horizontal overflow.

---

## 7. Motion & Interaction Philosophy

- **Unfurling Scroll Physics:** Dignified, smooth spring (`stiffness: 95, damping: 22`, `360ms`–`520ms`). Movement should feel calm and ceremonial—never jittery.
- **Staggered Reveal:** Archival plates fade and rise gently (`translateY(14px) -> 0`, `75ms` cascade).
- **Performance:** Animate strictly `transform` and `opacity`; mineral speckle texture lives on a fixed non-repainting pseudo-element.

---

## 8. Anti-Patterns (Strictly Banned)

- **NEVER** use glossy metallic CSS gradients, bright neon cyan/magenta, or plastic-looking gold gradients—keep all mineral pigments matte, weathered, and organic.
- **NEVER** resort to cliché festive red-and-bright-yellow banners or kitschy clip-art clouds.
- **NEVER** use cool bluish-grey UI backgrounds, `Inter`, emojis, or pure `#000000`.
- **NEVER** write generic Silicon Valley SaaS buzzwords in an archival/cultural aesthetic.

---

## 9. Ready-to-Use Tokens (CSS Variables)

```css
:root {
  --bg-sandstone: #E7DAC2;
  --bg-parchment: #F1E6D2;
  --bg-silt: #DCC9A8;
  --ink-umber: #2A1D14;
  --ink-loess: #6C533E;
  --pigment-azurite: #1D5A7A;
  --pigment-cinnabar: #B8422B;
  --pigment-malachite: #2D7A64;
  --pigment-gold: #C49A3A;
  --accent-ink: #F9F2E4;
  --border-earthen: rgba(74, 48, 28, 0.26);

  --font-display: 'Noto Serif SC', 'Playfair Display', 'Fraunces', serif;
  --font-body: 'Noto Sans SC', 'Plus Jakarta Sans', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;

  --radius-plate: 6px;
  --radius-control: 3px;
  --shadow-mural: 0 10px 28px rgba(66, 42, 20, 0.13);
}
```
