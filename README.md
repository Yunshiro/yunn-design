<p align="center">
  <img src="./preview/assets/banner.svg" alt="Yunn Design — Curated DESIGN.md Systems" width="100%" />
</p>

<h1 align="center">Yunn Design</h1>

<p align="center">
  <strong>持续更新的高辨识度、反模板化语义化 <code>DESIGN.md</code> 设计系统合集</strong><br />
  为 AI 编程/设计代理（Antigravity、Google Stitch、Cursor、Claude Code、Codex）与前端工程团队打造的视觉真理源。
</p>

<p align="center">
  <a href="#visual-showcase">视觉预览</a> ·
  <a href="#quick-index">风格速查表</a> ·
  <a href="#interactive-preview">本地交互预览</a> ·
  <a href="#how-to-use">使用方式</a> ·
  <a href="./LICENSE">MIT License</a>
</p>

---

## 为什么做 Yunn Design？

大多数 AI 生成的界面容易陷入同质化（千篇一律的紫蓝渐变、模糊毛玻璃、`Inter` 字体、三列均分卡片）。**Yunn Design** 是一个持续更新的设计系统仓库，不断收录视觉跨度大、气质鲜明的独立风格，每一套都以标准化的语义文档 `DESIGN.md` 编写，完整定义了：

- **视觉氛围与密度标尺**（Density / Variance / Motion 量化刻度）
- **经过对比度校准的色板与语义角色**（附精确 Hex 与 CSS Variables）
- **高辨识度排印体系**（明确字体搭配、缩放比例与禁用字体清单）
- **Hero 构图、组件行为、响应式布局与动效物理参数**
- **显式 Anti-Patterns（禁用项）**，防止 AI 代理退回平庸默认样式

---

<a id="visual-showcase"></a>
## 视觉预览（Visual Showcase）

> 以下预览图均由纯矢量 SVG 渲染，可直接在本 README 中查看每套系统的配色、表面质感、圆角几何与组件气质；**点击任意预览图或标题即可跳转阅读完整 `DESIGN.md`**。本合集将持续扩充新的视觉方向。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/adobe-brutalism/DESIGN.md">
        <img src="./preview/assets/adobe-brutalism.svg" alt="01 Adobe Brutalism Preview" width="100%" />
      </a>
      <br />
      <strong>01 · <a href="./systems/adobe-brutalism/DESIGN.md">沙漠陶土与正午白 (Adobe Brutalism)</a></strong><br />
      <sub>烈日石灰白、赭石赤陶与无模糊焦褐硬投影，墨西哥建筑大师式的强光影与体量感。</sub><br />
      <code>#F6EFE4</code> <code>#ECDEC9</code> <code>#C8582E</code> <code>#6D7F63</code> <code>#3A2014</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/dieter-rams-functional/DESIGN.md">
        <img src="./preview/assets/dieter-rams-functional.svg" alt="02 Dieter Rams Functional Preview" width="100%" />
      </a>
      <br />
      <strong>02 · <a href="./systems/dieter-rams-functional/DESIGN.md">博朗工业与橙色指示灯 (Dieter Rams Functional)</a></strong><br />
      <sub>哑光浅灰机身、扬声器孔阵与唯一信号橙按键，“少，却更好”的德系精密秩序。</sub><br />
      <code>#E5E6E8</code> <code>#F2F3F4</code> <code>#EA5413</code> <code>#141517</code> <code>#5C616A</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/aerospace-stealth/DESIGN.md">
        <img src="./preview/assets/aerospace-stealth.svg" alt="03 Aerospace Stealth Preview" width="100%" />
      </a>
      <br />
      <strong>03 · <a href="./systems/aerospace-stealth/DESIGN.md">裸露钛金属与碳纤维 (Aerospace Stealth)</a></strong><br />
      <sub>斜纹哑光碳黑、拉丝喷砂钛灰与航空警示红，零霓虹污染的冷峻精密暗黑美学。</sub><br />
      <code>#101215</code> <code>#181B20</code> <code>#E63946</code> <code>#9BA5B1</code> <code>#EEF1F5</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/thermal-receipt/DESIGN.md">
        <img src="./preview/assets/thermal-receipt.svg" alt="04 Thermal Receipt Preview" width="100%" />
      </a>
      <br />
      <strong>04 · <a href="./systems/thermal-receipt/DESIGN.md">电子墨水与热敏小票 (Thermal Receipt)</a></strong><br />
      <sub>零色相热敏纸灰白、虚线撕纸边框、等宽账单排版与条形码，极度轻量的极客单据风。</sub><br />
      <code>#F1F2EE</code> <code>#FAFBF8</code> <code>#E7E8E3</code> <code>#555752</code> <code>#111111</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/bauhaus-primary/DESIGN.md">
        <img src="./preview/assets/bauhaus-primary.svg" alt="05 Bauhaus Primary Preview" width="100%" />
      </a>
      <br />
      <strong>05 · <a href="./systems/bauhaus-primary/DESIGN.md">包豪斯原色拼贴 (Bauhaus Primary)</a></strong><br />
      <sub>暖画布底、粗黑结构网格线与钴蓝 / 镉黄 / 铅丹三原色几何碰撞的先锋海报感。</sub><br />
      <code>#F4F1EA</code> <code>#1246A8</code> <code>#F2C200</code> <code>#D92B2B</code> <code>#111111</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/acid-swiss-neo-brutal/DESIGN.md">
        <img src="./preview/assets/acid-swiss-neo-brutal.svg" alt="06 Acid Swiss Neo-Brutal Preview" width="100%" />
      </a>
      <br />
      <strong>06 · <a href="./systems/acid-swiss-neo-brutal/DESIGN.md">酸性瑞士海报 (Acid Swiss Neo-Brutal)</a></strong><br />
      <sub>高电压荧光黄绿铺底、超粗瑞士无衬线、纯黑反相标签与电光紫硬撞的极客视觉冲击。</sub><br />
      <code>#D7FF00</code> <code>#6C1AFF</code> <code>#0A0A0A</code> <code>#FFFFFF</code> <code>#262626</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/pop-candy-clay/DESIGN.md">
        <img src="./preview/assets/pop-candy-clay.svg" alt="07 Pop Candy Clay Preview" width="100%" />
      </a>
      <br />
      <strong>07 · <a href="./systems/pop-candy-clay/DESIGN.md">糖霜孟菲斯与波普贴纸 (Pop Candy Clay)</a></strong><br />
      <sub>奶油粉白底、粗黑漫画描边与实心偏移硬阴影，像可捏的软陶与潮玩包装般轻快跳跃。</sub><br />
      <code>#FFF2F6</code> <code>#2454FF</code> <code>#FF3B6B</code> <code>#FFD43B</code> <code>#16141E</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/tadao-ando-concrete/DESIGN.md">
        <img src="./preview/assets/tadao-ando-concrete.svg" alt="08 Tadao Ando Concrete Preview" width="100%" />
      </a>
      <br />
      <strong>08 · <a href="./systems/tadao-ando-concrete/DESIGN.md">清水混凝土与天光 (Tadao Ando Concrete)</a></strong><br />
      <sub>冷暖水泥灰层级、模板拉杆孔阵与一束切割空间的纯白天光，呈现极简建筑的静谧秩序。</sub><br />
      <code>#D4D3CE</code> <code>#DFDED9</code> <code>#FFFFFF</code> <code>#6E6D69</code> <code>#1C1C1A</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/clinical-sterile-lab/DESIGN.md">
        <img src="./preview/assets/clinical-sterile-lab.svg" alt="09 Clinical Sterile Lab Preview" width="100%" />
      </a>
      <br />
      <strong>09 · <a href="./systems/clinical-sterile-lab/DESIGN.md">医院无菌实验室 (Clinical Sterile Lab)</a></strong><br />
      <sub>医用冷白网格底、生理盐水蓝、消毒薄荷绿与极克制的生物警示红标，洁净理性的科研感。</sub><br />
      <code>#F1F6FA</code> <code>#0088CC</code> <code>#12B886</code> <code>#C92A2A</code> <code>#0F2332</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/dunhuang-mineral/DESIGN.md">
        <img src="./preview/assets/dunhuang-mineral.svg" alt="10 Dunhuang Mineral Preview" width="100%" />
      </a>
      <br />
      <strong>10 · <a href="./systems/dunhuang-mineral/DESIGN.md">敦煌矿物颜料与风沙 (Dunhuang Mineral)</a></strong><br />
      <sub>风化沙岩米、石青蓝、孔雀石绿、氧化朱砂与残金，天然哑光矿物肌理与恢弘东方色彩。</sub><br />
      <code>#E7DAC2</code> <code>#1D5A7A</code> <code>#2D7A64</code> <code>#B8422B</code> <code>#C49A3A</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/vercel-geist-light/DESIGN.md">
        <img src="./preview/assets/vercel-geist-light.svg" alt="11 Vercel Geist Light Preview" width="100%" />
      </a>
      <br />
      <strong>11 · <a href="./systems/vercel-geist-light/DESIGN.md">精密黑白网格 (Vercel Geist Light)</a></strong><br />
      <sub>纯净白底、6 级精密中性灰阶、1px 十字交叉结构线与负字距无衬线排印，极致干净的现代极客感。</sub><br />
      <code>#FFFFFF</code> <code>#FAFAFA</code> <code>#EAEAEA</code> <code>#666666</code> <code>#171717</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/notion-clean-light/DESIGN.md">
        <img src="./preview/assets/notion-clean-light.svg" alt="12 Notion Clean Light Preview" width="100%" />
      </a>
      <br />
      <strong>12 · <a href="./systems/notion-clean-light/DESIGN.md">温润纸感黑白 (Notion Clean Light)</a></strong><br />
      <sub>纯净白底配微暖 1% 石灰灰面、柔和圆角与敦实炭黑，通透亲和、久读零压迫的知识工作台质感。</sub><br />
      <code>#FFFFFF</code> <code>#F7F7F5</code> <code>#EFEFED</code> <code>#615D59</code> <code>#191918</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./systems/vercel-geist-dark/DESIGN.md">
        <img src="./preview/assets/vercel-geist-dark.svg" alt="13 Vercel Geist Dark Preview" width="100%" />
      </a>
      <br />
      <strong>13 · <a href="./systems/vercel-geist-dark/DESIGN.md">黑曜微光网格 (Vercel Geist Dark)</a></strong><br />
      <sub>深黑曜底面、1px 半透微光白线与十字锚点、防眩光柔白字与纯白反相按钮，零霓虹暗黑标杆。</sub><br />
      <code>#0A0A0A</code> <code>#111111</code> <code>#262626</code> <code>#888888</code> <code>#EDEDED</code>
    </td>
    <td width="50%" valign="top">
      <a href="./systems/linear-graphite-dark/DESIGN.md">
        <img src="./preview/assets/linear-graphite-dark.svg" alt="14 Linear Graphite Dark Preview" width="100%" />
      </a>
      <br />
      <strong>14 · <a href="./systems/linear-graphite-dark/DESIGN.md">深石墨高光暗调 (Linear Graphite Dark)</a></strong><br />
      <sub>微冷深石墨底、顶边 1px 玻璃高光描边与低光晕冷银文字，专为长时间深度工作打磨的极静暗调。</sub><br />
      <code>#08090A</code> <code>#141518</code> <code>#222429</code> <code>#8A8F98</code> <code>#F7F8F8</code>
    </td>
  </tr>
</table>

---

<a id="quick-index"></a>
## 风格速查表（Quick Index）

| # | 风格名称 | 英文代号 | 气质关键词 | 推荐适用场景 | 规范文档 |
| :-: | :--- | :--- | :--- | :--- | :---: |
| `01` | **沙漠陶土与正午白** | `adobe-brutalism` | 暖燥、零圆角、硬阴影 | 建筑设计、创意机构、精品酒店、独立品牌 | [DESIGN.md](./systems/adobe-brutalism/DESIGN.md) |
| `02` | **博朗工业与橙色指示灯** | `dieter-rams-functional` | 哑光灰、精密、单橙键 | 音频软件、效率工具、硬件配套、开发者后台 | [DESIGN.md](./systems/dieter-rams-functional/DESIGN.md) |
| `03` | **裸露钛金属与碳纤维** | `aerospace-stealth` | 暗钛、碳纹、航空红 | 无人机/机器人遥测、安全与 DevOps、硬核硬件 | [DESIGN.md](./systems/aerospace-stealth/DESIGN.md) |
| `04` | **电子墨水与热敏小票** | `thermal-receipt` | 纯黑白、虚线、等宽条码 | 记账工具、票务单据、独立开发者作品集 | [DESIGN.md](./systems/thermal-receipt/DESIGN.md) |
| `05` | **包豪斯原色拼贴** | `bauhaus-primary` | 粗黑网格、红黄蓝原色 | 设计大会、艺术教育、文化出版、创意作品集 | [DESIGN.md](./systems/bauhaus-primary/DESIGN.md) |
| `06` | **酸性瑞士海报** | `acid-swiss-neo-brutal` | 荧光黄绿、电光紫、强冲击 | 黑客松、电音节、先锋工作室、颠覆型新品发布 | [DESIGN.md](./systems/acid-swiss-neo-brutal/DESIGN.md) |
| `07` | **糖霜孟菲斯与波普贴纸** | `pop-candy-clay` | 粗黑描边、硬投影、糖果软陶 | 潮玩盲盒、社交娱乐、趣味教育、消费级 App | [DESIGN.md](./systems/pop-candy-clay/DESIGN.md) |
| `08` | **清水混凝土与天光** | `tadao-ando-concrete` | 水泥灰阶、拉杆孔、纯白天光 | 建筑展馆、极简硬件、沉思阅读写作工具 | [DESIGN.md](./systems/tadao-ando-concrete/DESIGN.md) |
| `09` | **医院无菌实验室** | `clinical-sterile-lab` | 医用冷白、网格、微红标 | 生物科技、精准医疗、科研分析 SaaS | [DESIGN.md](./systems/clinical-sterile-lab/DESIGN.md) |
| `10` | **敦煌矿物颜料与风沙** | `dunhuang-mineral` | 沙岩颗粒、石青朱砂残金 | 数字博物馆、文创品牌、东方叙事游戏与出版 | [DESIGN.md](./systems/dunhuang-mineral/DESIGN.md) |
| `11` | **精密黑白网格** | `vercel-geist-light` | 纯白炭黑、6 级灰阶、1px 网格 | 开发者平台、AI 工具、云基础设施、SaaS 官网 | [DESIGN.md](./systems/vercel-geist-light/DESIGN.md) |
| `12` | **温润纸感黑白** | `notion-clean-light` | 纯白微暖灰、柔和圆角、高可读 | 知识库、笔记写作工具、个人博客、轻盈 SaaS | [DESIGN.md](./systems/notion-clean-light/DESIGN.md) |
| `13` | **黑曜微光网格** | `vercel-geist-dark` | 深黑曜、1px 微光白线、白反相 | 暗黑优先开发者产品、AI 控制台、极客官网 | [DESIGN.md](./systems/vercel-geist-dark/DESIGN.md) |
| `14` | **深石墨高光暗调** | `linear-graphite-dark` | 冷石墨暗底、顶边高光、极静 | 项目管理、研发工作台、AI Agent 桌面级应用 | [DESIGN.md](./systems/linear-graphite-dark/DESIGN.md) |

---

<a id="interactive-preview"></a>
## 本地交互预览（Interactive Live Preview）

除 README 中的静态矢量预览外，仓库内置了零构建、单文件交互标本页 **[`preview/index.html`](./preview/index.html)**：

- 支持在 **总览画廊** 与 **全屏实景体验（Live Stage）** 间一键切换
- 可直接操作真实输入框、开关按钮、查看完整色卡并一键复制 Hex 色值
- 全屏模式下支持键盘 `←` / `→` 连续盲测已收录的全部风格

```bash
git clone https://github.com/Yunshiro/yunn-design.git
cd yunn-design
# 直接用浏览器打开 preview/index.html 即可体验
```

---

<a id="how-to-use"></a>
## 如何在项目与 AI 代理中使用

### 方式一：复制到你的项目根目录作为设计真理源

挑中任意一套风格，将其 `DESIGN.md` 复制到目标项目根目录：

```bash
cp systems/dieter-rams-functional/DESIGN.md /path/to/your-project/DESIGN.md
```

### 方式二：直接提示 AI 代理（Antigravity / Stitch / Cursor / Claude Code / Codex）

在发给 AI 的提示词中引用对应的 `DESIGN.md`：

```text
请严格遵循项目中的 DESIGN.md（配色角色、排印规则、组件几何、动效物理与 Anti-Patterns 禁用清单），
为我构建 [你的产品/页面名称] 的前端界面，禁止退回默认模板样式。
```

---

## 目录结构

```text
yunn-design/
├── README.md                              # 项目说明与视觉风格内联预览（持续更新）
├── LICENSE                                # MIT License
├── preview/
│   ├── index.html                         # 本地全屏交互预览页
│   └── assets/                            # 供 README 渲染的纯矢量 SVG 横幅与风格预览图
│       ├── banner.svg
│       └── <system-slug>.svg
└── systems/                               # 持续扩充的语义化 DESIGN.md 规范目录
    └── <system-slug>/
        └── DESIGN.md
```

---

## License

MIT © 2026 Jeong Un-Seo · 自由用于个人与商业项目，欢迎 Fork 与扩展你的专属 `DESIGN.md`。
