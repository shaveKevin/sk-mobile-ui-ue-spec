---
name: sk-mobile-ui-ue-spec
description: >-
  Cross-platform mobile UI/UE spec (iOS, Android, Mini Program/小程序, H5) with adaptive theme
  color & visual style, design tokens, dark mode, UI/UE QA, and optional lightweight App Store /
  brand promo visuals. Use when designing, styling, theming, or reviewing mobile UI.
---

# Mobile UI/UE Spec (Token-Lean · Adaptive Theme & Style)

## 1. Adaptive Theme Profile (Color + Style)

Never hardcode one brand color or rigid style. Inherit the target repo's existing visual system first; for greenfield apps, pick a **Theme Profile** (`--theme-brand` + `style`) matching the subject:

- **Color derivation**: `active` = darken L ~11% (lighten if near-black); `tint` = 10% light / 18% dark alpha; `darkPrimary` = lift L to 56–72% & soften S; `onBrand` = `#1A1D24` if relative luminance `L > 0.36`, else `#FFFFFF`.
- **Style presets** (`radius btn/card` · `surface` · `card pad` · `motion`):
  - `minimal` (SaaS/tools): `8/12pt` · gray canvas + white card + hairline · `16pt` · `260ms`
  - `glass` (native iOS/media): `10/14pt` · translucent blurred bars + soft shadow · `16pt` · `280ms`
  - `pro` (finance/B2B): `6/8pt` · crisp 1px border, no shadow · `12pt` · `180ms`
  - `soft` (commerce/social): `Full pill/16pt` · soft shadow, open whitespace · `18pt` · `300ms`
  - `editorial` (reading/dev): `4/6pt` · high-contrast 1.5px border · `16pt` · `200ms`

## 2. Invariant Hard Constraints & QA Gate

All items below apply across every theme/style and double as the pre-delivery QA checklist:

1. **Canvas & Units**: `375×812pt (1x)` → `1pt` iOS / `1dp` Android / `2rpx` Mini Program (750rpx) / fluid `px` or `0.267vw` H5 (cap desktop preview at `480–600px`).
2. **Safe Areas & Capsule**: Never hardcode notch/bottom heights (`safeArea`, `statusBarHeight`, `env(safe-area-inset-*)`). Mini Program custom navbars must vertically align with `getMenuButtonBoundingClientRect()` and leave **≥ 94pt (188rpx) clear top-right**.
3. **Hitboxes**: Every tappable control ≥ `44×44pt` (`48×48dp` Android / `88rpx` Mini Program). Separate outer hitbox from visual height so light pills never look bloated.
4. **Grid, Radius & Hairlines**: `8pt` grid (`4pt` micro), unified page left/right margin (`16pt`), concentric nested radius (`Outer ≈ Inner + Padding`, clip inner highlights), 1px physical hairlines (`0.5pt` native / `scaleY(0.5)` web).
5. **Typography & Icons**: Body `14–15pt`, never `< 10pt`; `tabular-nums` for prices/counters/timers; single-line buttons (`nowrap`), clean ellipsis overflow; monochrome vector/system icons only (no Emoji as UI icons).
6. **Actions & Forms**: ≤ 1 solid primary CTA per viewport; prefer Bottom Sheet (`≤ 85%` height, dismissible) for single-hand selection; match input keyboards (`tel`/`decimal`/`email`/`search`), budget `300–350pt` for soft keyboard, show inline errors, lock submit/pay buttons against double-tap.
7. **6 Mandatory Page States**: Normal, Loading (skeleton first paint), Empty (illustration + reason + grouped CTA, no 2+1 orphan rows), Error/Offline (retry CTA), Unauthorized/Permission Denied (explain purpose + fallback), Extreme Data (long names, huge amounts, `99+`).
8. **Contrast & Back Nav**: WCAG AA (`≥ 4.5:1` body, `≥ 3:1` UI) in both light & dark modes (elevate dark surfaces `L0 < L1 < L4`, valid `onBrand`); Android back closes modals/sheets before exiting.

## 3. On-Demand Loading (Save Context Tokens)

Read linked files **only when needed** for the current task:

- Detailed tables (color hexes, 9-step type scale, 4-platform interactions, haptics): [references/spec-full.md](./references/spec-full.md)
- App Store / Google Play screenshots, brand promo posters, landing pages (lightweight mode): [references/promo-appstore.md](./references/promo-appstore.md)
- Reusable token files (copy/import when scaffolding code): [resources/design-tokens.json](./resources/design-tokens.json), [resources/design-tokens.css](./resources/design-tokens.css)
- **Do NOT read** `resources/mobile-design-system.html` into context (human browser preview only).
