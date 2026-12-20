# T-002 Add mobile navigation
**Goal:** Navigation is usable below 990px.
**Context:** `css/style.css` L239-L241 hides `nav` at ≤990px and there is no toggle.
**Steps:** Use Bootstrap 3 navbar collapse (`navbar-toggle` + `data-toggle="collapse"`; Bootstrap JS is already loaded) or a small toggle in `js/my.js`. Match nav color `#FDA51E`.
**Acceptance criteria:** At 375px and 768px a menu button opens all links.
**Related files:** `index.html` L33-L44, `css/style.css`
