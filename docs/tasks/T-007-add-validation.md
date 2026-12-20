# T-007 Add validation checks
**Goal:** Catch broken markup, links and JS errors automatically.
**Context:** No tests, lint, or CI. The only check run so far is a Python html.parser tag-balance check.
**Steps:** User picks tooling, e.g. `npx html-validate`, `npx stylelint`, a link checker; optional GitHub Actions.
**Acceptance criteria:** One command validates the page; documented in `.claude/skills/testing`.
**Related files:** repo root
