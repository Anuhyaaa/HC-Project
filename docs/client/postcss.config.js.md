### client/postcss.config.js — CSS processing setup

What it does
- Loads two PostCSS plugins:
  - `tailwindcss` to generate utility classes.
  - `autoprefixer` to add vendor prefixes for browser compatibility.

Line-by-line
- Line 1: Type hint comment.
- Line 2: `export default {` start config.
- Lines 3–6: `plugins` list: `tailwindcss` then `autoprefixer`.
- Line 7: Close config.

