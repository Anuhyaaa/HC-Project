### client/src/main.jsx — start the app

What it does
- Imports global CSS (`src/index.css`).
- Finds `<div id="root">` in `index.html`.
- Starts React and wraps everything with `BrowserRouter` so links work like pages.
- Renders `<App />` (the real app) inside `#root`.

Where things come from
- `BrowserRouter` is from `react-router-dom`.
- `App` is defined in `src/App.jsx`.
- The CSS classes used across the app come from Tailwind and `tailwind.config.js`.

Line-by-line
- Line 1: `import './index.css'` loads global styles (Tailwind + custom utilities).
- Line 2: Import React (required to use JSX, the HTML-like syntax).
- Line 3: Import `ReactDOM` which can render the app into the page.
- Line 4: Import `BrowserRouter` to enable client-side routing.
- Line 5: Import the main App component.
- Lines 7–13: Create a React root at the page element with id `root` and render the app.
  - Line 7: `ReactDOM.createRoot(document.getElementById('root')).render(` creates the mount.
  - Line 8: `<React.StrictMode>` helps catch potential problems during development.
  - Line 9: `<BrowserRouter>` wraps the app so links work via JS without full reloads.
  - Line 10: `<App />` draws the whole application UI.
  - Lines 11–12: Close wrappers.
  - Line 13: Close `.render(...)` call.

