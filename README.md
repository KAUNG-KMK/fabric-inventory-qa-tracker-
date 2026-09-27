# Fabric Inventory & Quality Grading Tracker

A portfolio rebuild of the inventory-tracking and quality-grading workflow I ran as an **Inventory Management Volunteer at Shwe Zin Aye Garment and General Trading Coop** (Mar–Sep 2022), where 150+ garment fabric samples (men's, women's, and children's) were tracked and graded on physical properties under the supervision of a QA engineer, originally recorded in Microsoft Access.

This project rebuilds that workflow in Excel: a representative sample dataset (not the coop's actual records) with the same structure, spec thresholds, and reporting logic used on the job.

## What it does

- **QC Specifications** — editable min/max thresholds for weight, thickness, tensile strength, bursting strength, and pilling resistance.
- **Quality Grading** — per-sample test results, automatically checked against the spec thresholds (Pass/Fail per property) and rolled up into an overall grade (A/B/C) via formula — no hardcoded results.
- **Inventory Log** — one row per sample (category, garment type, fabric type, quantity, supplier, date received), with its grade pulled live from the Quality Grading sheet via `INDEX`/`MATCH`.
- **Stock & QA Report** — a daily-stock-style dashboard: grade distribution, pass rate by property, and unit breakdowns by category, with charts — the kind of report this role prepared for the marketing and finance teams.

## Files

| File | Description |
|---|---|
| `Fabric_Inventory_QA_Tracker.xlsx` | The full interactive workbook — open in Excel to see the live formulas, conditional formatting, and charts. |
| `data/inventory_log.csv` | Flat export of the Inventory Log tab. |
| `data/quality_grading.csv` | Flat export of the Quality Grading tab. |
| `data/qc_specifications.csv` | Flat export of the QC Specifications tab. |

## Tech / skills demonstrated

Spreadsheet formula design (`INDEX`/`MATCH`, `COUNTIF`/`COUNTIFS`, `SUMIF`), conditional formatting, data validation, structured QA/inventory reporting, and dashboarding — skills applied on the job using Microsoft Access and rebuilt here in Excel for portfolio purposes.

## Note on the data

Sample data in this repo is randomly generated to match realistic ranges for demonstration purposes. It is not the original coop's data.

---
**Kaung Min Khant** · Toronto Metropolitan University · Chemical Engineering (Co-op)
[github.com/KAUNG-KMK](https://github.com/KAUNG-KMK)
