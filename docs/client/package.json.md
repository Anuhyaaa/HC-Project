### client/package.json — what it controls

This file lists tools and libraries the site uses, plus short commands you can run.

Scripts (shortcuts you run in terminal)
- `npm run dev`: Start the site locally (Vite dev server).
- `npm run build`: Build optimized files for deployment.
- `npm run preview`: Preview the production build locally.
- `npm run lint` / `npm run format`: Code quality and formatting.

Important dependencies (plain-English)
- `react`, `react-dom`: The UI library.
- `react-router-dom`: Lets us switch pages without reloading.
- `tailwindcss`, `autoprefixer`, `postcss`: Styling and CSS tooling.
- `lucide-react`: Icon set (heart, shield, etc.).
- `react-hook-form`, `zod`, `@hookform/resolvers`: Form handling + validation.
- `chart.js`, `react-chartjs-2`: Charts in the admin dashboard.

You almost never edit this by hand as a designer, but it’s useful to know what’s inside.

Line-by-line
- Line 1: `{` JSON start.
- Line 2: `name` of this workspace package.
- Line 3: `private: true` means it’s not meant to be published to npm.
- Line 4: `version` number.
- Line 5: `type: module` uses ES modules (`import`/`export`).
- Lines 6–12: `scripts` shortcuts for dev/build/lint/preview/format.
- Lines 13–26: `dependencies` (code used in the app at runtime).
- Lines 27–40: `devDependencies` (tools used during development/build).
- Line 41: `}` JSON end.

