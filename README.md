# 📊 Excel Portfolio

A comprehensive collection of Microsoft Excel exercises, formulas, and real-world assignments completed during a **Data Science training program** — covering fundamentals through advanced Power Query transformations and pivot tables.

---

## 📁 Project Structure

```
excel-portfolio/
├── fundamentals/        # Excel basics, filters, class challenges
├── formulas/            # IF, COUNTIF, SUMIF, conditional formatting
├── lookups/             # VLOOKUP, XLOOKUP, date functions
├── pivot-tables/        # Pivot table exercises
├── power-query/         # Power Query transformations + datasets
│   └── sales-data/      # Multi-year sales data for append/merge
├── assignments/         # Real-world case study projects
├── reference/           # Practice files, tips & documentation
├── .gitignore
└── README.md
```

> **Note:** Each exercise includes a **before** (starter) and **after** (completed) version — single-letter suffix = before, double-letter suffix = after (e.g., `EX2c` = before, `EX2cc` = after).

---

## 📋 Fundamentals (EX1)

| # | Topic | Skills |
|---|-------|--------|
| 1 | Excel for Everyone (EfE) | Workbook navigation, cell formatting, basic operations |
| 2 | Filter Exercise | Auto-filter, custom filters, data sorting |
| 8 | Class Challenges | Comprehensive skills review |

---

## 📋 Formulas (EX2)

| # | Topic | Key Functions |
|---|-------|---------------|
| 3 | Flash Fill | Pattern recognition, auto-fill |
| 4 | Remove Duplicates | Data cleaning, deduplication |
| 5 | IF Questions | `IF()`, logical tests |
| 6 | Nested IF | `IF(IF())`, complex conditions |
| 7 | Conditional Formatting | Rules, color scales, icon sets |
| 9 | COUNTIF | `COUNTIF()`, single-criteria counting |
| 10 | SUMIF | `SUMIF()`, conditional summing |
| 11 | AVERAGEIF | `AVERAGEIF()`, conditional averages |
| 12 | SUMIFS | `SUMIFS()`, multi-criteria summing |
| 13 | COUNTIFS | `COUNTIFS()`, multi-criteria counting |
| 14 | MAXIFS | `MAXIFS()`, conditional maximum |
| 15 | MINIFS | `MINIFS()`, conditional minimum |
| 16 | AND / OR | `AND()`, `OR()`, compound logic |
| 17 | ISBLANK | `ISBLANK()`, error handling |

---

## 📋 Lookups (EX3)

| # | Topic | Key Functions |
|---|-------|---------------|
| 18 | VLOOKUP | `VLOOKUP()`, vertical lookups |
| 19 | XLOOKUP | `XLOOKUP()`, modern lookup replacement |
| 20 | Date Functions | `DAY()`, `MONTH()`, `YEAR()`, date calculations |

---

## 📋 Pivot Tables (EX4)

| # | Topic | Skills |
|---|-------|--------|
| 21 | Pivot Table Questions | PivotTable creation, grouping, calculated fields, slicers |

---

## 📋 Power Query

| # | Topic | Skills |
|---|-------|--------|
| 22 | Classwork 4 | Power Query Editor fundamentals |
| 23 | Column Test | Column operations, split, merge |
| 24 | Unpivot | Unpivot columns, data reshaping |
| 25 | Vehicle Sales | Global data transformation |
| 26 | AmazingMart EU | Large dataset — append, merge, clean |
| 27 | API Data from Web | Importing data from web APIs |
| 28 | Data Analyst Test | End-to-end Power Query challenge |
| — | Sales Data (2016–2019) | Multi-file append exercise |
| — | source-data/ | Raw source workbook for the Vehicle Sales exercise (`PersonalVehicleSalesGlobal.xlsx`) |

> **Note on refreshable queries:** `PQE_Answer_Classwork4.xlsx`, `26_EXaa_P1-AmazingMartEU2.xlsx`,
> and `25_EXaa_PersonalVehicleSalesGlobal.xlsx` load data from other files in this repo
> (`sales-data/`, a sibling workbook, and `source-data/` respectively). Power Query has no
> built-in "relative to this workbook" path syntax, so each of these three files carries a
> hidden `PQPath` sheet holding `=CELL("filename",A1)` and a `WorkbookPath` defined name —
> together these let the query resolve its own folder at refresh time, so **Data > Refresh
> All** works no matter where this repo is cloned to. Everything else in this repo is
> query-free or sources only from its own workbook.

---

## 📋 Assignments — Real-World Case Studies

| # | Project | Description |
|---|---------|-------------|
| 29 | **JP Morgan** — Client Investment Portfolio | Analyze investment returns, portfolio allocation |
| 30 | **Lenskart** — Product Sales & Inventory | Sales trends, inventory analysis, product performance |
| 31 | **Order Cost & Discount Calculations** | Cost formulas, discount tiers, order totals |
| 32 | **BrowserStack** — Subscription Expiry & Renewal | Renewal forecasting, expiry date analysis |

---

## 📚 Reference Materials

| File | Description |
|------|-------------|
| ExcelPracticeFile.xlsx | General practice workbook |
| Left.xlsx | `LEFT()`, `RIGHT()`, `MID()` text functions |
| modern_excel_functions.xlsx | Modern dynamic array functions (FILTER, SORT, UNIQUE) |
| Microsoft Excel Tips & Tricks.pdf | Comprehensive tips reference (4.8 MB) |
| API Data from Web (docx) | Web data import documentation |

---

## 🔧 Skills Covered

- **Formulas & Functions** — IF, COUNTIF, SUMIF, AVERAGEIF, MAXIFS, MINIFS, VLOOKUP, XLOOKUP
- **Data Cleaning** — Flash Fill, Remove Duplicates, Text-to-Columns
- **Conditional Formatting** — Rules, color scales, data bars, icon sets
- **Pivot Tables** — Grouping, calculated fields, slicers, pivot charts
- **Power Query (M)** — Import, transform, append, merge, unpivot, web API data
- **Logical Functions** — AND, OR, nested IF, ISBLANK, error handling
- **Date Functions** — DAY, MONTH, YEAR, date arithmetic

---

## 📌 How to Use

1. Open any `.xlsx` file in **Microsoft Excel** (2016 or later recommended)
2. Files with single-letter suffix (e.g., `EX2c`) are **starter files** — try solving first
3. Files with double-letter suffix (e.g., `EX2cc`) are **completed solutions**
4. Assignment PDFs contain instructions for the corresponding exercises

---

## 📜 License

This repository contains coursework completed as part of a data analytics training program. For educational reference only.

> **Disclaimer:** All assignment datasets (JP Morgan, Lenskart, BrowserStack) contain **mock/practice data** provided for educational purposes. No proprietary or confidential company data is included.
