### client/src/pages/AdminDashboard.jsx — review applications and analytics

What it does
- Loads all applicants from the server (`GET /api/applicants`).
- Provides search and filtering by interest area.
- Displays charts (applications over time, interest distribution).
- Exports CSV for all or a single applicant.
- Shows a details modal for a selected applicant.

Data flow
- On load: `fetch(`${API_URL}/api/applicants`, { credentials: 'include' })` then `setApplicants(data)`.
- Derived lists: `filteredApplicants` updates when you type or change filters.
- `chartData` is computed from `applicants` and `timeRange`.

Libraries used
- `chart.js` with `react-chartjs-2` to render `<Line>` and `<Doughnut>`.
- Icons from `lucide-react`.

Where values originate
- `API_URL` comes from Vite env (`VITE_API_URL`) or defaults to `http://localhost:3001`.
- Applicants shape expected: `{ _id, name, email, phone, interest, availability, createdAt }` coming from the server.

