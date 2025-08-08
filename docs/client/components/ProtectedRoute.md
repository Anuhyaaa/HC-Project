### client/src/components/ProtectedRoute.jsx — guard a page

What it does
- Wraps a page (its `children`). If admin is not logged in, it redirects to `/admin/login`.
- Shows a loading spinner while auth status is being checked.

Where data comes from
- Reads `{ isAuthenticated, loading }` from `useAuth()` → defined in `src/context/AuthContext.jsx`.
- Redirect is done with `Navigate` from `react-router-dom`.

Line-by-line
- Line 1: Import `Navigate` to programmatically redirect.
- Line 2: Import `useAuth` to read login status from context.
- Line 4: Start component `ProtectedRoute({ children })`; it expects page content inside.
- Line 5: Get `isAuthenticated` and `loading` from `useAuth()`.
- Lines 7–15: If still loading, show a centered spinner box.
  - Lines 9–12: The spinner is a circle with a spinning border.
- Lines 17–19: If NOT authenticated, return `<Navigate to="/admin/login" replace />` to send the user to login.
- Lines 21–22: Otherwise, return the `children` (the protected page).
- Line 24: Export the component.

