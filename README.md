# SBTi and CSRD Climate Reporting Automation

Synthetic-data learning project built for interview preparation. Industry-style pipeline with validation, KPI computation, forecasting, anomaly detection and drift monitoring. No production or employer data is used.

## Architecture
```mermaid
flowchart LR
 A[Synthetic source] --> B[Validation gate] --> C[KPI computation] --> D[Forecast and anomalies] --> E[Drift monitoring] --> F[Reporting]
```

## What it does
- Automated target tracking tables for baseline, current year and reduction pathway.
- Checked disclosure completeness against CSRD style datapoint lists.
- Generated stakeholder summaries with drift alerts on missing client data.

## Technologies
Python, SQL, Power BI, Reporting

## Run
```bash
python3 main.py
python3 -m unittest test_main.py
```
