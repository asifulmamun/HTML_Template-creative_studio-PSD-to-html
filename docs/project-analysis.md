# Project analysis

_Generated 2026-12-20 by an AI setup session. Grounded in the files listed; verify before relying on it._

## Stack summary
- Static single-page practice template ("Creative Studio - By Al Mamun"), converted from a PSD in 2017 (per `README.md`: "2017 ledp - practice - not professional").
- No build step, package manager, backend, tests, or CI. No PSD/preview image in the repo.
- Entry point: `index.html` (203 lines).
- Vendored libraries (versions from file headers):
  - Bootstrap **3.3.7** — `css/bootstrap.min.css`, `js/bootstrap.min.js`
  - jQuery **3.2.1** — `js/jquery.min.js`
  - Font Awesome **4.7.0** — `css/font-awesome.min.css` + `fonts/`
  - animate.css **3.5.2** — `css/animate.min.css`
  - WOW.js **1.1.3** — `js/wow.js`
- Custom code: `css/style.css` (theme, 295 lines), `js/my.js` (only `new WOW().init();`).

## Architecture overview
Static header (`#header`: mail link, logo, inline nav list), banner image with overlaid heading, three-column about block (`#paConAbout`), 4-image portfolio grid with hover overlay (`#pFolio`), blog/social row (`#contact`), footer with link list and logo. WOW.js triggers animate.css classes on scroll. Bootstrap JS is loaded but no Bootstrap JS component is used (no `data-toggle`). See `docs/architecture.md`.

## Strengths
- Simple, opens directly in a browser; small custom CSS grouped by section with comments.
- Images are small (largest `images/banner.png` ~177 KB).
- Three responsive breakpoints (990 / 768 / 480px).

## Problems
| Problem | File | Task |
|---|---|---|
| Every nav and footer link (`#home`, `#abt`, `#prtf`, `#serv`, `#blg`, `#ctnus`) points to an id that does not exist; real ids are `header`, `banner`, `paConAbout`, `pFolio`, `contact`, `footer`. There is no Services section at all | `index.html` L36-L41, L174-L179 | T-001 |
| No mobile navigation: `nav { display: none; }` at ≤990px and there is no toggle button | `css/style.css` L239-L241 | T-002 |
| "VIEW PORTFOLIO", "READ", portfolio "+" icons and social icons look clickable (`cursor: pointer`) but are not links | `index.html` L62, L85, L117-L135, L156-L159; `css/style.css` L65, L104, L185 | T-003 |
| Accessibility: social `<img>` have no `alt`; alt text like "portfolio-1", "fLogo"; `cursor: no-drop` on headings and copyright; banner subtitle shrinks to 6-8px on small screens | `index.html` L156-L159; `css/style.css` L89, L230, L248, L291 | T-004 |
| Grid misuse: `.row` inside `.row` without a column (`#pFolio`), `.col-sm-12` nested in `.col-md-7` without `.row` (footer); floated footer `ul`/`p` | `index.html` L108-L110, L172-L183; `css/style.css` L206-L231 | T-006 |
| CSS issues: global `*{margin:0;padding:0}` reset on top of Bootstrap's normalize; deep child selectors (`#paConAbout>div>div>div>p`) tie CSS to exact markup nesting; duplicate `#contact ... li` rule; hover rule repeats padding | `css/style.css` L2-L5, L82-L111, L179-L198 | T-006 |
| Placeholder content: lorem ipsum, "© 2010", typos "BENIFITS", comments "Poertfolio", "Secrtion", "Enf" | `index.html` | T-008 |
| Bootstrap JS loaded but unused | `index.html` L197 | T-005 |

## Tech debt
- Bootstrap 3 and Font Awesome 4 are end-of-life.
- Selectors depend on exact DOM depth; any wrapper change breaks styling.
- Vendor prefixes for `transform`/`transition` (`-ms-`, `-o-`) no longer needed.

## Missing tests
- No HTML/CSS validation, link check, JS error check, or accessibility check. See T-007.

## Security risks
| Risk | Severity | File | Task |
|---|---|---|---|
| jQuery 3.2.1: CVE-2019-11358 (prototype pollution in `$.extend`), CVE-2020-11022 / CVE-2020-11023 (XSS in `htmlPrefilter`) | Medium (low exposure: page has no user input and no custom jQuery code) | `js/jquery.min.js` | T-005 |
| Bootstrap 3.3.7: CVE-2018-14040, CVE-2018-14041, CVE-2018-14042, CVE-2019-8331 (XSS via data attributes / tooltip); Bootstrap 3 is EOL | Medium (low exposure: no Bootstrap JS components used) | `js/bootstrap.min.js` | T-005 |
| Font Awesome 4.7.0, animate.css 3.5.2, WOW.js 1.1.3 | No known CVEs; unmaintained | `css/`, `js/wow.js` | T-005 |
| Public email `info@CreativeStudio.com` in a `mailto:` link (spam harvesting; placeholder domain) | Low | `index.html` L23 | T-008 |
| No Content-Security-Policy (depends on hosting) | Low | hosting | T-005 |
| Secrets in repo | None found | — | — |
| Backend auth/validation, CORS, SQL injection, mass assignment, debug mode | Not applicable (no backend) | — | — |
