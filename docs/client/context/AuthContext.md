### client/src/context/AuthContext.jsx — login state (for the whole app)

Plain-English idea
- Think of this as a global “login box.” Components can ask: am I logged in? who am I? how do I log in/out?

Pieces inside
- `AuthContext`: the shared container.
- `AuthProvider`: wraps the app, stores state with `useReducer`.
  - State fields: `isAuthenticated`, `user`, `loading`.
  - Actions: `LOGIN_SUCCESS`, `LOGOUT`, `SET_LOADING`.
- `useAuth()`: a helper so components can read the context easily.

Server communication
- `API_URL` comes from `VITE_API_URL` (set by Vite). If missing, defaults to `http://localhost:3001`.
- `checkAuthStatus()` runs once on load. Calls `GET /api/auth/me` to see if the admin is logged in.
- `login(email,password)`: `POST /api/auth/login`, includes cookies. On success, sets `isAuthenticated=true` and saves returned `user`.
- `logout()`: `POST /api/auth/logout` then clears client state. Also clears a `token` cookie defensively.

Who uses this
- `Navbar`, `ProtectedRoute`, `AdminLogin`, `AdminDashboard` read from `useAuth()`.

Origins
- `fetch(...)` is the browser API for network requests.
- The `/api/auth/*` endpoints live in the server (documented later under `docs/server/`).

Line-by-line
- Line 1: Import React helpers: `createContext`, `useContext`, `useReducer`, `useEffect`.
- Line 3: Create the context: `AuthContext = createContext()`.
- Lines 5–9: `initialState` object with `isAuthenticated`, `user`, and `loading` flags (start loading as true).
- Lines 11–35: `authReducer(state, action)` handles state changes.
  - Lines 13–19: `LOGIN_SUCCESS` sets `isAuthenticated=true`, saves `user`, `loading=false`.
  - Lines 20–26: `LOGOUT` clears `user`, sets `isAuthenticated=false`, `loading=false`.
  - Lines 27–31: `SET_LOADING` updates the loading flag.
  - Lines 32–34: Default returns current state.
- Lines 37–111: `AuthProvider({ children })` wraps the app and provides state + actions.
  - Line 38: Initialize reducer with `initialState`.
  - Line 39: Read API base from `import.meta.env.VITE_API_URL` or fallback.
  - Lines 41–43: `useEffect` runs `checkAuthStatus()` once on mount.
  - Lines 45–60: `checkAuthStatus` fetches `/api/auth/me` with `credentials: 'include'` so cookies are sent.
    - Lines 51–56: If response OK, parse user and dispatch `LOGIN_SUCCESS`; else stop loading.
    - Lines 57–59: On errors, stop loading.
  - Lines 62–84: `login(email, password)` POSTs to `/api/auth/login` with JSON + cookies.
    - Lines 73–76: On success, dispatch `LOGIN_SUCCESS` and return `{ success: true }`.
    - Lines 77–80: On failure, parse error message and return `{ success: false, error }`.
    - Lines 81–83: Network error case.
  - Lines 86–100: `logout()` attempts server logout, then clears client state and a `token` cookie defensively.
  - Lines 102–110: Provide context value: all state fields plus `login` and `logout` functions.
- Lines 113–119: `useAuth()` reads the context; if missing (not inside provider), throws an error.

