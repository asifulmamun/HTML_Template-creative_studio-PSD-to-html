# T-006 Clean markup and CSS
**Goal:** Valid Bootstrap grid and maintainable CSS.
**Context:** `.row` directly inside `.row` in `#pFolio` (L108-L110); `.col-sm-12` inside `.col-md-7` without `.row` (L181); global `*` reset (style.css L2-L5); deep child selectors; duplicate `#contact ... li` rules (L179-L186); obsolete `-ms-`/`-o-` prefixes.
**Steps:** Fix grid nesting; replace depth selectors with classes; merge duplicates. Check visually against current rendering at 1200/990/768/480px.
**Acceptance criteria:** Same look; HTML validator clean; no duplicate rules.
**Related files:** `index.html`, `css/style.css`
