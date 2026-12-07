# Cloud Banking & Financial Metrics Dashboard

A SQL and SQLite analytics project that models quarterly department budgets and financial transactions, checks data integrity, and produces a department-level KPI summary for reporting workflows.

## Project Goals
- Organize department, budget, and transaction data in a relational schema.
- Validate key relationships and identify potential data-quality issues.
- Compare actual spending with quarterly budgets.
- Calculate dollar and percentage variances.
- Classify departments using budget-risk indicators.

## Technology
- **Database:** SQLite
- **Query language:** SQL
- **Validation:** SQL integrity queries
- **Automated testing:** Python `unittest`
- **Reporting:** KPI view suitable for BI/reporting workflows

## Data Model
| Table | Purpose |
|---|---|
| `departments` | Department name and region |
| `quarterly_budgets` | Department budget by fiscal quarter |
| `financial_transactions` | Transaction ledger reference and actual spend by department and quarter |

Primary and foreign keys define relationships. Budget amounts must be greater than zero, and transaction amounts must be zero or greater. Each department can have one budget record per fiscal quarter.

## Analytics & KPI Logic
The SQL script creates `vw_department_kpi_summary`. It aggregates transactions by department and fiscal quarter, then joins actual spend to each department's budget.

The view returns department, region, fiscal quarter, budget, actual spend, dollar variance, percentage variance, and a risk indicator.

| Condition | Classification |
|---|---|
| Actual spend exceeds budget by more than 10% | `HIGH_VARIANCE_RISK` |
| Actual spend exceeds budget by up to 10% | `WATCHLIST` |
| Actual spend is at or below budget | `ON_TARGET` |

## Data Integrity Checks
Run `sql/02_data_integrity_checks.sql` to inspect unmatched department references, duplicate ledger IDs, and null or non-positive budget amounts. Each query should return zero rows when its check passes.

## Repository Structure
```text
├── data/
│   └── seed.sql
├── sql/
│   ├── 01_schema.sql
│   ├── 02_data_integrity_checks.sql
│   └── 03_kpi_and_variance_views.sql
├── tests/
│   └── test_dashboard_sql.py
└── .github/workflows/
    └── tests.yml
```

## Run the SQL Workflow
From the repository root, open SQLite:
```bash
sqlite3
```
Then run:
```sql
.read sql/01_schema.sql
.read data/seed.sql
.read sql/02_data_integrity_checks.sql
.read sql/03_kpi_and_variance_views.sql
SELECT * FROM vw_department_kpi_summary;
```

The included synthetic seed data uses two departments for fiscal quarter `2026-Q3`.

## Run Automated Tests
```bash
python -m unittest discover -s tests -v
```
The suite contains **5 SQL integration tests** covering KPI row count, aggregation before joining, variance and risk classification, under-budget classification, and integrity checks.

## Continuous Integration
GitHub Actions runs the SQL integration tests on pushes and pull requests using Python 3.12.

## Scope & Assumptions
This is a portfolio analytics model using a small synthetic dataset. Risk labels are simple threshold-based indicators for demonstration, not formal credit, regulatory, or enterprise risk ratings. The repository contains SQL and tests; it does not include a published interactive Power BI or Tableau dashboard.
