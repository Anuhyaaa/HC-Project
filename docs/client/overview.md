### Client app overview (for HTML/CSS learners)

This project’s website is a “single-page app” built with React. Instead of multiple HTML pages, one HTML file (`client/index.html`) loads JavaScript that draws the whole site into a single `<div id="root">`.

Key pieces you’ll see:
- React: A library that lets us create reusable UI blocks called “components” (like `Navbar`, `Footer`, `Home` page).
- React Router: Handles page-like navigation without full page reloads (URLs like `/`, `/register`, `/admin`).
- Tailwind CSS: Utility CSS classes in HTML (like `bg-primary`, `px-4`) for rapid styling. Custom colors live in `client/tailwind.config.js`.
- Vite: The dev tool that starts the site locally and builds it for production.

How the app boots up
1) `client/index.html` has `<div id="root"></div>` and loads `src/main.jsx`.
2) `src/main.jsx` starts React and wraps the app with a `BrowserRouter` for navigation.
3) `src/App.jsx` defines which component shows for each URL (routes) and wraps everything in `AuthProvider` (login state provider).

Authentication (logged-in state)
- `src/context/AuthContext.jsx` stores whether an admin is logged in, and provides `login()` and `logout()` to other components.
- `src/components/ProtectedRoute.jsx` uses that info to guard pages like `/admin` (if not logged in, it redirects to `/admin/login`).

Pages and components
- Pages: `Home.jsx`, `Register.jsx`, `ThankYou.jsx`, `AdminLogin.jsx`, `AdminDashboard.jsx`.
- Layout components: `Navbar.jsx`, `Footer.jsx`.
- A small animation helper: `hooks/useScrollAnimation.js` adds a `visible` class when sections scroll into view. The CSS effects are in `src/index.css`.

Where server data comes from
- The app reads an API base URL from `VITE_API_URL` (configured in Vite). API calls like `/api/applicants` and `/api/auth/login` are provided by the server (documented later in `docs/server/`).

