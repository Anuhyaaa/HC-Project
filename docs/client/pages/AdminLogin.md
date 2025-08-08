### client/src/pages/AdminLogin.jsx — admin sign-in page

What it does
- Shows a simple email/password form for admins.
- Uses `useAuth().login(email, password)` to sign in.
- If already logged in, immediately redirects to `/admin`.
- Includes a “Demo Admin” button that tries known demo credentials.

Where things come from
- `useAuth()` → `src/context/AuthContext.jsx` (provides `login()` and `isAuthenticated`).
- `useNavigate` and `Navigate` → `react-router-dom` (for redirects).
- `react-hook-form` handles collecting form values and errors.

Line-by-line
- Line 1: Import `useState` to track submit state.
- Line 2: Import `useForm` for form handling.
- Lines 3–4: Import navigation helpers and the auth hook.
- Line 5: Import icons (`Loader2`, `Shield`).
- Line 6: Import `Navbar`.
- Line 8: Start `AdminLogin()` component.
- Lines 9–12: Local state `isSubmitting`, get `login` and `isAuthenticated`, and `navigate` helper.
- Lines 13–19: Initialize `useForm` and extract helpers (`register`, `handleSubmit`, `errors`, `setError`).
- Lines 20–22: If already authenticated, immediately redirect to `/admin`.
- Lines 24–36: `onSubmit` calls `login(email, password)`. On success, navigate; else set form root error.
- Lines 38–50: `handleDemoLogin` tries demo credentials and handles result similarly.
- Lines 52–153: Render page.
  - Lines 53–55: Wrapper and `Navbar`.
  - Lines 56–70: Card header with shield icon and title.
  - Lines 72–123: `<form onSubmit={handleSubmit(onSubmit)}>`.
    - Lines 74–86: Email input with `{...register('email', { required })}` and error render.
    - Lines 88–101: Password input with `{...register('password', { required })}` and error render.
    - Lines 103–107: Root error display if credentials fail.
    - Lines 109–122: Submit button; if submitting, show spinner and "Signing In..." text.
  - Lines 125–132: Divider with "or".
  - Lines 134–150: Demo Admin button using `handleDemoLogin` and loading state.
- Lines 154–157: Close component and export.

