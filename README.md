# Flagging Orders at Risk of a Negative Review: Olist E-Commerce

**Author:** Atul Gupta · **Course:** BAN 6003: Data Management and Analytics Integration · **Date:** December 2026

## Business question

Using only information available when an order is delivered, which Olist orders are most likely to receive a negative (1-2 star) review, and which delivery, order, seller and payment characteristics are associated with that risk?

The intended user is the customer support team. They need to decide each day which recently delivered orders should get a proactive follow-up, with an assumed capacity of at most 10% of delivered orders.

## Approach

1. **Profiling:** checked the size, data types, keys, grain, missing values, suspicious values and category consistency of all nine raw tables.
2. **Cleaning and transformation:**
   - completed the Portuguese-to-English category mapping
   - flagged 77 orders with impossible date orderings
   - left unobserved outcomes missing instead of filling them in
   - built delivery, complexity and payment variables
3. **Integration:** aggregated item, payment and review records to one row per order **before** joining them, and joined products and sellers at item level. Every join was validated with row-count and key checks.
4. **SQL:** rebuilt the order-level summary in SQLite (CTEs + `LEFT JOIN`). It matches the pandas ABT on every compared field for all 25,000 orders. I also showed the row multiplication that happens without aggregation.
5. **Modeling:** logistic regression compared with an "always not negative" baseline, using a stratified 60/20/20 split. The threshold was chosen on validation data to respect the 10% follow-up capacity.

## Key results (test set)

| Metric | Baseline | Logistic regression (threshold 0.15) |
|---|---|---|
| ROC AUC | 0.500 | 0.656 |
| Orders flagged | 0% | 7.3% |
| Precision | – | 0.263 (2.9× the 9.2% base rate) |
| Recall | 0.000 | 0.207 |
| Accuracy | 0.908 | 0.873 |

Longer delivery times and orders with several items or sellers are the factors most associated with negative reviews. These are associations, not causes. The full interpretation, limitations, fairness check and recommendations are in the notebook.

## Repository layout

| Path | Content |
|---|---|
| `notebooks/olist_negative_review_risk.ipynb` | The full report: code, outputs and written analysis |
| `reports/olist_negative_review_risk.html` | HTML copy of the notebook |
| `data/` | Raw Olist CSV files (see `data/README.md` for the grain and keys of each table) |
| `outputs/olist_final_abt.csv` | Final ABT: one row per order, 25,000 rows × 38 columns |
| `outputs/olist_data_dictionary.csv` | Data dictionary: one row per ABT column |
| `outputs/olist_model_*.csv`, `outputs/olist_threshold_comparison.csv`, `outputs/olist_subgroup_metrics.csv` | Model row filter, metrics, coefficients and subgroup results |
| `outputs/olist_confusion_matrix_roc.png` | Test confusion matrix and ROC curve |
| `outputs/sql_results/` | Saved SQL query results |
| `requirements.txt` | Python dependencies |

## How to reproduce

```bash
python -m pip install -r requirements.txt
```

Open `notebooks/olist_negative_review_risk.ipynb` and choose **Restart & Run All**. In GitHub Codespaces, run the `pip install` command above first, because packages are not pre-installed.

No database credentials or `.env` file are needed, because the SQL runs in an in-memory SQLite database. All files in `outputs/` are re-created by the notebook.

## Data

The data is a curated 25,000-order extract of the public Olist Brazilian E-Commerce dataset (orders from October 2016 to October 2018), released by Olist for non-commercial use. The ABT keeps only state-level customer location and no person identifier or review text.
