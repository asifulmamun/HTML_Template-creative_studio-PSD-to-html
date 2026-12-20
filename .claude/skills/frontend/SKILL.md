---
name: frontend
description: Use when editing index.html markup, css/style.css or js/my.js, to follow existing conventions.
---
# Frontend conventions

## Markup (`index.html`)
- Bootstrap 3 grid: `.container > .row > .col-md-*`. Put a column between nested rows (`#pFolio` and footer currently don't; T-006).
- Each block has an HTML comment above it, e.g. `<!-- Portfolio section -->`, and a closing comment after.
- Section headings: `<h4><i class="fa fa-long-arrow-right"></i>&nbsp; TITLE</h4>`.
- Images: `images/`, with `img-responsive` where they should scale.

## CSS (`css/style.css`)
- One commented block per section in page order (`/* Header Section */` ... `/* Footer Section */`).
- Selectors are id-based with child combinators; match the existing depth or add a class.
- Responsive overrides go in the existing blocks: `max-width: 990px`, `481-768px`, `max-width: 480px`.

## JS
- `js/my.js` only initializes WOW. Add new custom JS there, after the vendor scripts.

## Don't
- Don't edit vendored files.
- Don't use Bootstrap 4/5 classes (`d-flex`, `col-*` without size); this is Bootstrap 3.
