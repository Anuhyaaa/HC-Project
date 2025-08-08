### client/src/components/Navbar.jsx — the top navigation bar

What it does
- Shows the site logo and links. Changes what it shows depending on whether admin is logged in.
- Desktop links vs. a hamburger menu for mobile.

Key behaviors
- Reads `isAuthenticated` and `logout()` from `useAuth()`.
  - Origin: `useAuth` is exported by `src/context/AuthContext.jsx`.
- Highlights the active link using `useLocation()` from `react-router-dom`.
- Mobile menu opens/closes by toggling component state (`isMenuOpen`).
- If logged in, shows Dashboard + Logout; if not, shows Home, Join as Volunteer, and Admin Login.

Visuals
- Icons (heart, shield, menu, close, logout) come from `lucide-react`.
- Styling is Tailwind utility classes.

Line-by-line
- Line 1: Import `{ Link, useLocation }` from `react-router-dom` for navigation and active-link detection.
- Line 2: Import icons `Heart, Shield, Menu, X, LogOut` from `lucide-react`.
- Line 3: Import `useState` to manage the mobile menu open/close.
- Line 4: Import `useAuth` to read `{ isAuthenticated, logout }` from the auth context.
- Line 6: Start `Navbar()` component function.
- Line 7: `isMenuOpen` state initialized to `false`.
- Line 8: Destructure `{ isAuthenticated, logout }` from `useAuth()`.
- Line 9: `location = useLocation()` reads the current URL path.
- Lines 11–13: `toggleMenu()` flips `isMenuOpen` between open/closed.
- Line 15: `isActive(path)` helper returns true if current URL matches the given path.
- Line 17: Return the navigation bar JSX.
- Line 18: `<nav>` wrapper with sticky, blurred, shadowed background.
- Lines 19–20: Centered container with padding.
- Lines 21–31: Left side logo and tagline.
  - Lines 22–31: `Link` to `/` with heart icon, pulse dot, and brand text.
- Lines 34–85: Desktop navigation (hidden on mobile).
  - Lines 35–46: If NOT authenticated: show `Home` link.
  - Lines 47–54: If NOT authenticated: show primary button `Join as Volunteer` → `/register`.
  - Lines 56–76: If authenticated: show `Dashboard` link and `Logout` button.
  - Lines 77–84: Else (not authenticated): show `Admin Login` link → `/admin/login`.
- Lines 87–93: Mobile menu toggle button shows `Menu` or `X` icon depending on state.
- Lines 96–159: Mobile navigation dropdown (only when `isMenuOpen` is true).
  - Lines 100–111: If NOT authenticated: `Home` link; clicking closes menu.
  - Lines 113–121: If NOT authenticated: `Join as Volunteer` button; clicking closes menu.
  - Lines 123–147: If authenticated: Dashboard link and Logout button. Logout awaits `logout()` then closes menu.
  - Lines 148–156: Else: `Admin Login` link; clicking closes menu.
- Lines 160–165: Close tags and export default.

