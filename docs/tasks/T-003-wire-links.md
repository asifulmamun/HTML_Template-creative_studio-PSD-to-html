# T-003 Wire up clickable-looking elements
**Goal:** Elements styled as clickable actually link somewhere.
**Context:** "VIEW PORTFOLIO" span (L62), "READ" (L85), portfolio `+` icons (L117-L135), social icons (L156-L159) have `cursor: pointer` but no `<a>`.
**Steps:** Get target URLs from the user; wrap in `<a>`; keep current colors.
**Acceptance criteria:** Each has a real `href` or loses the pointer cursor.
**Related files:** `index.html`, `css/style.css` L65, L104, L185
