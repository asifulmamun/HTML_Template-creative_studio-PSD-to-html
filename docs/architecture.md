# Architecture

## Files
| Path | Role |
|---|---|
| `index.html` | The only page. |
| `css/style.css` | Theme CSS. |
| `css/animate.min.css` | animate.css 3.5.2 (used through WOW.js). |
| `css/bootstrap.min.css`, `js/bootstrap.min.js` | Bootstrap 3.3.7 (JS loaded but unused). |
| `css/font-awesome.min.css`, `fonts/` | Font Awesome 4.7.0 (`fa-long-arrow-right`, `fa-check-square`, `fa-plus`, `fa-lg`). |
| `js/jquery.min.js` | jQuery 3.2.1 (needed only by Bootstrap JS). |
| `js/wow.js` | WOW.js 1.1.3. |
| `js/my.js` | `new WOW().init();` |
| `images/` | All images: `logo.png`, `banner.png`, `portfolio-1..4.png`, social icons `twitter/facebook/obg/rss.png`. |

## Load order (`index.html`)
1. `<head>` CSS (L9-L14): bootstrap → font-awesome → animate.min → style (theme last).
2. End of `<body>` (L195-L201): jquery → bootstrap → wow → my.

## Sections
| Order | Id | Lines | Purpose |
|---|---|---|---|
| 1 | `header#header` | L18-L49 | Mail link, logo (`.logo`), inline nav (`.top-nav`) |
| 2 | `section#banner` | L53-L72 | `images/banner.png` with overlaid `.bannerContentSub1` (black strip) and `.bannerContentSub2` (h1) |
| 3 | `section#paConAbout` | L76-L102 | About / Benefits / Testimonials, three `.col-md-4` |
| 4 | `section#pFolio` | L106-L142 | Portfolio heading + four `.portFoImg` tiles |
| 5 | `section#contact` | L146-L164 | Blog updates text + social icon list |
| 6 | `footer#footer` | L168-L191 | Link list, copyright, logo `.fLogo` |

Nav links (L36-L41) and footer links (L174-L179) use `#home`, `#abt`, `#prtf`, `#serv`, `#blg`, `#ctnus`, none of which exist (T-001).

## Scripts behavior
- `js/my.js`: starts WOW.js, which adds `animated` to `.wow` elements when they scroll into view.
- No other custom JS; no smooth scroll, no menu toggle.

## Data flow
None. No API calls, no forms.

## Environments
- Local: open `index.html`, or the user runs a static server.
- Production: unknown; any static host. No env variables.
