# Automated Monthly Reports

[![CI](https://github.com/akispash/automated-monthly-reports/actions/workflows/ci.yml/badge.svg)](https://github.com/akispash/automated-monthly-reports/actions/workflows/ci.yml)

A modular Python ETL utility that parses, cleans, and aggregates fleet route Excel workbooks to generate ranked monthly financial and operational summaries.

## Key Features
- **Flexible ETL Parsing:** Ingests structured Excel workbooks with configurable sheet names and column mappings.
- **Dual Processing Flows:** Supports both pre-grouped summary sheets (Flow A) and wide matrix schedules mapped against fare tables (Flow B).
- **Automated CLI:** Includes a command-line wrapper with automatic layout detection and explicit execution modes.
- **Quality Assurance:** Backed by automated unit tests (`pytest`) and GitHub Actions CI.

## Quickstart
```bash
git clone https://github.com
cd automated-monthly-reports
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate.ps1
pip install -e .
pip install -r requirements.txt
```

## Usage
```bash
python -m automated_monthly_reports.report_cli --input "input_routes.xlsx" --output "monthly_summary.xlsx"
```

## Testing & Security Practices
Run the automated test suite locally:
```bash
pytest
```
- **Data Integrity:** Validates schema structure and handles missing values safely during aggregation.
- **Local Execution:** Processes sensitive operational and financial spreadsheets offline without exposing data to external endpoints.
