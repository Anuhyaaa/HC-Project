### client/tailwind.config.js — design tokens (colors, fonts)

What it controls
- Tells Tailwind which files to scan for class names (`content`).
- Extends the theme with custom colors and fonts used throughout the app (e.g., `primary`, `accent`, `bg-main`).

How it affects HTML
- Classes like `bg-bg-main`, `text-primary`, `text-text-secondary` are defined here.
- The `fontFamily.sans` adds the Inter font stack.

Line-by-line
- Line 1: Type hint comment for editors.
- Line 2: `export default {` start config.
- Lines 3–6: `content` tells Tailwind which files to scan for class names.
- Lines 7–8: `theme` section begins.
- Lines 8–39: `extend` custom tokens.
  - Lines 9–25: `colors` palette: bg, text, primary/accent, semantic colors.
  - Lines 26–28: `fontFamily.sans` adds Inter.
  - Lines 29–34: backdrop utilities for glass effects.
  - Lines 35–37: `boxShadow.glass` preset.
- Lines 40–41: `plugins: []` none added; close config.

