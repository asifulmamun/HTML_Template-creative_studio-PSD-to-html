# Design system (extracted)

A copy of what exists in `css/style.css` and `index.html`. Bootstrap 3.3.7 defaults apply elsewhere. No PSD preview image is in the repo.

## Colors
| Token (informal) | Value | Used in |
|---|---|---|
| Nav orange | `#FDA51E` | `.top-nav` links |
| Link-hover orange | `#FE9B00` | footer link hover |
| Heading-hover orange | `#F98E00` | `#pFolio h4`, `#contact h4` hover |
| Accent orange | `#EE7100` | `#paConAbout h4 span` hover |
| Banner CTA orange | `#F49500` | `.bcsr` |
| Light orange | `#FBB566` | "READ" (`#paConAbout b`) |
| Header mail grey | `#B3B2B2` | `#header` mail link |
| Divider | `#c3b2b2` | 0.015em borders (`.headContent`, banner, `.pFolio-b`) |
| Banner sub-text grey | `#979696` | `.bcsl` |
| Body text | `#444` | paragraphs, nav hover |
| Dark | `#333` | h4 5px underline, footer links |
| Icon bg | `#CBCBCB` | check icons in Benefits |
| Footer bg | `#e2e2e2` | `footer` |
| Overlay | `rgba(62, 57, 57, 0.75)` | `.portFoImg:hover:before` |
| Black / white | `#000` / `#fff` | banner strip / banner h1, portfolio icon |

No CSS variables; colors are hard-coded.

## Typography
- Font family: Bootstrap 3 default (`"Helvetica Neue", Helvetica, Arial, sans-serif`). No custom fonts.
- Banner h1: 70px / 80px line-height (65/60 ≤990px, 35/37 481-768px, 18/19 ≤480px).
- Banner strip: 20px (8px ≤990px, 6px ≤480px).
- Section h4: weight 600.
- Nav: 15px uppercase. Footer links 16px. "READ" 18px.
- About paragraphs: line-height 25px, justified.

## Spacing
- `#paConAbout`, `.headContent`, banner column: `padding: 15px 0`.
- Portfolio block `.pFolio-b`: `padding: 25px 0`.
- Nav: `padding-top: 45px`, link padding 12px.
- Global reset `* { margin: 0; padding: 0; }`.

## Radius and shadows
None used.

## Breakpoints
- Bootstrap 3: 768 / 992 / 1200. Grid uses `col-md-*` (footer also `col-sm-12 col-xs-12`).
- Custom: `max-width: 990px` (hides nav, centers logo), `481-768px`, `max-width: 480px`.

## Components
| Component | Markup | Notes |
|---|---|---|
| Section heading | `h4 > i.fa.fa-long-arrow-right + &nbsp; + text` | Used in every content section. |
| Banner overlay | `.bannerContent > img + .bannerContentSub1(.bcsl + .bcsr) + .bannerContentSub2 > h1` | Absolutely positioned at `left: 3.02%`. |
| Benefit line | `p > i.fa.fa-check-square + text` | Grey icon background. |
| Portfolio tile | `.col-md-3 > .portFoImg > img.img-responsive + .portIc > i.fa.fa-plus.fa-lg` | Dark overlay and centered "+" on hover. |
| Inline list | `ul > li { display: inline; list-style: none }` | Nav, social icons, footer links (footer has `#333` left borders). |

## Motion
- WOW.js + animate.css on scroll: `flash`, `flip`, `bounceInRight`, `slideInUp/Down/Left/Right`.
- Hover: portfolio overlay and "+" slide (0.5s transition).

## Icons
Font Awesome 4.7: `fa-long-arrow-right`, `fa-check-square`, `fa-plus` (`fa-lg`). Social icons are PNGs in `images/`.

## Dark mode
None.
