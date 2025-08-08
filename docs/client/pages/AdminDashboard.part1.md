### client/src/pages/AdminDashboard.jsx — line-by-line (Part 1: imports, state, setup)

Covers lines 1–120

- Lines 1–4: React imports and `useAuth`. Also many icons from `lucide-react`.
- Lines 5–17: Import Chart.js objects to register chart types.
- Lines 17–19: Import chart components `<Line>`, `<Doughnut>`, `<Bar>` from `react-chartjs-2`.
- Lines 19–29: `ChartJS.register(...)` sets up the chart types and plugins used.
- Line 31: Start component `AdminDashboard()`.
- Lines 32–39: `useState` hooks for applicants data, filters, selected applicant, loading, chart data, and `timeRange` (days).
- Line 40: `API_URL` from env or default `http://localhost:3001`.
- Lines 42–55: `interestOptions` array for filtering.
- Lines 57–59: `useEffect` to call `fetchApplicants()` on mount.
- Lines 61–64: `useEffect` to recompute `filteredApplicants` when source or filters change.
- Lines 65–69: `useEffect` to generate charts after applicants have loaded and when `timeRange` changes.
- Lines 71–86: `fetchApplicants` async: GET `/api/applicants` with cookies; on success, set applicants; always stop loading.
- Lines 88–104: `filterApplicants` applies search (name, email, phone) and interest filter; updates `filteredApplicants`.
- Lines 106–120: Start `generateChartData` helper; sets up date helpers and initial data structures.

