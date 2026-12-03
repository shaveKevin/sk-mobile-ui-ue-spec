# Brand Promo / App Store Screenshots / Landing Pages (Lightweight Guide)

Inherit the project's **Theme Profile** (`--theme-brand`, `data-style`, fonts) so marketing visuals match the real app. Zero external scripts or heavy multi-direction ceremony.

## 1. Target Dimensions & Compliance

| Asset | Target Pixels | HTML Logical Canvas | Rules |
| :--- | :--- | :--- | :--- |
| **App Store iPhone 6.9"** | `1320×2868` (or `1290×2796` / `1260×2736`) | `440×956` (`@3x`) | 1–10 slides; RGB PNG/JPG, **no alpha** |
| **App Store iPad 13"** | `2064×2752` (or `2048×2732`) | `1032×1376` (`@2x`) | Required only if iPad supported |
| **Google Play** | `1080×1920` · Feature `1024×500` | `360×640` (`@3x`) | Keep feature text centered w/ safe margin |
| **Promo Poster / Cover** | `1080×1920` (9:16) · `1242×1660` (3:4) | `360×640` / `414×553` | Reserve bottom QR/brand safe zone |
| **Landing Page** | Responsive (`1200–1440px` + `375px`) | Fluid | Hero value prop + real UI + primary CTA |

## 2. Honesty & Anti-Slop Rules

- **Real UI & proof only**: Show real product screens (label concept if pre-build). Never invent awards/laurels, ratings, reviews, downloads, or "Best/#1/Only" claims; avoid competitor marks or expiring promo prices.
- **No AI filler**: Cut decorative uppercase micro-labels above titles, fake `01/02/03` numbering, generic purple gradients, Emoji icons, and trailing button `→`.

## 3. Storyboard & Copy (1 Message per Frame, 4–6 Slides)

- **P1**: Positioning (what it is / who it's for)
- **P2**: Strongest core feature (zoomed hero UI)
- **P3**: Key differentiator (unique interaction/data shape)
- **P4–P5**: Secondary highlights / widgets / cross-device
- **Last (optional)**: Pure brand statement or real verifiable quote
- **Search Trio Rule**: P1–P3 appear side-by-side in App Store search (~1/4 screen width each) and must read clearly at thumbnail scale and sell the app alone.
- **Copy**: Chinese `6–14` chars (2–3 lines, ≤7/line) or crisp 3–7 English words; lead with user benefit, not feature jargon. Separate slide sets per language—never mix languages on one slide.

## 4. Composition Rhythm Tactics (Mix 2–3 Across a Set)

Example: [`../assets/appstore-showcase.png`](../assets/appstore-showcase.png) · [`../assets/appstore-showcase-en.png`](../assets/appstore-showcase-en.png)

- **Breakout Card**: Lift a key card/alert past the phone bezel edge.
- **Dark/Light Contrast Flip**: Insert 1 inverted panel to break monotony.
- **Frameless / Macro Zoom**: Drop the phone bezel to spotlight widgets or key controls.
- **Panoramic Split**: Span a visual motif across 2 adjacent slides (never split headline text across the seam).
- **Editorial Closing**: Full-bleed brand color + strong closing sentence, no device.

## 5. Lightweight Workflow & 5-Point Check

1. Reuse project Theme Profile + real UI → confirm 4–6 row storyboard table → output single-file HTML directly (only produce 2–3 lightweight P1–P3 direction thumbnails if user explicitly requests style exploration).
2. **Gate**: (a) P1–P3 legible at search thumbnail scale; (b) adjacent frames vary composition; (c) real UI, zero fabricated badges/Emoji; (d) exact match with app theme/style; (e) exact RGB dimensions, no alpha, ≤10 slides.
