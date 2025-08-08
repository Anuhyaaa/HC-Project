### client/src/components/Footer.jsx — the footer

What it does
- Simple footer with brand, social links, and copyright line.

Where things come from
- Icons from `lucide-react`.
- Purely presentational: no data, no props.

Line-by-line
- Line 1: Import icon components `Heart`, `Twitter`, `Linkedin`, `Github` from `lucide-react` (icon library).
- Lines 3–60: Define and export the `Footer` React component.
  - Line 3: Function `Footer()` begins; returns JSX (HTML-like syntax).
  - Line 5: `<footer>` element with Tailwind classes. `mt-auto` pushes footer to bottom when page content is short.
  - Lines 6–7: Centered container with responsive padding.
  - Lines 7–15: Left section — brand area.
    - Line 9: Inline Heart icon (green) as brand mark.
    - Lines 11–14: Brand name “HopeConnect” and tagline.
  - Lines 17–46: Right section — social links.
    - Lines 19–27: Twitter link. `target="_blank"` opens in new tab; `rel` avoids security issues.
    - Lines 28–36: LinkedIn link.
    - Lines 37–45: GitHub link.
  - Lines 49–56: Bottom border section with author credit and copyright.
    - Line 51: “Built by Aniket” with primary color highlight.
    - Line 54: Copyright text.
  - Lines 58–59: Close elements; return.

