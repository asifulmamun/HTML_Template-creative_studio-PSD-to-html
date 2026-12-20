# T-004 Accessibility fixes
**Goal:** Basic WCAG compliance.
**Context:** Social images have no `alt`; alt values like "portfolio-1", "fLogo"; `cursor: no-drop` on hover (L89, L230); banner strip text 6-8px on small screens (L248, L291); much scroll motion with no reduced-motion option; low contrast of `#B3B2B2` mail link on white.
**Steps:** Add meaningful alt text; remove `no-drop` cursors; raise min font sizes; add `@media (prefers-reduced-motion: reduce)`.
**Acceptance criteria:** Automated a11y check (e.g. axe) passes with no critical issues.
**Related files:** `index.html`, `css/style.css`
