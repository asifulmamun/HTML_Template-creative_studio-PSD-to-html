---
name: page-sections
description: Use when adding, removing, renaming, or reordering a section on index.html, or changing nav/footer links.
---
# Page sections

Current sections and ids are listed in `docs/architecture.md`.

## Steps
1. Add `<section id="new-id">` with comments around it, in page order.
2. Add the link in both the header nav (`.top-nav ul`, L35-L42) and the footer list (L173-L180).
3. Add a `/* New Section */` block in `css/style.css` in page order.
4. Add responsive overrides in the 990/768/480px blocks if needed.
5. Check every `href="#..."` matches an existing id (none currently do; T-001). There is no smooth-scroll script; links jump.
