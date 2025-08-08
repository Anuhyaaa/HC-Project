### client/src/pages/AdminDashboard.jsx — line-by-line (Part 4: UI rendering)

Covers lines 257–808

- Lines 257–268: While `loading`, show a full-page loader with `Navbar` and spinner.
- Lines 271–805: Main dashboard when not loading.
  - Lines 272–274: Page wrapper and `Navbar`.
  - Lines 275–312: Header card with title, managed count, time range selector, and “Live Dashboard” badge.
  - Lines 313–390: Four stat cards: totals, last 24 hours, interest areas, this week.
  - Lines 392–446: Applications Over Time chart card (Line chart) with responsive options.
  - Lines 447–482: Interest Distribution chart card (Doughnut chart) with legend below.
  - Lines 484–556: Filters and actions: search box, interest select, Export CSV, Refresh, and quick stats bar.
  - Lines 558–669: Applicants table: columns for Volunteer, Contact, Interest, Applied, Actions; shows message if no results; supports “View Details”.
  - Lines 671–802: Modal for selected applicant with sections: contact info, interest area, availability, application details, and action buttons including export.
- Lines 808: `export default AdminDashboard`.

