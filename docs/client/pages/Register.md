### client/src/pages/Register.jsx — volunteer application form

What it does
- Shows a form for name, email, phone, interest, availability.
- Validates input on the client side using `react-hook-form` + `zod`.
- On submit, sends the data to the server and navigates to `/thank-you` on success.

Key pieces
- `registrationSchema` (with `zod`) defines the validation rules.
- `useForm({ resolver: zodResolver(schema) })` wires the rules into the form.
- `fetch(`${API_URL}/api/applicants`, { method: 'POST', body: JSON.stringify(data) })` sends data to the server.
  - `API_URL` comes from Vite env (`VITE_API_URL`) or defaults to `http://localhost:3001`.
- Errors from the server are shown in a red box.

Origins
- `Navbar` → `src/components/Navbar.jsx`
- `useNavigate`, `Link` → `react-router-dom`
- Icons → `lucide-react`

Line-by-line
- Line 1: Import React `useState` for submit state.
- Line 2: Import `useForm` from `react-hook-form`.
- Lines 3–4: Import `zodResolver` and `z` to define and enforce validation rules.
- Line 5: Import navigation helpers from React Router.
- Line 6: Import icons used on the form.
- Line 7: Import `Navbar`.
- Lines 9–15: Define `registrationSchema` with rules for each field.
- Lines 17–30: `interestOptions` array for the select dropdown.
- Line 32: Start `Register()` component.
- Lines 33–35: Local submit state, `navigate` function, and `API_URL` env with fallback.
- Lines 37–44: Initialize `useForm` with the `zodResolver`.
- Lines 46–69: `onSubmit` async function: set loading, POST to `/api/applicants`, handle success (go to `/thank-you`) or show error.
- Lines 71–208: Return the form UI.
  - Lines 72–74: Wrapper and `Navbar`.
  - Lines 75–82: Back-to-home link at top.
  - Lines 84–95: Card header with title and icon.
  - Lines 97–205: `<form onSubmit={handleSubmit(onSubmit)}>`.
    - Lines 99–111: Name field uses `{...register('name')}` and shows `errors.name`.
    - Lines 113–127: Email field with `{...register('email')}` and `type="email"`.
    - Lines 129–143: Phone field with `{...register('phone')}` and `type="tel"`.
    - Lines 145–164: Interest `<select>` with options; `{...register('interest')}`.
    - Lines 166–179: Availability `<textarea>` with `{...register('availability')}`.
    - Lines 182–186: Root-level error box `errors.root` if server returns error.
    - Lines 188–205: Submit button; while submitting shows spinner and text.
- Lines 209–212: Close component and export default.

