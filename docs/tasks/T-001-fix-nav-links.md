# T-001 Fix broken nav and footer links
**Goal:** Every nav and footer link scrolls to a real section.
**Context:** Links use `#home`, `#abt`, `#prtf`, `#serv`, `#blg`, `#ctnus`; page ids are `header`, `banner`, `paConAbout`, `pFolio`, `contact`, `footer`. No Services section exists.
**Steps:** Ask the user whether to rename ids or hrefs (CSS uses `#paConAbout`, `#pFolio`, `#contact`, so changing hrefs is safer). Decide whether to add a Services section or drop the link.
**Acceptance criteria:** Each `href="#x"` matches an existing id; no dead links.
**Related files:** `index.html` L36-L41, L174-L179
