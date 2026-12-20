---
name: animations
description: Use when adding or changing scroll animations (WOW.js / animate.css) or the portfolio hover overlay.
---
# Animations

- WOW.js is initialized in `js/my.js` (`new WOW().init();`); animate.css is `css/animate.min.css` 3.5.2.
- To animate on scroll, add `wow` plus an animate.css class: `class="wow slideInLeft"`.
- Classes in use: `flash`, `flip`, `bounceInRight`, `slideInUp`, `slideInDown`, `slideInLeft`, `slideInRight`.
- Portfolio hover: `.portFoImg` (relative) gets a `:hover:before` overlay `rgba(62,57,57,0.75)`, and `.portIc` moves from `top: 0%` to centered with `opacity: 1` (0.5s). The ≤990px block adjusts overlay height for the 20px image padding.
- Don't add new animation libraries. Consider `prefers-reduced-motion` (T-004).
