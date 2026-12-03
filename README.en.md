# sk-mobile-ui-ue-spec

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

![sk-mobile-ui-ue-spec English hero showcase](assets/hero-banner-en.png)

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-Open%20Spec-1677FF?style=flat-square" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/Platforms-iOS%20%7C%20Android%20%7C%20Mini%20Program%20%7C%20H5-00B578?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Theme-Adaptive%20Color%20%26%20Style-FF8F1F?style=flat-square" alt="Adaptive Theme & Style" />
  <img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License" />
</p>

A **portable, brand-agnostic, cross-platform mobile UI/UE design system Agent Skill** covering **iOS, Android, WeChat Mini Programs, and Mobile HTML5/H5**—plus an optional lightweight mode for **App Store / Google Play screenshots, brand promo posters, and product landing pages**.

Instead of locking every project into one rigid template, `sk-mobile-ui-ue-spec` separates **pluggable project aesthetics (Theme Color + 5-Dimension Style Profile)** from **non-negotiable UX & accessibility invariants** (safe areas, 44pt/48dp hitboxes, Mini Program 94pt capsule clearance, 1px physical hairlines, WCAG contrast, dark mode elevation, and all 6 mandatory page states).

---

## Key Features

* **Pluggable Theme Color Slot (Brand-Agnostic)**
  * Override `--theme-brand` only; pressed states, light/dark tints, dark-mode lifted primaries, and perceptual-luminance WCAG foreground text (`--theme-on-brand`, automatically flipping bright yellow/lime surfaces to `#1A1D24`) are derived consistently.
* **5-Dimension Adaptive Visual Style Profiles**
  * Tailor **radius geometry, surface material, information density, typography mood, and motion timing** to each project's domain using 5 presets (`minimal`, `glass`, `pro`, `soft`, `editorial`)—or inherit an existing codebase's visual language automatically.
* **Native Multi-Platform Adaptation**
  * Unified `375 × 812pt (1x)` base canvas mapped to `pt` (iOS), `dp/sp` (Android), `rpx` (750rpx Mini Program), and fluid `px/vw/rem` (H5), including Dynamic Island / Home Indicator, Android gesture bars, **WeChat Mini Program 94pt (188rpx) top-right capsule avoidance**, and `env(safe-area-inset-*)`.
* **Invariant UX & Acceptance Redlines**
  * Separates visual button height from `≥ 44×44pt` (`48dp` Android) touch targets to avoid bloated pills; enforces concentric border radius (`Outer = Inner + Padding`), `tabular-nums` for prices/counters, 300–350pt soft-keyboard budgets, anti-double-click locks, 6 mandatory page states, and a 10-point pre-release QA gate.
* **Optional Lightweight Brand Promo & App Store Mode**
  * Load [`references/promo-appstore.md`](references/promo-appstore.md) on demand for App Store 6.9" (`1320×2868` RGB, no transparency), Google Play, promo posters, and landing pages—zero scripts, zero heavy ceremony, strict anti-AI-slop & real-content honesty rules.
* **Offline Interactive Handbook & W3C Design Tokens**
  * Ships with zero-dependency W3C JSON tokens, CSS variables, and a standalone interactive HTML design system handbook with live theme/style switching and 5-platform token export (`CSS / JSON / WXSS / SwiftUI / Android XML`).

---

## Visual Previews

### App Store 6.9" Promo Set Example (Optional Lightweight Mode)

Built following [`references/promo-appstore.md`](references/promo-appstore.md) (`440×956 @3x → 1320×2868 RGB`): shares the app's `#00A870` theme, keeps the first 3 panels self-contained and legible at search-thumbnail scale, and varies rhythm across frames (`Positioning → Breakout Card → Dark Contrast → Frameless Macro → Pure Brand Closing`):

![App Store 6.9 inch Promo Showcase English](assets/appstore-showcase-en.png)

### Offline Interactive Handbook (`resources/mobile-design-system.html`)

Open [`resources/mobile-design-system.html`](resources/mobile-design-system.html) directly in any browser (zero build step) to test arbitrary colors, switch style presets, inspect 44pt touch targets, and export tokens:

#### Light Mode · iOS Dynamic Island · Modern Minimal (`minimal`)
![Light Mode Handbook](assets/handbook-light.png)

#### Dark Mode · WeChat Mini Program Capsule · Soft (`soft`)
![Dark Mode Handbook](assets/handbook-dark.png)

---

## Quick Installation

Follows the open **Agent Skills** layout with zero external dependencies or hardcoded paths:

### Option 1: Agent Skills CLI (Recommended)
```bash
npx skills add shaveKevin/sk-mobile-ui-ue-spec
```

### Option 2: Git Clone to Your Agent's Global Skills Directory
```bash
# Generic Agent Skills / Codex / T3 Code
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.agents/skills/sk-mobile-ui-ue-spec

# Antigravity (AGY)
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.gemini/config/skills/sk-mobile-ui-ue-spec

# Claude Code
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.claude/skills/sk-mobile-ui-ue-spec

# Cursor
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.cursor/skills/sk-mobile-ui-ue-spec

# WorkBuddy
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git ~/.workbuddy/skills/sk-mobile-ui-ue-spec
```

### Option 3: Share Inside a Project Repository
```bash
git clone https://github.com/shaveKevin/sk-mobile-ui-ue-spec.git .agents/skills/sk-mobile-ui-ue-spec
```

---

## Usage Examples

### 1. Design & Build a New Mobile Screen with Custom Theme + Style
> Using `sk-mobile-ui-ue-spec`, design and implement an Order Confirmation screen for our WeChat Mini Program with brand color `#FFCC00` and `soft` style. Ensure 94pt capsule clearance, automatic dark foreground contrast on bright yellow, dark mode support, skeleton loading, and double-tap protection.

### 2. Match an Existing App's Visual System
> Follow `sk-mobile-ui-ue-spec` to build a Portfolio Details screen (iOS & Android) using our existing theme color and `pro` compact density, with `tabular-nums` alignment and 44pt/48dp minimum touch targets.

### 3. Generate Lightweight App Store Promo Screenshots
> Use the promo mode in `sk-mobile-ui-ue-spec` to design 5 App Store 6.9" screenshots (`1320×2868`) matching our `#00A870` ledger app. Start with a 5-frame storyboard, then output a single-file HTML sheet—keep the first 3 frames readable at search thumbnail size and do not invent fake ratings or awards.

### 4. Pre-Release UI/UE Audit
> Audit our mobile H5 checkout flow against the 10-point `sk-mobile-ui-ue-spec` verification checklist across 375px width, dark mode, and soft-keyboard open states.

### 5. Drop-In CSS Theme & Style Override
```css
/* Import resources/design-tokens.css, then override only your app's theme slot */
:root {
  --theme-brand: #00A870;    /* Any app brand color */
  --theme-on-brand: #FFFFFF; /* Use #1A1D24 when relative luminance L > 0.36 */
}
```
```html
<html data-theme="light" data-style="soft">
```

---

## Built-In Style Presets

| Style Preset (`data-style`) | Best-Fit Domains | Radius (Btn / Card) | Surface Treatment | Density | Motion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`minimal`** | Productivity, SaaS, Utilities | `8pt / 12pt` | Gray canvas + white card + hairline | Comfortable (`16pt`) | Fluid `260ms` |
| **`glass`** | Native iOS feel, Media, System tools | `10pt / 14pt` | Translucent frosted bars + subtle border | Comfortable (`16pt`) | Fluid `280ms` |
| **`pro`** | Finance, Trading, Analytics, B2B | `6pt / 8pt` | Crisp 1px borders, no heavy shadows | Compact (`12pt`) | Snappy `180ms` |
| **`soft`** | Commerce, Lifestyle, Social, Health | `Full pill / 16pt` | Soft diffused elevation + open whitespace | Spacious (`18pt`) | Playful `300ms` |
| **`editorial`** | Reading, Creative, Developer tools | `4pt / 6pt` | High-contrast borders + strong type scale | Comfortable (`16pt`) | Crisp `200ms` |

---

## Repository Structure

```text
sk-mobile-ui-ue-spec/
├── SKILL.md                           # Main Agent Skill entry (progressive disclosure + QA gate)
├── README.md                          # Chinese documentation (简体中文)
├── README.en.md                       # English documentation
├── LICENSE.md                            # MIT License
├── assets/                            # Bilingual visual previews (ZH + EN)
│   ├── hero-banner.png                # 4-platform realistic showcase (ZH)
│   ├── hero-banner-en.png             # 4-platform realistic showcase (EN)
│   ├── appstore-showcase.png          # 5-panel App Store 6.9" rhythm showcase (ZH)
│   ├── appstore-showcase-en.png       # 5-panel App Store 6.9" rhythm showcase (EN)
│   ├── handbook-light.png             # Interactive handbook preview (Light)
│   └── handbook-dark.png              # Interactive handbook preview (Dark)
├── references/
│   ├── spec-full.md                   # Complete cross-platform mobile UI/UE specification
│   └── promo-appstore.md              # Optional lightweight guide: Brand Promo / App Store / Landing Pages
└── resources/
    ├── design-tokens.json             # W3C Design Tokens (theme slot + 5 style profiles)
    ├── design-tokens.css              # CSS variables + style switcher + hairline & safe-area utilities
    └── mobile-design-system.html      # Zero-dependency offline interactive handbook & token exporter
```

## License

[MIT](LICENSE.md)
