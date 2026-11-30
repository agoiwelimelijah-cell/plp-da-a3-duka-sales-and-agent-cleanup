# Duka Sales Exploration and Agent Network Clean-Up

Repository: `plp-da-a3-duka-sales-and-agent-cleanup`

## Overview of Engagements

1. **Engagement 1 · Duka Electronics (Jan–Jun 2026):** Exploratory half-year sales analysis across five Kenyan branches (`Nairobi`, `Mombasa`, `Kisumu`, `Nakuru`, `Eldoret`) and three sales channels (`In-Store`, `Online`, `Phone`), paired with a reconciled Excel workbook using `SUMIFS`, `XLOOKUP`, and a Branch × Channel Pivot summary.
2. **Engagement 2 · Mobile Money Agent Network:** Six-dimension data-quality audit, reusable cleaning module (`cleaning_pipeline.py`), left-join merge with the 20-agent register, county/weekly aggregations, and a Data Quality & Kenya Data Protection Act (2019) compliance report.

## Repository Structure

- `generate_data.py` — Regenerates raw datasets (`duka_sales.csv`, `agents.csv`, `agent_transactions.csv`) using seeds `2026` and `44`. Raw CSVs are excluded from version control via `.gitignore`.
- `duka_sales_exploration.ipynb` — Engagement 1 exploration, derived columns, Tasks 3–7, Excel reconciliation, and Executive Summary.
- `excel/duka_branch_summary.xlsx` — Reconciled Excel summary (`SUMIFS`, `XLOOKUP`, Branch × Channel matrix).
- `outputs/premium_online_coast_capital.csv` — Filtered Premium Online orders for Nairobi & Mombasa (`index=False`).
- `cleaning_pipeline.py` — Reusable `clean_agent_data(txns, agents)` pipeline returning `(clean_df, log)`.
- `agent_cleanup.ipynb` — Engagement 2 audit table, pipeline execution, validation, county/weekly tables, and Data Quality Report.
- `outputs/agent_transactions_clean.csv` — Cleaned, deduplicated, merged transaction dataset.
- `requirements.txt` — Python dependencies (`pandas`, `numpy`, `openpyxl`, `jupyter`, `nbformat`).

## How to Regenerate Data & Run Notebooks

```bash
pip install -r requirements.txt
python generate_data.py
jupyter nbconvert --to notebook --execute --inplace duka_sales_exploration.ipynb
jupyter nbconvert --to notebook --execute --inplace agent_cleanup.ipynb
```

## Duka Electronics Executive Summary

- **Total Half-Year Scale:** Duka Electronics generated **KES 33,104,500** across **1,000 orders** (1,695 units) between January and June 2026, averaging **KES 33,105** per order.
- **Branch Concentration:** **Nairobi** led all branches with **KES 12,094,800** (**36.5%** of total revenue across 373 orders), followed by **Kisumu** at **KES 5,787,100**.
- **Revenue vs. Volume Mix:** High-ticket electronics drove top-line sales—led by **Samsung 55" 4K Smart TV** at **KES 6,850,000**—whereas low-cost accessories led unit volume, with **SanDisk 128GB Flash Drive** selling **282 units**.
- **Monthly & Day-of-Week Cadence:** Revenue peaked in **Mar 2026** (**KES 6,544,250**) and dipped in **Feb 2026** (**KES 3,660,350**), a **78.8%** gap, while weekday orders accounted for **702** transactions (**KES 33,636** AOV) vs. **298** on weekends (**KES 31,852** AOV).
- **Coast & Capital Premium Online Segment:** Online Premium orders (unit price >= KES 28,000) in Nairobi and Mombasa contributed **73 orders** totalling **KES 5,614,000** (**17.0%** of company revenue).

## Agent Network Row Count (Before vs. After Cleaning)

| Stage | Row Count | Notes |
|---|---:|---|
| Raw `agent_transactions.csv` | 612 | Contains 12 duplicate `txn_id` rows, 20 missing/`"N/A"` amounts, 5 slash dates, mixed `txn_type` casing, 5 KES 250,000 spikes, and 8 `AG099` records |
| Cleaned `outputs/agent_transactions_clean.csv` | 600 | 0 duplicate `txn_id`s; canonical `Deposit`/`Withdrawal` types; ISO `txn_date`; `amount_imputed` & `is_outlier` flags; left-joined `county` |
