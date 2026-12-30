# HR Analytics Dashboard | Power BI

An interactive, three-page HR analytics report built in Power BI. It answers three questions a people-team lead asks every month: **Are we staffed as approved? Which recruitment channels bring people who stay? Are hiring and attrition moving in the right direction?**

> **All data in this project is synthetic.** Employee names, salaries, dates and every other value were generated for learning purposes. No real person or company is represented.

This is my first Power BI project and was built as part of a data analytics course.

---

## Contents

1. [Demo](#demo)
2. [Key findings](#key-findings)
3. [Report pages](#report-pages)
4. [Interactivity](#interactivity)
5. [Data model](#data-model)
6. [Data dictionary](#data-dictionary)
7. [DAX overview](#dax-overview)
8. [Repository structure](#repository-structure)
9. [How to open the report](#how-to-open-the-report)
10. [Data quality notes](#data-quality-notes)
11. [Methodology notes and limitations](#methodology-notes-and-limitations)
12. [Skills demonstrated](#skills-demonstrated)
13. [Author](#author)

---

## Demo

- 🎥 **Video walkthrough:** _add the LinkedIn post link here_
- 📄 **Full DAX documentation:** [DAX_Reference.md](DAX_Reference.md)

| Overview | Recruitment Channels | Trends |
|---|---|---|
| ![Overview](screenshots/01_overview.png) | ![Recruitment Channels](screenshots/02_recruitment_channels.png) | ![Trends](screenshots/03_trends.png) |

---

## Key findings

All figures are as of **19 October 2026**, the latest date in the data (`[Data As Of]`).

**Workforce**
- 470 active employees against 515 approved positions, which leaves **45 vacancies (8.74%)**.
- Finance and Legal are flagged **Critical** (vacancy rate of 10% or more). Five other departments are flagged **Attention**.
- Active workforce: 37.2% female; 336 Millennials, 108 Gen Z and 26 Gen X. 341 of the 470 work in Baku.

**Recruitment**
- 95 people were hired in 2026 against a hiring quota of 144 (**66.0%, "Behind Target"**).
- LinkedIn is the largest single channel: 23 hires (24.2% of all hires), and 22 of them are still with the company.
- Boss.az brought 13 hires but only 10 stayed (76.9%), which triggers the **Risk** flag. High volume does not always mean high quality.
- Across all channels, 87 of 95 new hires (91.6%) are still active.

**Attrition and growth** (same period, 1 January to 19 October)
- Hires: **95 in 2026 vs 87 in 2025** (+9.2%).
- Exits: **50 vs 48** (+4.2%).
- Net growth: **45 vs 39** (+15.4%).
- 36 of the 50 exits in 2026 (72%) were voluntary. The most common voluntary reasons were *Better Offer* (13) and *Personal Reasons* (12). Retention, and not only hiring, is the issue to watch.

---

## Report pages

### 1. Overview
Staffing at a glance.

- **KPI cards:** Active Employees, Approved Headcount, Vacancies (with status), Total Payroll, Average Salary, Female %
- **Charts:** Active Employees by Division, by Office, by Generation and by Job Level
- **Department Table:** active employees, average salary, payroll, female share, approved headcount, vacancies and a **Normal / Attention / Critical** status per department
- **Slicers:** Division, Employment Type, Office

### 2. Recruitment Channels
Where people come from and whether they stay.

- **KPI cards:** Hiring Quota 2026, Hires 2026 (with sparkline), Quota Fill % with status, LinkedIn Hires with share, Hires This Month, Exits This Month
- **Charts:** Hires by Recruitment Channel, Hires by Channel Group, Hiring vs Quota by Division, Monthly Hires by Channel Group
- **Channel Table:** hires, active hires, retention % and a **Normal / Risk** status for every channel
- **Slicers:** Division, Department, Channel Type, Office, Level

### 3. Trends
2026 compared with the same period of 2025.

- **KPI cards:** Hires 2026, Exits 2026, Net Growth 2026, Exits Rate %, each with a trend arrow, last year's value and the year-over-year change
- **Charts:** Monthly Hires 2026 vs 2025 (line chart), 2026 Exits by Type (voluntary, involuntary, contract end)
- **Matrix:** Division and Department performance (hires, exits, YoY change, active employees) that can be expanded from division to department
- **Slicers:** Division, Department

### Hidden pages
| Page | Type | Purpose |
|---|---|---|
| **Department Detail** | Drill-through | Right-click a department in the Overview table to open its own page: active employees, vacancies, average salary, exit rate, headcount by level, exits by type. A *Back* button returns to the report. |
| **Tooltip Hire** | Tooltip | Extra detail on hover for hire-related visuals |
| **ToolTip Exit** | Tooltip | Hover over an exit type to see exits 2026, exits 2025 YTD, YoY change and a split by division |
| **ToolTip Month** | Tooltip | Hover over a month in the line chart to see hires for both years, the year-over-year change for that month and a split by division |

---

## Interactivity

- Page navigation bar on every main page
- **Reset Filters** button that clears all slicers in one click
- Slicers, plus cross-filtering between visuals
- **Drill-through** from the Department Table to the Department Detail page
- **Tooltip pages** with extra detail on hover
- Expandable Division → Department matrix
- KPI cards with dynamic text (trend arrow, prior-year value, YoY %) and conditional status colours, all driven by DAX measures
- Office, Employment Type, Level and Generation selections do not change the vacancy cards or the Department Table (interactions are turned off on purpose), because the quota data exists only per department. See [limitations](#methodology-notes-and-limitations).

---

## Data model

Three Excel files feed the model. A `Calendar` table and a `Measures_` holder table are created with DAX.

```mermaid
erDiagram
    Calendar ||--o{ Employees : "Hire Date (active)"
    Calendar ||--o{ Employees : "Termination Date (inactive)"
    Departments ||--o{ Employees : "Department"
    Departments ||--o{ Quota : "Department"

    Employees {
        text EmployeeID
        date HireDate
        date TerminationDate
        text Department
        text EmployeeStatus
        number Salary
    }
    Departments {
        text Division
        text Department
        text DepartmentHead
        text CostCenter
    }
    Quota {
        int Year
        text Department
        int ApprovedHeadcount
        int HiringQuota
    }
    Calendar {
        date Date
        int Year
        text MonthName
    }
```

| Table | Source | Rows | Role |
|---|---|---|---|
| `Employees` | `Employees.xlsx` | 620 | One row per employee (470 active, 150 left). Fact table for headcount, hires, exits and salary |
| `Departments` | `Departments.xlsx` | 10 | Division → Department lookup with department head and cost center |
| `Quota` | `Quota.xlsx` | 20 | Approved headcount and hiring quota per department for 2025 and 2026 |
| `Calendar` | DAX (calculated table) | 4,018 | Continuous date table, 2016-01-01 to 2026-12-31 |
| `Measures_` | DAX (calculated table) | 1 | Empty table that holds all measures |

**Two roles for one date table.** `Calendar[Date]` is related to `Employees[Hire Date]` (active) and to `Employees[Termination Date]` (inactive). Hire measures use the active relationship. `[Total Exits]` activates the inactive one with `USERELATIONSHIP`. One calendar therefore serves both events.

**Data period:** hires from 2016-01-01 to 2026-10-19; terminations from 2024 to 2026-10-15.

---

## Data dictionary

### `Employees.xlsx` (32 columns)

| Group | Columns |
|---|---|
| Identity | `Employee ID`, `Full Name`, `Gender`, `Birth Date` |
| Job | `Department`, `Division`, `Position`, `Level`, `Employment Type`, `Office` |
| Dates | `Hire Date`, `Termination Date`, `Updated On` |
| Compensation | `Salary`, `Min Salary`, `Max Salary` (salary band for the position), `Salary Check` |
| Recruitment | `Recruitment Channel`, `Channel Type`, `Channel Group` |
| Exit | `Employee Status` (Active / Left), `Exit Type`, `Exit Reason` |
| Derived in Excel | `Birth Year`, `Generation`, `Hire Year`, `Hire Cohort`, `Hire Month`, `Hire YTD`, `Exit Year`, `Exit Month`, `Exit YTD` |

Notable values:
- **Exit Type:** Voluntary, Involuntary, Contract End
- **Salary Check:** Within Band, Above Band, Below Band, No Band, Missing, Invalid. Only `Invalid` is excluded from salary measures.
- **Recruitment Channel (2026 hires):** LinkedIn, Employee Referral, Boss.az, HelloJob, Walk-in, Recruitment Agency, Social Media, Company Website, Internal Transfer, Job Fair, Unknown

### `Departments.xlsx` (4 columns)
`Division`, `Department`, `Department Head`, `Cost Center`. Four divisions: Commercial, Corporate, Operations, Technology.

### `Quota.xlsx` (4 columns)
`Year`, `Department`, `Approved Headcount`, `Hiring Quota`.

### Calculated column
`Employees[Channel Type (groups)]` groups the channel type into Direct, Job Board, Referral, Social Network, Other and (Blank).

---

## DAX overview

The model contains **40 measures** in 9 display folders, **1 calculated column** and **2 calculated tables**. Every formula, with an explanation, a dependency map and the status rules, is in **[DAX_Reference.md](DAX_Reference.md)**.

| Folder | What it does |
|---|---|
| Workforce & Headcount | Active employees, approved headcount, vacancies, vacancy status, female share |
| Salary | Average salary and payroll for active employees with valid salary records |
| Hires | Total hires, current and previous year, year-to-date comparison, hires this month |
| Hiring Quota | Quota, fill rate and status |
| Retention | Share of new hires who are still active, with a Risk flag |
| Recruitment Channels | LinkedIn hires and share |
| Exits | Exits through the inactive date relationship, year-to-date, this month, exit rate |
| Growth & YoY | Year-over-year changes (including a month-level change for the tooltip), trend arrows, net growth |
| Card Footers | Dynamic text for KPI cards and the `Data As Of` date |

### Techniques used
- Measure table with display folders
- Active and inactive relationships with `USERELATIONSHIP`
- A data-driven calendar table
- A reporting-date anchor (`[Data As Of]`) so that year-to-date comparisons are like-for-like
- Context transition (`COUNTX` over rows with a measure inside)
- `DATESBETWEEN`, `EDATE`, `SWITCH`, `DIVIDE`, variables
- Rule-based status measures used for conditional formatting
- Text measures for dynamic KPI card footers

---

## Repository structure

```
HR-Analytics-Power-BI/
├── README.md                  Project overview (this file)
├── DAX_Reference.md           Every DAX object, explained
├── HR_Dashboard.pbix          Power BI report
├── data/
│   ├── Employees.xlsx
│   ├── Departments.xlsx
│   └── Quota.xlsx
└── images/
    ├── 01_overview.png
    ├── 02_recruitment_channels.png
    └── 03_trends.png
```

---

## How to open the report

1. Install **Power BI Desktop** (free, Windows).
2. Open `HR_Dashboard.pbix`.
3. If Power BI shows a data-source error, the Excel paths point to the author's computer. Go to **Home → Transform data → Data source settings → Change Source** and select the files in the `data/` folder for `Employees`, `Departments` and `Quota`. Then click **Refresh**.
4. Use the navigation bar to switch pages. Right-click a department in the Overview table and choose **Drill through → Department Detail**.

---

## Data quality notes

Checks done on the source data, and how they are handled:

| Issue | Count | Handling |
|---|---|---|
| `Salary Check = Invalid` | 11 | Excluded from `Avg Salary` and `Total Payroll` |
| `Salary Check = Missing` (active employees) | 4 | Blank salary, so not counted in salary averages |
| `Level = Unknown` (active) | 2 | Shown as "Unknown" in the job-level chart |
| `Recruitment Channel = Unknown` | 1 | Shown as its own channel; flagged **Risk** because that hire left |
| Employee ID duplicates | 0 | No action needed |

---

## Methodology notes and limitations

Documented openly so the numbers are read correctly.

- **Reporting date.** Data ends on 19 October 2026. All 2025 vs 2026 comparisons cover the same period, 1 January to the same day and month in 2025. The monthly line chart additionally shows the full-year 2025 line.
- **Quota granularity.** Quota exists only by department and year. Vacancy figures are meaningful by Division and Department, not by office, level or generation.
- **Quota and channel selections.** The hiring quota is not split by recruitment channel. If a channel is selected on the Recruitment Channels page, *Quota Fill %* compares that channel's hires with the whole quota and should be ignored.
- **Vacancy cards and Overview selections.** Selecting Employment Type, Office, Level or Generation changes *Active Employees* but not *Vacancies*, so the cards do not add up in that case. Use the Division selection for vacancy analysis.
- **Exit rate.** Year-to-date exits divided by the current number of active employees. It is not an annualized attrition rate.
- **Internal transfers** (5 of the 95 hires in 2026) are counted as hires.
- **Hard-coded years.** 2026 and 2025 are written inside measures; a new reporting year requires updating them.
- **Synthetic data.** Patterns in the data (for example the share of voluntary exits) are artificial and should not be treated as real-world benchmarks.

More detail is in the last section of [DAX_Reference.md](DAX_Reference.md).

---

## Skills demonstrated

Data modeling · DAX · Time intelligence · Dashboard design and UX · Data cleaning and validation · HR and people analytics · Documentation

---
