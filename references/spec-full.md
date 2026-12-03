# Mobile UI/UE Reference Tables (iOS / Android / Mini Program / H5)

## 1. Units & Safe Areas (Base `375×812pt @1x`)

| Platform | Layout / Font | 1pt Map | Status Bar | Nav Bar | Tab Bar | Bottom Safe |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **iOS** | `pt` / `pt` | `1pt` (`@2x/@3x`) | `44–59pt` (dynamic) | `44pt` centered | `49pt` + safe | `34pt` / `0` |
| **Android** | `dp` / `sp` | `1dp` (`360–375dp`) | `24–36dp` (dynamic) | `48–56dp` left | `50–56dp` + nav | `16–24dp` / `48dp` |
| **Mini Program** | `rpx` / `px` | `2rpx` (`750rpx` w) | `statusBarHeight` | capsule-aligned, **≥94pt right clear** | `50px` + safe | `safeArea.bottom` |
| **H5** | `px`/`vw`/`rem` | `0.267vw` | `env(safe-area-inset-top)` | `44px` | `50px` + safe | `env(safe-area-inset-bottom)` |

- Screen bounds: small `320–360pt` compress outer margin `16→12pt`; large `414–430pt` keep `16pt` margin and stretch fluidly; tablet/foldable `≥600pt` cap `max-width: 600pt` or split 2-column.

## 2. Spacing, Grid & Elevation

- **Spacing**: `space-1` `4pt` (icon-text/tag) · `space-2` `8pt` (control gap) · `space-3` `12pt` (card gap/gutter) · `space-4` `16pt` (page margin/card pad) · `space-5` `20pt` (modal pad) · `space-6` `24pt` (section gap) · `space-8` `32pt` (bottom breathe).
- **Grid**: 4-col (or 12-col), Margin `16pt`, Gutter `12pt`; 2-col waterfall Margin `12pt`, Gutter `8–10pt`.
- **Z-Index**: `L0 Page 0` → `L1 Card 10` → `L2 Sticky/FAB 100` → `L3 Popover 500` → `L4 Modal/Sheet 1000` → `L5 Toast 2000`.

## 3. Semantic & Neutral Color Tokens

| Token | Light | Dark | Usage |
| :--- | :--- | :--- | :--- |
| `semantic-success` | `#00B578` | `#1FC98E` | Success / positive |
| `semantic-warning` | `#FF8F1F` | `#FFA340` | Warning / pending |
| `semantic-danger` | `#FF3141` | `#FF525F` | Error / destructive / badge |
| `text-primary` | `#1A1D24` | `#F2F4F8` | Titles / body / key numbers |
| `text-secondary` | `#5C6270` | `#A6AEBE` | Subtitles / secondary labels |
| `text-tertiary` | `#8C93A3` | `#6F7788` | Hints / timestamps / placeholders |
| `text-disabled` | `#B8BEC9` | `#4A505E` | Disabled copy |
| `bg-page` (L0) | `#F5F6F8` | `#0D0E11` | Canvas background |
| `bg-surface` (L1) | `#FFFFFF` | `#181A20` | Cards / list rows |
| `bg-elevated` (L4) | `#FFFFFF` | `#23262F` | Dialogs / sheets (brighter in dark) |
| `bg-fill` | `#F0F2F5` | `#252832` | Inputs / secondary fill / skeletons |
| `border-divider` | `#EBEDF0` | `#2B2F3A` | 0.5pt hairlines / light borders |
| `bg-mask` | `rgba(0,0,0,0.55)` | `rgba(0,0,0,0.72)` | Modal backdrop |

## 4. Typography Scale

Stack: `-apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", "Noto Sans CJK SC", Roboto, sans-serif`

| Level | Size / LH | Weight | Usage |
| :--- | :--- | :--- | :--- |
| Display | `32 / 40pt` | 700 | Hero numbers / amounts |
| H1 / H2 | `24/32` · `20/28` | 600 | Large title / result header |
| Title Lg / Md | `17/24` · `16/22` | 600 / 500 | Nav/Dialog title · Card/CTA |
| Body / Sub | `14–15/22` · `13/18` | 400 | Reading body · Field hints |
| Caption / Micro | `12/16` · `11/14` | 400 / 500 | Tags/time · TabBar/badges (`≥10pt`) |

## 5. Components, Icons & Media

- **Buttons**: Large `44–48pt` (`16pt M`), Medium `36–40pt` (`14pt M`), Small `28–32pt` (`12pt M`); 4 states (`default / active / loading / disabled 40%`).
- **Form Rows**: `48–52pt` single-line, `64–72pt` two-line; inline clear `×`, inline field errors.
- **Overlays**: `Toast` ≤ 2 lines `1.5–2.5s` non-blocking; `Dialog` `280–312pt` wide, Cancel left / Confirm right with explicit verbs; `Bottom Sheet` top radius `12–22pt` (by style), `≤ 85%` height.
- **Icons & Images**: `16/20/24pt` monochrome SVG (`24pt` box with `2pt` padding, `1.5–1.75pt` round stroke); image ratios `1:1 / 4:3 / 16:9 / 3:4` with `cover` crop + placeholder/fallback.

## 6. Platform Interactions, Motion & Haptics

| Scenario | iOS | Android | Mini Program | H5 |
| :--- | :--- | :--- | :--- | :--- |
| **Back** | Left-edge swipe + nav back | Edge swipe / hardware back (close modals first) | Nav back + swipe; root shows Home | History fallback to Home |
| **Share** | System Share Sheet | Custom sheet + system share | Native `<button open-type="share">` | WeChat JSSDK / copy link |
| **Permissions** | Pre-prompt context | **Top purpose banner required** | Native privacy dialog + settings link | Browser prompt + fallback |

- **Motion**: Fast `100–150ms`; Enter `260–300ms` (`cubic-bezier(0.22,1,0.36,1)`); Exit `200–220ms` (`cubic-bezier(0.4,0,1,1)`); Page `300–350ms`.
- **Haptics**: `Light` (toggle/tab/picker), `Medium` (success/scan), `Error` (validation fail).
