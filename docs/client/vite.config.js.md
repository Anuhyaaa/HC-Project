### client/vite.config.js — dev server and env variable

What it does
- Enables React plugin for Vite.
- Sets dev server port to 5173.
- Defines `process.env.VITE_API_URL` at build time, defaulting to `http://localhost:3001` if missing.

Why this matters
- The client reads the API base URL from `VITE_API_URL` so it knows where to send requests.

Line-by-line
- Line 1: Import `defineConfig` helper from Vite.
- Line 2: Import the React plugin for Vite.
- Line 4: Start and export the config.
- Lines 5: Enable React plugin.
- Lines 6–8: Dev server runs on port 5173.
- Lines 9–11: Define `process.env.VITE_API_URL` during build, defaulting if missing.
- Line 12: Close config.

