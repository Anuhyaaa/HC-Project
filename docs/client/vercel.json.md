### client/vercel.json — deploy config for Vercel

What it does
- Tells Vercel how to build (`npm run build`) and which folder to deploy (`dist`).
- SPA rewrite: routes every request to `/index.html` so client-side routing works on refresh.

Line-by-line
- Line 1: `{` JSON start.
- Line 2: `buildCommand` to compile the site.
- Line 3: `outputDirectory` where built files are written.
- Line 4: `devCommand` for previewing locally on Vercel.
- Line 5: `installCommand` dependencies install step.
- Lines 6–11: `rewrites` send all paths to `/index.html` to let React Router handle them.
- Line 12: `}` JSON end.

