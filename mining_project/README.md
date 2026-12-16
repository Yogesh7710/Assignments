# E-commerce Orders Data Mining

Data mining project on **`ecommerce_orders_clean.csv`**: 10,000 e-commerce
orders from 2,713 customers over one full year (April 2024 - April 2025),
with product, payment, channel, delivery and customer-segment attributes.

The project follows the full data mining pipeline - business understanding,
data understanding/preparation, exploratory analysis, modelling,
evaluation, and stakeholder recommendations - and answers three commercial
questions:

1. **Customer segmentation** - which customers actually carry the
   revenue, and does the CRM's own segment label reflect value?
   *(RFM features + K-means)*
2. **Early value prediction** - 30 days after a customer's first order,
   can we tell who is on a high-frequency track? *(supervised
   classification, 5 models compared, leakage-safe evaluation)*
3. **Honest negative results** - two analyses the data cannot support
   (market-basket rules and return prediction), documented with numbers
   so nobody repeats them.

## Repository layout

```
.
├── data/
│   ├── ecommerce_orders_clean.csv   # the source dataset
│   └── ecom_prepared.pkl            # written by notebook 01
├── notebooks/                       # numbered, documented analysis
│   ├── 01_preparation.ipynb         # quality verification + features
│   ├── 02_eda.ipynb                 # exploratory data analysis
│   ├── 03_segmentation.ipynb        # RFM + K-means
│   └── 04_classification.ipynb      # early VIP-track prediction + controls
├── outputs/tables/model_results.csv # 5-model comparison
├── figures/                         # all report figures (300 dpi)
├── requirements.txt
├── LICENSE
└── README.md
```

Each notebook is paired with a `.py` source (jupytext percent format)
next to the `.ipynb`, so diffs stay readable.

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/        # run 01 -> 04 in order
```

## Findings at a glance

**Data understanding.** The "clean" label was verified, not trusted:
zero missing values, zero duplicates, zero impossible values. One
artifact was found - all 10,000 timestamps share a single time-of-day -
so hour features are constants and are excluded from every model.

**Segmentation (RFM + K-means, K=4, silhouette 0.30).**

| Segment | Customers | Revenue share | Median orders | Median recency |
|---|---|---|---|---|
| Whales | 230 (8.5%) | **30.5%** | 9 | 21 d |
| Loyal Core | 900 (33%) | 41.0% | 4 | 35 d |
| Occasional | 1,032 (38%) | 25.0% | 2 | 115 d |
| Dormant | 551 (20%) | 3.5% | 1 | 181 d |

The provided `customer_segment` label is a pure function of order count
(New=1, Returning=2-4, VIP=5+): 614 "VIPs" hold 51% of revenue, but only
230 customers (the Whales) carry 30% - **the value core is less than half
the size of the label that claims to protect it.**

**Early VIP-track prediction (2,186 customers, 12.1% positive).**
Logistic regression selected by cross-validated AUC (0.732); held-out
test ROC-AUC **0.780**. At the default threshold recall is only 0.23, so
the threshold is moved to the F1-optimal 0.199 for the retention use
case: **recall 0.70 at precision 0.40**. Early order count and early
spend dominate; the practical lever is a second order within month one.

**Negative results (deliberately reported).**
- No market baskets exist (one product per order); customer-level
  category pairs max out at lift 1.11 < 1.2 - no cross-sell signal.
- Returns (5% of orders) are unpredictable from order attributes
  (CV AUC 0.47, below chance after noise).

## Reproducibility

All notebooks run top-to-bottom with the pinned `requirements.txt`.
Random seeds are fixed (`random_state=42`); segment labels, model metrics
and figures are stable across runs.

## License

Code: MIT (see `LICENSE`). The dataset was provided as project input.
