### client/src/index.css — Tailwind and custom effects

What’s inside
- Tailwind directives: `@tailwind base; @tailwind components; @tailwind utilities;`
- Custom utility classes:
  - Glass effects: `.glass-effect`, `.glass-dark`
  - Gradients: `.gradient-bg`, `.ngo-gradient`, `.warm-gradient`, `.hero-pattern`
  - Page-load animations: `.fade-in`, `.slide-up`, `.slide-in-left`, `.slide-in-right`
  - Scroll-reveal helpers: `.scroll-fade-in`, `.scroll-slide-left`, `.scroll-slide-right` and their `.visible` states
  - Keyframes for the above animations

How to use (HTML mindset)
- Add the utility class to your element to get the effect, e.g. `class="glass-effect"`.
- For scroll animations, pair the base class with the hook’s ref (see `useScrollAnimation`).

Line-by-line (grouped by sections)
- Lines 1–3: Tailwind directives to inject base styles, components, and utilities.
- Lines 5–13: `@layer base` overrides: HTML font feature settings and body variable font size.
- Lines 15–174: `@layer utilities` custom classes and keyframes.
  - Lines 16–22: `.glass-effect` glassmorphism styles.
  - Lines 24–30: `.glass-dark` variant for dark glass.
  - Lines 32–38: `.gradient-bg` multi-color gradient.
  - Lines 36–38: `.ngo-gradient` brand gradient.
  - Lines 40–42: `.warm-gradient` warm gradient.
  - Lines 44–48: `.hero-pattern` subtle radial background pattern.
  - Lines 50–71: Page-load animations classes `.fade-in`, `.slide-up`, `.slide-in-left`, `.slide-in-right` and stagger helpers.
  - Lines 72–104: Scroll-reveal helpers: base styles and `.visible` active states for fade/slide effects.
  - Lines 106–142: `@keyframes` definitions for the above animations.
  - Lines 144–173: Modal enter/exit animation classes and keyframes.

