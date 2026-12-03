---
name: mobile-ui-ue-spec
description: >-
  Cross-platform mobile UI/UE design system and engineering specification covering iOS, Android,
  WeChat Mini Programs (小程序), and Mobile HTML5/H5, plus an optional lightweight mode for Brand
  Promo visuals, App Store / Google Play screenshots, and Product Landing Pages. Dynamically adapts
  both theme color (主体色) and visual style (主体风格: radius, surface, density, typography mood,
  motion) to each project's subject while enforcing strict UX and accessibility invariants. Use
  whenever designing, implementing, styling, theming, creating promo/App Store visuals, or reviewing
  mobile interfaces, design tokens, dark mode, or pre-release UI/UE acceptance checks.
---

# Mobile Cross-Platform UI/UE Specification (Adaptive Theme & Style)

Apply this specification to deliver consistent, native-feeling, accessible mobile UI/UE across **iOS**, **Android**, **Mini Programs (微信小程序等)**, and **Mobile HTML5/H5**, while adapting **主体色 (Theme Color)** and **主体风格 (Visual Style)** to the specific project.

## 1. Project Theme Adaptation: 主体色 + 主体风格

Never hardcode a single fixed brand color or force one rigid visual style onto every project. Before designing or coding, inspect the target repository's existing visual language / brand identity (or infer from the project domain / ask if ambiguous) and lock a **Project Theme Profile** consisting of two layers:

### A. 主体色插槽 (Theme Color Slot)
Override only the theme slot (`--theme-brand` / `--theme-on-brand` or `themeSlot.brandPrimary`), leaving semantic and neutral architecture intact:
- **Active/Pressed**: darken lightness ~10%–12% (or lighten if base color is near-black).
- **Tint/Light Fill**: `10%` alpha in Light Mode, `18%` alpha in Dark Mode.
- **Dark Mode Brand**: lift lightness into `56%–72%` and slightly soften saturation to prevent halation.
- **Foreground Contrast (`onBrand`)**: if relative luminance `L > 0.36` (bright yellow/lime/cyan), use `#1A1D24`; otherwise `#FFFFFF`.

### B. 主体风格矩阵 (Visual Style Profile)
Adapt the visual personality via 5 concrete token dimensions (either pick a starting preset or customize individual knobs):

| 风格预设 (`data-style`) | 适用项目主体 | 圆角气质 (钮 / 卡) | 表面材质 | 信息密度 | 动效性格 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`minimal` 现代极简** | 通用效率、SaaS、工具 | 平衡 (`8pt / 12pt`) | 灰底白卡 + 0.5pt 细线 | 标准 (`16pt`) | 顺滑 `260ms` |
| **`glass` 原生清透** | iOS 原生感、影音、系统工具 | 柔和 (`10pt / 14pt`) | 顶/底栏毛玻璃 + 轻描边 | 标准 (`16pt`) | 顺滑 `280ms` |
| **`pro` 专业稳重** | 金融、交易、数据/B端 | 利落 (`6pt / 8pt`) | 清晰 1px 描边、零浮夸阴影 | 紧凑 (`12pt`) | 利落 `180ms` |
| **`soft` 柔和亲和** | 电商、生活服务、社交、健康 | 柔圆 (`Full胶囊 / 16pt`) | 轻柔弥散阴影 + 大留白 | 舒展 (`18pt`) | 灵动轻弹 `300ms` |
| **`editorial` 极客锐利** | 内容阅读、设计/创意、极客工具 | 锐利 (`4pt / 6pt`) | 高对比边框 + 强字阶对比 | 标准 (`16pt`) | 干脆 `200ms` |

> **核心铁律**：主体色与主体风格可随项目自由切换或微调，但下方 **第 2 节所有交互、安全区、热区、对比度与状态红线永不降标**。

## 2. Invariant Hard Constraints (跨风格不可违反的红线)

- **Base Canvas & Units**: Design on `375 × 812pt (1x)`. Map `1pt` → `1pt` (iOS) / `1dp` (Android) / `2rpx` (Mini Program, 750rpx width) / `0.267vw` or fluid `px` (H5, cap desktop/tablet preview at `max-width: 480px–600px`).
- **Safe Areas & System Chrome**:
  - Never hardcode notch or bottom bar heights; read dynamically (`safeArea`, `statusBarHeight`, `env(safe-area-inset-*)`).
  - **Mini Program Custom NavBar**: align title vertically with `getMenuButtonBoundingClientRect()` and **reserve ≥ 94pt (188rpx) on the top-right** for the native capsule button.
- **Touch Targets**: Every interactive control (back arrow, close `×`, checkbox, text link) must have a clickable hitbox **≥ 44×44pt** (`48×48dp` Android / `88rpx` Mini Program), keeping visual height separated from outer hitbox to avoid bloated pills.
- **Spacing, Radius & Hairlines**:
  - Follow the **8pt grid** (4pt micro step); align all page sections to a single consistent left/right margin line.
  - Keep nested containers concentric: `Outer Radius ≈ Inner Radius + Padding`, and clip inner highlights cleanly (`overflow: hidden` / `.clipShape`).
  - Render **1px physical hairlines** via `0.5pt` (iOS/Android) or `transform: scaleY(0.5)` pseudo-elements (H5/Mini Program).
- **Typography & Numbers**:
  - Never render readable text smaller than `10pt` (`11pt` minimum for TabBar/badges, `14–15pt` body).
  - Always apply `font-variant-numeric: tabular-nums` to prices, counters, timers, and data tables.
  - Single-line buttons (`nowrap`), clean ellipsis truncation for overflow text, monochrome vector/system icons (no Emoji as UI icons).
- **Visual Hierarchy & Feedback**:
  - Keep **≤ 1 solid primary CTA button** per viewport.
  - Prefer **Bottom Sheet** (max height `85%`, swipe/backdrop dismissible) over centered dialogs for single-hand selections.
  - Match native input keyboards (`tel`, `decimal`, `email`, `search`), budget `300–350pt` for soft keyboard height, show inline validation errors, and lock submit/pay buttons on tap (debounce + loading state).
- **6 Mandatory Page States**: Every business view must account for:
  1. Normal
  2. Loading (prefer Skeleton screens for first paint)
  3. Empty (illustration + reason + grouped next-step CTA without 2+1 orphan rows)
  4. Error / Offline (explicit recovery / retry button)
  5. Unauthorized / Permission Denied (purpose explanation + settings/fallback)
  6. Extreme Data (very long strings, huge amounts, `99+` badges)

## 3. Optional Mode: 品牌宣传图 / App Store 商店图 / 产品落地页 (Lightweight)

Only load this mode when the user explicitly requests **App Store / Google Play screenshots, brand promo posters, social covers, or product landing pages** (daily app UI stays zero-overhead):

- **Read on demand**: [references/promo-appstore.md](./references/promo-appstore.md)
- **Lightweight workflow**: Inherit the project's `Theme Profile` (主体色 + 主体风格) and real UI screens → propose a concise 4–6 frame storyboard (1 message per frame, first 3 frames self-contained for App Store search thumbnails) → build directly in single-file HTML (`440×956 @3x` → `1320×2868` RGB, no transparency) without heavy multi-script ceremony. Only generate 2–3 lightweight style thumbnails when the user explicitly asks to explore directions.
- **Honesty & Anti-Slop**: Show only real app UI and real verifiable awards/reviews; never invent badges, ratings, or filler uppercase micro-labels/Emoji icons.

## 4. Workflow

1. **Resolve Project Theme Profile**:
   - Inspect existing project styles/tokens/brand assets first; if greenfield, propose a `Theme Profile` (`主体色` + `主体风格预设/5维参数`) tailored to the project subject and document it in the project's design spec or theme config.
2. **Consult Full Reference When Needed**:
   - Mobile UI/UE multi-platform tables, style adaptation, and component specs: [references/spec-full.md](./references/spec-full.md)
   - Brand promo posters, App Store / Google Play screenshots & landing pages (optional): [references/promo-appstore.md](./references/promo-appstore.md)
3. **Reuse Ready-Made Assets**:
   - W3C Design Tokens JSON (theme color slot + 5 style profiles): [resources/design-tokens.json](./resources/design-tokens.json)
   - CSS Variables (`--theme-brand` + `[data-style="..."]` + hairline/safe-area utilities): [resources/design-tokens.css](./resources/design-tokens.css)
   - Standalone interactive visual handbook & multi-format token exporter: [resources/mobile-design-system.html](./resources/mobile-design-system.html)
4. **Run Pre-Delivery QA Gate**: Before finishing any mobile UI design or implementation, verify all 10 checklist items below (and the 5-item promo check when producing store/promo visuals).

## 5. Pre-Delivery Verification Checklist

- [ ] **Theme & Style fit**: 主体色与主体风格（圆角/表面材质/密度/字重/动效）与项目主体一致，未硬编码游离品牌色或混搭零散圆角。
- [ ] **Safe areas**: Dynamic Island, Home Indicator, and Android gesture bar do not overlap top bars or sticky bottom actions.
- [ ] **Mini Program capsule**: Custom navbar content vertically aligns with the capsule and leaves ≥ 94pt clear on the right.
- [ ] **Hitboxes**: All tappable elements meet ≥ 44×44pt (48×48dp Android) without bloating visual pill height.
- [ ] **1px hairlines**: Dividers do not appear blurry or double-thick on @2x/@3x screens.
- [ ] **Keyboard avoidance**: Active inputs and submit buttons remain visible when the soft keyboard opens.
- [ ] **Double-tap protection**: Submit/pay actions have debounce or loading-disabled state.
- [ ] **Overflow & tabular numbers**: Long text truncates gracefully; buttons stay single-line; prices/counters do not jitter.
- [ ] **Back navigation & state completeness**: Android back closes modals first; loading skeleton, empty, offline retry, and permission-denied states are handled.
- [ ] **Dark mode & contrast**: Contrast holds (WCAG AA ≥ 4.5:1 body, ≥ 3:1 UI) in both light and dark modes with valid `onBrand` text color.
