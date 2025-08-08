### client/src/pages/Home.jsx — the public landing page

What it shows
- `Navbar` at the top.
- Hero section with heading and CTA button.
- Mission section (two columns: text + animated info cards).
- Impact section with features and another CTA.

Smart bits
- Checks `useAuth()` to hide the “Join” button if an admin is already logged in.
- Uses `useScrollAnimation()` to add `visible` when sections enter the viewport. The CSS for the animations lives in `src/index.css`.

Where imports come from
- `Navbar` → `src/components/Navbar.jsx`
- `useAuth()` → `src/context/AuthContext.jsx`
- `useScrollAnimation()` → `src/hooks/useScrollAnimation.js`
- Icons (`Heart`, `ArrowRight`) → `lucide-react`

Line-by-line
- Line 1: Import `Link` for in-app navigation.
- Line 2: Import `Heart` and `ArrowRight` icons.
- Line 3: Import `Navbar` component.
- Line 4: Import `useAuth` to check if user is authenticated.
- Line 5: Import `useScrollAnimation` hook for scroll-triggered effects.
- Line 7: Start `Home()` component.
- Line 8: Read `{ isAuthenticated }` from auth context.
- Lines 9–11: Create three refs for sections: mission, cards, impact.
- Lines 14–15: Page wrapper and top `Navbar`.
- Lines 18–47: Hero section (main banner) with heading and text.
  - Lines 22–31: Title and subtitle; animated classes like `slide-up`.
  - Lines 34–44: CTA button to `/register` only if not authenticated.
- Lines 49–125: Mission section with two columns.
  - Lines 54–84: Left text column; attaches `missionRef` and `scroll-slide-left` for reveal.
  - Lines 86–122: Right visual cards grid; attaches `cardsRef` and `scroll-slide-right`.
- Lines 127–189: Impact section.
  - Lines 129–133: Decorative background circles.
  - Line 134: Attach `impactRef` and base `scroll-fade-in` class; hook adds `visible` when in view.
  - Lines 150–173: Three feature highlights.
  - Lines 175–187: CTA button to `/register` only if not authenticated.
- Lines 190–194: Close component and export.

