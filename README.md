# Checkly: Analytics Dashboard (Power BI)

A Power BI analytics dashboard built to extend the [Checkly Attendance Management System](#) with deeper, HOD-facing attendance insights — developed during my Industrial Training internship at **SD Guthrie Research Sdn. Bhd.**

## 📋 About

Checkly's built-in Head of Department (HOD) dashboard only offered a handful of basic KPI cards (total staff, average attendance rate, total late arrivals) and two simple weekly charts — with no way to analyze trends over time, compare month-over-month performance, or filter by individual staff.

This Power BI dashboard was designed to solve that: a single-page analytical tool giving HODs dynamic filtering, monthly trend analysis, and work-mode breakdowns for their department's attendance data.

> Since I wasn't issued a company email account, I couldn't publish this to the organization's live production environment. This dashboard is a **fully functional working prototype** built on realistic mock attendance data (with real department employee names/emails, approved by my industry supervisor), demonstrating a design ready to connect to live data.

## ✨ Features

- **KPI cards** — Attendance Rate (%) and Late Arrival Rate (%), each with month-over-month trend text and colour indicators (green = improved, red = declined, grey = no change)
- **Attendance Status Breakdown** — donut chart (On Time / Late Arrival / Absent)
- **Monthly Attendance Trend** — line chart with a reference average line
- **Monthly Work Mode Trend** — On-Site vs Work From Home vs Absent over time
- **Employee Attendance by Work Mode** — stacked bar chart per staff member
- **Late Arrival Trend by Month** — line chart
- **Dynamic filtering** — by staff name and month
- **Row Level Security (RLS)** — each HOD only sees their own department's data

## 🛠️ Tech Stack

- **Tool:** Microsoft Power BI Desktop
- **Data Source:** 3 SharePoint Lists (`AttendanceList`, `UsersList`, `PublicHolidayList`) + a calculated `DateTable`
- **DAX:** 40+ measures covering counts, rates, time intelligence (month-over-month via `DATEADD`), trend text, and conditional colour formatting
- **Security:** Row Level Security (RLS) filtering by department

## 📊 Data Model

- `UsersList` → `AttendanceList` (One to Many)
- `PublicHolidayList` → `AttendanceList` (One to Many)
- `DateTable` → `AttendanceList` (One to Many, used exclusively for time intelligence)

## 📂 Files in this Repository

- `Checkly_Analytics_Dashboard.pbix` — Power BI dashboard file (open with Power BI Desktop)
- `docs/PowerBI_Technical_Documentation.pdf` — full technical documentation (data model, DAX measures, RLS config, error handling, UI/UX design notes)
- `docs/Practical_Training_Report.pdf` — my full internship report

> **Note:** `.pbix` files can't be previewed directly on GitHub. To view or interact with the dashboard, open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

## 📸 Screenshots

<!-- Add a dashboard screenshot here, e.g.: -->
<!-- ![Dashboard Overview](screenshots/dashboard_overview.png) -->

## 🧠 Key Technical Decisions

- Switched time-intelligence approach from `PREVIOUSMONTH` to `DATEADD` for more precise month-over-month calculations, based on supervisor feedback
- Removed an initial navigation bar + drillthrough design in favor of a simpler single-page dashboard, prioritizing usability over feature complexity
- Used `DIVIDE()` to safely handle division-by-zero in all percentage measures, and `ABS()` conditional logic to correctly label near-zero changes as "No change" instead of a misleading trend

## 👤 Author

**Ainaa Aqilah binti Hassan Nuddin**
Bachelor of Information Technology (Hons.), Universiti Teknologi MARA
IT Intern, SD Guthrie Research Sdn. Bhd. (March – July 2026)
[GitHub](https://github.com/ainaaqilah)

---
*Developed as part of Industrial Training (CST688), supervised by Madam Shahirah Shazana Binti A. Rahman.*
