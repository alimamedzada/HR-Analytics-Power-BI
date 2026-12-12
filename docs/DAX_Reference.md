# DAX Reference

Complete documentation of every DAX object in `HR_Dashboard.pbix`:

- **40 measures** in the `Measures_` table, grouped into 9 display folders
- **1 calculated column** (`Employees[Channel Type (groups)]`)
- **2 calculated tables** (`Calendar` and the empty `Measures_` holder table)

> All data is synthetic. Formulas below are taken from the model; only whitespace and line breaks were adjusted for readability, the logic is unchanged.

## Contents

1. [Model conventions](#model-conventions)
2. [Calculated tables](#calculated-tables)
3. [Calculated column](#calculated-column)
4. [Measures by display folder](#measures-by-display-folder)
   - [1. Workforce & Headcount](#1-workforce--headcount)
   - [2. Salary](#2-salary)
   - [3. Hires](#3-hires)
   - [4. Hiring Quota](#4-hiring-quota)
   - [5. Retention](#5-retention)
   - [6. Recruitment Channels](#6-recruitment-channels)
   - [7. Exits](#7-exits)
   - [8. Growth & YoY](#8-growth--yoy)
   - [9. Card Footers](#9-card-footers)
5. [Measure dependency map](#measure-dependency-map)
6. [Status thresholds](#status-thresholds)
7. [Design notes and known limitations](#design-notes-and-known-limitations)

---

## Model conventions

| Topic | Convention |
|---|---|
| Measure table | All measures live in `Measures_` and are organized by display folder |
| Active relationship | `Employees[Hire Date]` → `Calendar[Date]`, drives every hire measure |
| Inactive relationship | `Employees[Termination Date]` → `Calendar[Date]`, activated in `[Total Exits]` with `USERELATIONSHIP` |
| Reporting year | 2026 is the current year, 2025 the comparison year (written directly in several measures) |
| Reporting date | `[Data As Of]` = the latest hire or termination date in the data (19 Oct 2026). All "year-to-date" and "this month" logic is anchored to it, not to the end of the calendar table |
| Active workforce | `Employees[Employee Status] = "Active"` |
| Valid salary | `Employees[Salary Check] <> "Invalid"` (flag is pre-computed in the source Excel file) |
| Division by zero | Ratios use `DIVIDE()`; where an empty result is more honest than `0`, the alternate result is left out |

### Why a calendar table is needed

Hires and exits are two different events on the same people table. One calendar table, joined twice (one active and one inactive relationship), lets both events share the same year and month axis. It also gives time-intelligence functions the continuous list of dates they need, which a column with gaps and blanks (`Termination Date`) cannot provide.

---

## Calculated tables

### `Calendar`

A date table generated from the data itself. It collects every hire date and every termination date, finds the earliest and latest year, and builds a continuous calendar from **1 January of the first year to 31 December of the last year** (currently 2016-01-01 to 2026-12-31, 4,018 rows).

Because the calendar always ends on 31 December, the last hire or termination date is **not** the last calendar date. This is why `[Data As Of]` exists.

```DAX
Calendar =
VAR _HireDates =
    SELECTCOLUMNS (
        FILTER (
            Employees,
            NOT ISBLANK ( Employees[Hire Date] )
        ),
        "EventDate",
            DATE (
                YEAR ( Employees[Hire Date] ),
                MONTH ( Employees[Hire Date] ),
                DAY ( Employees[Hire Date] )
            )
    )
VAR _TerminationDates =
    SELECTCOLUMNS (
        FILTER (
            Employees,
            NOT ISBLANK ( Employees[Termination Date] )
        ),
        "EventDate",
            DATE (
                YEAR ( Employees[Termination Date] ),
                MONTH ( Employees[Termination Date] ),
                DAY ( Employees[Termination Date] )
            )
    )
VAR _AllDates =
    UNION ( _HireDates, _TerminationDates )
VAR _MinDate =
    MINX ( _AllDates, [EventDate] )
VAR _MaxDate =
    MAXX ( _AllDates, [EventDate] )
RETURN
    ADDCOLUMNS (
        CALENDAR (
            DATE ( YEAR ( _MinDate ), 1, 1 ),
            DATE ( YEAR ( _MaxDate ), 12, 31 )
        ),
        "Year", YEAR ( [Date] ),
        "Quarter", "Q" & QUARTER ( [Date] ),
        "Quarter Number", QUARTER ( [Date] ),
        "Month Number", MONTH ( [Date] ),
        "Month Name", FORMAT ( [Date], "MMMM" ),
        "Month Short", FORMAT ( [Date], "MMM" ),
        "Year-Month", FORMAT ( [Date], "MMM yyyy" ),
        "YearMonth Sort", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
        "Day", DAY ( [Date] ),
        "Day Name", FORMAT ( [Date], "dddd" ),
        "Day of Week Number", WEEKDAY ( [Date], 2 ),
        "Week Number", WEEKNUM ( [Date], 2 ),
        "Is Weekend", WEEKDAY ( [Date], 2 ) > 5,
        "Start of Month", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 ),
        "End of Month", EOMONTH ( [Date], 0 )
    )
```

**Output columns:** Date, Year, Quarter, Quarter Number, Month Number, Month Name, Month Short, Year-Month, YearMonth Sort, Day, Day Name, Day of Week Number, Week Number, Is Weekend, Start of Month, End of Month.

### `Measures_`

An empty table used only as a container for measures.

```DAX
Measures_ = { BLANK () }
```

---

## Calculated column

### `Employees[Channel Type (groups)]`

Groups the recruitment channel type into five reporting categories. Blank values are labeled `(Blank)`; any value not listed explicitly (Agency, Event, Internal, Unknown) falls into `Other`.

```DAX
Channel Type (groups) =
SWITCH (
    TRUE,
    ISBLANK ( 'Employees'[Channel Type] ), "(Blank)",
    'Employees'[Channel Type] IN { "Direct" }, "Direct",
    'Employees'[Channel Type] IN { "Job Board" }, "Job Board",
    'Employees'[Channel Type] IN { "Referral" }, "Referral",
    'Employees'[Channel Type] IN { "Social Network" }, "Social Network",
    "Other"
)
```

---

## Measures by display folder

| # | Folder | Measures |
|---|---|---|
| 1 | Workforce & Headcount | Active Employees, Approved Headcount, Vacancies, Vacancy %, Vacancy Status, Female % |
| 2 | Salary | Avg Salary, Total Payroll |
| 3 | Hires | Total Hires, Hires 2026, Hires 2025, Hires 2025 YTD, Hires This Month |
| 4 | Hiring Quota | Hiring Quota 2026, Quota Fill %, Quota Status |
| 5 | Retention | Active Hires 2026, Active Hire Retention %, Retention Status |
| 6 | Recruitment Channels | LinkedIn Hires, LinkedIn Share % |
| 7 | Exits | Total Exits, Exits 2026, Exits 2025 YTD, Exits This Month, Exits Rate % |
| 8 | Growth & YoY | Hires YoY %, Hires YoY % (Month), Hires Trend, Exits YoY %, Exits Trend, Net Growth 2026, Net Growth 2025, Net YoY %, Net Trend |
| 9 | Card Footers | Hires Card Footer, Exits Card Footer, Net Growth Card Footer, Exit Rate Card Footer, Data As Of |

### 1. Workforce & Headcount

#### Active Employees
Number of employees whose status is *Active*. This is the headcount used across the whole report.

```DAX
Active Employees =
COUNTX (
    Employees,
    IF ( Employees[Employee Status] = "Active", Employees[Employee ID] )
)
```

#### Approved Headcount
Total approved positions for **2026** from the `Quota` table.

```DAX
Approved Headcount =
SUMX (
    Quota,
    IF ( Quota[Year] = 2026, Quota[Approved Headcount] )
)
```

#### Vacancies
Approved positions that are not filled by an active employee.

```DAX
Vacancies = [Approved Headcount] - [Active Employees]
```

#### Vacancy %
Vacancies as a share of the approved headcount.

```DAX
Vacancy % = DIVIDE ( [Vacancies], [Approved Headcount], 0 )
```

#### Vacancy Status
Rule-based flag used for conditional formatting in the Department Table.

```DAX
Vacancy Status =
IF (
    [Vacancy %] >= 0.1, "Critical",
    IF ( [Vacancy %] >= 0.07, "Attention", "Normal" )
)
```

#### Female %
Share of active employees who are female. For each employee row, `[Active Employees]` is evaluated through context transition, so only active female employees are counted in the numerator.

```DAX
Female % =
DIVIDE (
    COUNTX (
        Employees,
        IF ( Employees[Gender] = "Female", [Active Employees] )
    ),
    [Active Employees],
    0
)
```

---

### 2. Salary

#### Avg Salary
Average salary of active employees, excluding records flagged as `Invalid` (zero values, extreme outliers).

```DAX
Avg Salary =
CALCULATE (
    AVERAGE ( Employees[Salary] ),
    Employees[Salary Check] <> "Invalid",
    Employees[Employee Status] = "Active"
)
```

#### Total Payroll
Sum of salaries of active employees, excluding `Invalid` records.

```DAX
Total Payroll =
CALCULATE (
    SUM ( Employees[Salary] ),
    Employees[Employee Status] = "Active",
    Employees[Salary Check] <> "Invalid"
)
```

---

### 3. Hires

#### Total Hires
Base hire measure. Every row in `Employees` is one hire, so counting rows within the current `Calendar` context (through the active `Hire Date` relationship) gives the number of hires in that period.

```DAX
Total Hires = COUNTROWS ( 'Employees' )
```

#### Hires 2026
Hires made in calendar year 2026 (1 January to the last date in the data).

```DAX
Hires 2026 =
CALCULATE ( [Total Hires], Calendar[Year] = 2026 )
```

#### Hires 2025
Hires made in the **full** calendar year 2025. Used for the month-by-month comparison line chart and for `Hires YoY % (Month)`.

```DAX
Hires 2025 =
CALCULATE ( [Total Hires], 'Calendar'[Year] = 2025 )
```

#### Hires 2025 YTD
Hires of the **same period of the previous year**: from 1 January 2025 to the same day and month as `[Data As Of]`, one year earlier. This keeps the comparison like-for-like, because 2026 data ends in October.

```DAX
Hires 2025 YTD =
VAR _PYEnd = EDATE ( [Data As Of], -12 )
RETURN
    CALCULATE (
        [Total Hires],
        DATESBETWEEN ( 'Calendar'[Date], DATE ( 2025, 1, 1 ), _PYEnd )
    )
```

#### Hires This Month
Hires from the first day of the month of `[Data As Of]` up to `[Data As Of]`. "This month" therefore means the **last month in the data**, not the calendar month of today.

```DAX
Hires This Month =
VAR _Start = DATE ( YEAR ( [Data As Of] ), MONTH ( [Data As Of] ), 1 )
RETURN
    CALCULATE (
        [Total Hires],
        DATESBETWEEN ( 'Calendar'[Date], _Start, [Data As Of] )
    )
```

---

### 4. Hiring Quota

#### Hiring Quota 2026
Total number of hires planned for 2026 (from `Quota`).

```DAX
Hiring Quota 2026 =
SUMX (
    Quota,
    IF ( Quota[Year] = 2026, Quota[Hiring Quota] )
)
```

#### Quota Fill %
Share of the 2026 hiring quota that has been fulfilled.

```DAX
Quota Fill % = DIVIDE ( [Hires 2026], [Hiring Quota 2026], 0 )
```

#### Quota Status
Status label for the quota progress.

```DAX
Quota Status =
IF (
    [Quota Fill %] >= 1, "Plan is filled",
    IF ( [Quota Fill %] > 0.7, "Normal", "Behind Target" )
)
```

---

### 5. Retention

#### Active Hires 2026
2026 hires who are still *Active*. The `+ 0` turns a blank into `0`, so a channel where people were hired but nobody stayed shows `0` (a real result) instead of an empty cell. The `IF` keeps the result blank when there were no hires at all in the current selection.

```DAX
Active Hires 2026 =
IF (
    [Hires 2026] > 0,
    CALCULATE ( [Hires 2026], Employees[Employee Status] = "Active" ) + 0
)
```

#### Active Hire Retention %
Share of 2026 hires who are still with the company. No alternate result is given to `DIVIDE`, so the measure is blank when there are no hires, instead of showing a misleading 0%.

```DAX
Active Hire Retention % = DIVIDE ( [Active Hires 2026], [Hires 2026] )
```

#### Retention Status
Flags channels (or any slice) where fewer than 80 % of new hires have stayed. Returns blank when retention cannot be calculated.

```DAX
Retention Status =
IF (
    ISBLANK ( [Active Hire Retention %] ), BLANK (),
    IF ( [Active Hire Retention %] < 0.8, "Risk", "Normal" )
)
```

---

### 6. Recruitment Channels

#### LinkedIn Hires
2026 hires that came through LinkedIn.

```DAX
LinkedIn Hires =
CALCULATE ( [Hires 2026], ( Employees[Recruitment Channel] = "LinkedIn" ) )
```

#### LinkedIn Share %
LinkedIn's share of all 2026 hires.

```DAX
LinkedIn Share % = DIVIDE ( [LinkedIn Hires], [Hires 2026], 0 )
```

---

### 7. Exits

#### Total Exits
Base exit measure. Activates the **inactive** relationship `Employees[Termination Date]` → `Calendar[Date]`, so the same calendar that groups hires now groups exits by the date people left.

```DAX
Total Exits =
CALCULATE (
    COUNTROWS ( 'Employees' ),
    USERELATIONSHIP (
        'Calendar'[Date],
        'Employees'[Termination Date]
    )
)
```

#### Exits 2026
Exits in calendar year 2026.

```DAX
Exits 2026 =
CALCULATE ( [Total Exits], 'Calendar'[Year] = 2026 )
```

#### Exits 2025 YTD
Exits of the same period of the previous year (1 January 2025 to one year before `[Data As Of]`).

```DAX
Exits 2025 YTD =
VAR _PYEnd = EDATE ( [Data As Of], -12 )
RETURN
    CALCULATE (
        [Total Exits],
        DATESBETWEEN ( 'Calendar'[Date], DATE ( 2025, 1, 1 ), _PYEnd )
    )
```

#### Exits This Month
Exits from the first day of the month of `[Data As Of]` up to `[Data As Of]`.

```DAX
Exits This Month =
VAR _Start = DATE ( YEAR ( [Data As Of] ), MONTH ( [Data As Of] ), 1 )
RETURN
    CALCULATE (
        [Total Exits],
        DATESBETWEEN ( 'Calendar'[Date], _Start, [Data As Of] )
    )
```

#### Exits Rate %
2026 exits relative to the current number of active employees.

```DAX
Exits Rate % = DIVIDE ( [Exits 2026], [Active Employees], 0 )
```

---

### 8. Growth & YoY

#### Hires YoY %
Percentage change of 2026 hires versus the same period of 2025.

```DAX
Hires YoY % =
DIVIDE (
    [Hires 2026] - [Hires 2025 YTD],
    [Hires 2025 YTD],
    0
)
```

#### Hires YoY % (Month)
Year-over-year change for a **single month**, used in the *ToolTip Month* page. It compares `[Hires 2026]` with the full-year `[Hires 2025]` measure, which keeps the month of the hovered point. `[Hires 2025 YTD]` cannot be used here: it replaces the date filter with a fixed 1 January to `[Data As Of]` window, so a single month would be compared with the whole period (for example, 10 hires in April against 87 year-to-date gives a meaningless -88.5%). The result is blank for months with no 2026 data.

```DAX
Hires YoY % (Month) =
IF (
    ISBLANK ( [Hires 2026] ), BLANK (),
    DIVIDE ( [Hires 2026] - [Hires 2025], [Hires 2025] )
)
```

#### Hires Trend
Trend arrow for hires.

```DAX
Hires Trend =
SWITCH (
    TRUE (),
    [Hires 2026] > [Hires 2025 YTD], "▲ increase",
    [Hires 2026] < [Hires 2025 YTD], "▼ decrease",
    "► flat"
)
```

#### Exits YoY %
Percentage change of 2026 exits versus the same period of 2025.

```DAX
Exits YoY % =
DIVIDE (
    [Exits 2026] - [Exits 2025 YTD],
    [Exits 2025 YTD]
)
```

#### Exits Trend
Trend arrow for exits.

```DAX
Exits Trend =
SWITCH (
    TRUE (),
    [Exits 2026] > [Exits 2025 YTD], "▲ increase",
    [Exits 2026] < [Exits 2025 YTD], "▼ decrease",
    "► flat"
)
```

#### Net Growth 2026
Net change of the workforce from hiring and attrition in 2026 (hires minus exits).

```DAX
Net Growth 2026 = [Hires 2026] - [Exits 2026]
```

#### Net Growth 2025
Net change for the comparison period.

```DAX
Net Growth 2025 = [Hires 2025 YTD] - [Exits 2025 YTD]
```

#### Net YoY %
Percentage change of net growth versus the comparison period.

```DAX
Net YoY % =
DIVIDE (
    [Net Growth 2026] - [Net Growth 2025],
    [Net Growth 2025],
    0
)
```

#### Net Trend
Trend arrow for net growth, based on the sign of the difference.

```DAX
Net Trend =
SWITCH (
    SIGN ( [Net Growth 2026] - [Net Growth 2025] ),
    1, "▲ increase",
    -1, "▼ decrease",
    "► flat"
)
```

---

### 9. Card Footers

Text measures used as the footer line of KPI cards. Each combines a trend arrow, the prior-year value and the year-over-year change into one dynamic string. The folder also holds the `Data As Of` helper.

#### Data As Of
The latest date present in the data: the later of the last hire date and the last termination date. `ALL ( Employees )` removes slicer and cross-filter selections, so the date is the same on every page and for every selection. It is the anchor for all year-to-date and "this month" measures.

```DAX
Data As Of =
VAR _LastHire =
    CALCULATE ( MAX ( Employees[Hire Date] ), ALL ( Employees ) )
VAR _LastExit =
    CALCULATE ( MAX ( Employees[Termination Date] ), ALL ( Employees ) )
RETURN
    MAX ( _LastHire, _LastExit )
```

#### Hires Card Footer

```DAX
Hires Card Footer =
[Hires Trend]
    & "  |  2025: " & FORMAT ( [Hires 2025 YTD], "#,0" )
    & "  |  " & FORMAT ( [Hires YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Exits Card Footer

```DAX
Exits Card Footer =
[Exits Trend]
    & "  |  2025: " & [Exits 2025 YTD]
    & "  |  " & FORMAT ( [Exits YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Net Growth Card Footer

```DAX
Net Growth Card Footer =
[Net Trend]
    & "  |  2025: "
    & FORMAT ( [Net Growth 2025], "#,0" )
    & "  |  "
    & FORMAT ( [Net YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Exit Rate Card Footer

```DAX
Exit Rate Card Footer =
[Exits 2026] & " exits  |  " & [Active Employees] & " active"
```

---

## Measure dependency map

Base measures sit at the top; every other measure is built on them.

```mermaid
flowchart TD
    subgraph Base
        AE[Active Employees]
        AH[Approved Headcount]
        TH[Total Hires]
        TE[Total Exits]
        HQ[Hiring Quota 2026]
        DAO[Data As Of]
    end

    AH --> V[Vacancies]
    AE --> V
    V --> VP[Vacancy %]
    AH --> VP
    VP --> VS[Vacancy Status]
    AE --> FP[Female %]

    TH --> H26[Hires 2026]
    TH --> H25[Hires 2025]
    TH --> H25Y[Hires 2025 YTD]
    TH --> HTM[Hires This Month]
    DAO --> H25Y
    DAO --> HTM

    H26 --> QF[Quota Fill %]
    HQ --> QF
    QF --> QS[Quota Status]

    H26 --> AH26[Active Hires 2026]
    AH26 --> RET[Active Hire Retention %]
    H26 --> RET
    RET --> RS[Retention Status]

    H26 --> LH[LinkedIn Hires]
    LH --> LS[LinkedIn Share %]
    H26 --> LS

    TE --> E26[Exits 2026]
    TE --> E25Y[Exits 2025 YTD]
    TE --> ETM[Exits This Month]
    DAO --> E25Y
    DAO --> ETM
    E26 --> ER[Exits Rate %]
    AE --> ER

    H26 --> HY[Hires YoY %]
    H25Y --> HY
    H26 --> HYM["Hires YoY % (Month)"]
    H25 --> HYM
    H26 --> HT[Hires Trend]
    H25Y --> HT
    E26 --> EY[Exits YoY %]
    E25Y --> EY
    E26 --> ET[Exits Trend]
    E25Y --> ET

    H26 --> NG26[Net Growth 2026]
    E26 --> NG26
    H25Y --> NG25[Net Growth 2025]
    E25Y --> NG25
    NG26 --> NY[Net YoY %]
    NG25 --> NY
    NG26 --> NT[Net Trend]
    NG25 --> NT

    HT --> HCF[Hires Card Footer]
    HY --> HCF
    ET --> ECF[Exits Card Footer]
    EY --> ECF
    NT --> NCF[Net Growth Card Footer]
    NY --> NCF
```

---

## Status thresholds

| Measure | Condition | Label |
|---|---|---|
| Vacancy Status | Vacancy % ≥ 10 % | **Critical** |
| | 7 % ≤ Vacancy % < 10 % | **Attention** |
| | Vacancy % < 7 % | Normal |
| Quota Status | Quota Fill % ≥ 100 % | **Plan is filled** |
| | 70 % < Quota Fill % < 100 % | Normal |
| | Quota Fill % ≤ 70 % | **Behind Target** |
| Retention Status | Active Hire Retention % < 80 % | **Risk** |
| | Active Hire Retention % ≥ 80 % | Normal |
| | Not calculable (no hires) | blank |
| Hires / Exits / Net Trend | current > comparison | ▲ increase |
| | current < comparison | ▼ decrease |
| | equal | ► flat |

---

## Design notes and known limitations

These are deliberate simplifications or open points, documented so the model can be read honestly.

| Topic | Note |
|---|---|
| Hard-coded years | `2026` and `2025` are written inside several measures. A new reporting year requires editing them (a `Reporting Year` measure based on `[Data As Of]` would remove this). |
| Like-for-like comparison | The 2025 comparison measures stop at the same day and month as `[Data As Of]`. The report therefore compares 1 Jan to 19 Oct in both years. `Hires 2025` (full year) is kept only for the monthly line chart. |
| Vacancies and quota | The `Quota` table has only year and department. Office, employment type, level and generation selections cannot apply to `Approved Headcount`, `Vacancies` or `Vacancy %`. In the Overview page, interactions from those fields to the vacancy cards and the Department Table are turned off. As a result, when such a field is selected, `Active Employees` changes but `Vacancies` does not, so the cards no longer add up (`Approved Headcount - Active Employees`). Use the Division selection for vacancy analysis. |
| Quota Fill % | `DIVIDE` returns 0 when no quota exists in the selection, so `Quota Status` can read "Behind Target" for such slices. The quota is not split by recruitment channel, so selecting a channel (for example Social Network, 29 hires) compares that channel's hires with the full quota of 144 and gives a misleading 20.1%. Read this card only without a channel selection. |
| Exits Rate % | Divides year-to-date exits by the **current** number of active employees. It is not an annualized attrition rate and does not use average headcount. |
| Internal transfers | Rows with `Recruitment Channel = "Internal Transfer"` are counted in `Total Hires`, although they are not external hires. |
| Pre-computed Excel columns | `Hire YTD` and `Exit YTD` flags exist in the source file but are not used. Year-to-date logic is calculated in DAX instead. |
| Formats | `Exits YoY %` and `Hires YoY %` use different decimal places; `Net YoY %` has no format string. |
