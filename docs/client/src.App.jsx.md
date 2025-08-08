### client/src/App.jsx — define the pages (routes)

What it renders
- Wraps everything with `AuthProvider` so children can read login state.
- Page routes:
  - `/` → `Home`
  - `/register` → `Register`
  - `/thank-you` → `ThankYou`
  - `/admin/login` → `AdminLogin`
  - `/admin` → Protected. Shows `AdminDashboard` only if logged in.
- `Footer` is placed after the routes so it appears on all pages.

Where things come from
- `Routes`, `Route` from `react-router-dom`.
- `AuthProvider` and the `useAuth()` hook live in `src/context/AuthContext.jsx`.
- `ProtectedRoute` lives in `src/components/ProtectedRoute.jsx` and checks auth.

Line-by-line
- Line 1: Import `Routes` and `Route` for declaring pages.
- Line 2: Import `AuthProvider` (provides auth state to all children).
- Lines 3–7: Import page components.
- Line 8: Import `ProtectedRoute` wrapper (blocks unauthenticated access).
- Line 9: Import `Footer` shown on all pages.
- Line 11: Start `App()` component function.
- Line 13: Wrap everything inside `<AuthProvider>` so children can read auth state.
- Line 14: Container `div` with min-height and background styling.
- Lines 15–28: Define routes (URL → component mapping).
  - Line 16: `/` shows `<Home />`.
  - Line 17: `/register` shows `<Register />`.
  - Line 18: `/thank-you` shows `<ThankYou />`.
  - Line 19: `/admin/login` shows `<AdminLogin />`.
  - Lines 20–27: `/admin` is protected: inside `<ProtectedRoute>`, render `<AdminDashboard />`.
- Line 29: Render `<Footer />` after routes so it appears on every page.
- Lines 31–33: Close tags and return.
- Line 35: `export default App` makes this component available to others.

