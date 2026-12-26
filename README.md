# Customer Segmentation System
### RFM Analysis · Rule-Based Segmentation · Segment Profiling

> A consulting-grade customer analytics pipeline that transforms raw e-commerce transaction data into actionable business intelligence — built on real UK retail data.

---

## Business Problem

Most retail and e-commerce businesses treat all customers the same. They send the same promotions, the same emails, the same offers — to Champions who bought two weeks ago and to customers who haven't purchased in six months.

This project replaces that one-size-fits-all approach with a **data-driven segmentation system** that answers three questions:

1. **Who are my best customers, and what makes them different?**
2. **Which customers are slipping away, and how do I win them back?**
3. **Which new customers look like my best ones, and how do I find more of them?**

---

## Results

### RFM Segmentation — Online Retail Dataset (541,909 transactions · 4,338 customers)

| Segment | Customers | Revenue Share | Avg Recency | Avg Frequency |
|---|---|---|---|---|
| **Champions** | 1,254 (29%) | ~71% | ~14 days | ~9 orders |
| Loyal Customers | 596 (14%) | ~14% | ~90 days | ~5 orders |
| At Risk | 609 (14%) | ~8% | ~171 days | ~2 orders |
| Lost | 1,879 (43%) | ~8% | ~120 days | ~1 order |

### Key Business Insight

**29% of customers generate ~71% of revenue.**

This is the Pareto Principle in action. Champions last purchased about 14 days ago on average and placed about 9 orders over the year. Targeting them with VIP programs, early access, and personalized outreach has a direct, outsized impact on revenue.

**At-Risk customers are worth a targeted, low-cost test.**

These 609 customers already know the brand but last bought about 171 days ago on average. They spent about £1,140 each, against about £2,050 across all customers, so any reactivation discount should be sized to that. Whether it pays back is not measured here.

![Segment Analysis](notebooks/results/plots/segment_analysis.png)

---

## Pipeline Architecture

```
Raw Data (Online_Retail.xlsx)
        │
        ▼
[ Data Cleaning ]
  Remove cancellations (Invoice starts with 'C')
  Drop missing Customer IDs
  Remove negative quantities and prices
  Compute line-level spend = Quantity × Price
        │
        ▼
[ RFM Computation ]
  Recency   = days since last purchase
  Frequency = unique invoice count
  Monetary  = total revenue per customer
        │
        ▼
[ RFM Scoring ]
  Quintile scoring (1–5) per metric
  Recency reversed: lower recency = higher score
  Segment labels: Champions · Loyal · At Risk · Lost
        │
        ▼
[ Visualization ]
  Customer volume vs. revenue contribution per segment
```

---

## RFM Methodology

**Snapshot date** = max(InvoiceDate) + 1 day

| Metric | Definition | Scoring |
|---|---|---|
| Recency | Days since last purchase | Lower = better → Score 5→1 |
| Frequency | Unique invoices | Higher = better → Score 1→5 |
| Monetary | Total spend (£) | Higher = better → Score 1→5 |

**Segment Logic**

```python
if r >= 4 and (f >= 4 or m >= 4): → Champions
elif f >= 4:                       → Loyal Customers
elif r <= 2 and (f >= 3 or m >= 3):→ At Risk
else:                              → Lost
```

---

## Actionable Recommendations

| Segment | Strategy |
|---|---|
| **Champions** | VIP loyalty program. Early product access. Personalized thank-you outreach. High retention ROI. |
| **Loyal Customers** | Upsell to higher-margin products. Reward consistency. Nudge toward Champion tier. |
| **At Risk** | Reactivation campaign with time-limited personalized discount. Surveys to understand churn reason. |
| **Lost** | Low-cost win-back email sequence. If no response after 2 touchpoints, deprioritize. |

---

## Dataset

[Online Retail — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)

Real UK e-commerce transactions from December 2010 to December 2011. Contains 541,909 records across invoices, products, quantities, and prices — including canceled orders, missing IDs, and negative quantities that required professional cleaning.

---

## How to Run

```bash
pip install -r requirements.txt jupyter
cd notebooks
jupyter notebook CUSTOMER_SEGMENTATION_SYSTEM.ipynb
```

Run all cells in order. The dataset is already in `notebooks/data/`. The notebook will:
   - Load and clean the dataset
   - Compute RFM metrics
   - Score and segment all customers
   - Generate and save visualizations

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data processing | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Storage | pyarrow (Parquet) |
| Environment | Jupyter / Google Colab |

---

## Future Work

- **K-Means clustering** on log-transformed RFM features with UMAP visualization to discover data-driven segments beyond rule-based scoring
- **Lookalike modeling** with XGBoost to score non-Champion customers by their probability of becoming Champions (AUC-ROC + Precision@K evaluation)
- **Promotion modeling** to quantify revenue lift from campaigns and pre-position inventory before high-demand periods
- **Cohort analysis** to track segment migration over time — which Lost customers were once Champions, and when did they leave?