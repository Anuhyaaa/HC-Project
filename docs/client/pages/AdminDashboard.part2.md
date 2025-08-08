### client/src/pages/AdminDashboard.jsx — line-by-line (Part 2: chart data generation)

Covers lines 121–203

- Lines 122–133: Initialize `dailyData` map and `labels` for the selected time window.
- Lines 135–143: Count applications per day into `dailyData` by `createdAt` date.
- Lines 145–147: Sort keys and map counts (values). Note: the code later uses the object directly.
- Lines 149–153: Compute `interestCounts` by applicant interest field.
- Lines 155–158: Calculate count in the last 24 hours.
- Lines 160–169: Calculate last week vs. previous week to derive weekly growth percent.
- Lines 170–201: Build `chartData` object with:
  - `applicationsOverTime`: labels and one dataset (line chart).
  - `interestDistribution`: labels and dataset colors (doughnut chart).
  - `stats`: `last24Hours`, `weeklyGrowth`, `totalInterests`, and `avgPerDay`.
- Line 203: End of `generateChartData`.

