---
name: testing
description: Use when checking a change, to know what checks exist and which to suggest.
---
# Testing

- No tests, linters, or CI exist in this repo.
- Available without installs: tag-balance check with Python's `html.parser` (run with `python3 -I`; void tags meta/link/img/br/input/hr). Last result: balanced (see `docs/log/`).
- Planned (T-007). Suggested commands for the user to run (not installed):
  - `npx html-validate index.html`
  - `npx stylelint "css/style.css"` (needs a config)
- Manual check after a change: open the browser console (no errors), click every nav and footer link, scroll to check WOW animations, hover portfolio tiles, resize to 990px, 768px and 480px.
- Report honestly what was and wasn't checked.
