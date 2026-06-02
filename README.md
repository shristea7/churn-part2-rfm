# Part 2: RFM Segmentation & Retention Strategy

D2C Customer Churn Capstone — 20 Marks

## Overview

This repository builds RFM-based customer segments enriched with behavioural signals (support tickets, return rate, web activity, discount usage, loyalty tier) and recommends targeted retention actions for each segment.

## Repository Structure

```
part2/
├── rfm_segmentation.ipynb    # Full segmentation notebook
├── segments.csv              # All 2400 customers with segment and feature columns
├── retention_strategy.md     # Per-segment retention actions and budget plan
├── manual_review_cases.md    # 10 ambiguous customer cases with reasoning
├── requirements.txt          # Python dependencies
├── data/                     # Place all 7 CSV files here (see Data Setup)
└── charts/                   # Auto-generated segment charts
```

## Data Setup

Download the dataset from the Google Drive link provided in the assignment and place all CSV files inside the `data/` folder:

```
https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0?usp=sharing
```

## Setup & Run

```bash
pip install -r requirements.txt
jupyter notebook rfm_segmentation.ipynb
```

Run all cells top to bottom. `segments.csv` and charts are generated automatically.

## Segments

| Segment | Count | Churn Rate | Avg Spend |
|---------|-------|------------|-----------|
| Champions | 378 | 12.4% | ₹5,331 |
| Loyal Customers | 416 | 22.4% | ₹2,769 |
| At-Risk | 447 | 75.8% | ₹3,884 |
| Discount Sensitive | 114 | 70.2% | ₹1,496 |
| Dormant | 442 | 85.3% | ₹1,082 |
| New Customers | 384 | 23.4% | ₹812 |
| Needs Attention | 217 | 46.1% | ₹1,127 |

## Non-RFM Signals Used

- Support ticket count and sentiment score (support_tickets.csv)
- Return/refund rate (orders.csv)
- Avg discount usage (orders.csv)
- Web sessions and abandoned carts (web_events_snapshot.csv)
- Loyalty tier (customers.csv)
