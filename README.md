# Tata 1mg Medicine Refill and Adherence Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: Healthcare pharmacy. Primary tool: Tableau style. Dashboard font: Georgia style classic serif.

Business question: Which therapy areas refill on time and where do reminders need to start earlier?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 2,940 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 2,940 | Enough rows to compare categories and months with stable averages |
| Total order value inr | 1.51 crore INR | Overall scale of the analysed activity |
| Average order value inr | 5,126 INR | Typical value before skew is considered |
| Median order value inr | 4,814 INR | Midpoint record, useful beside the mean |
| Average days late refill | 30.2 | Operating level of the secondary driver |
| Refilled On Time rate | 60.9% | Share of records reaching the tracked outcome |
| Top category | Vitamins | Largest contributor at 22.8% of total value |
| Top segment | Caregiver Order | Largest segment at 26.5% of total value |
| Peak month | July 2025 | Highest monthly total at 14.09 lakh INR |
| Correlation, value with secondary metric | 0.40 | Direction and strength of association, not causation |
| Average rating | 4.05 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Therapy Area | Records | Total value | Outcome rate |
|---|---|---|---|
| Vitamins | 471 | 34.35 lakh INR | 70.7% |
| Skin Care | 423 | 27.03 lakh INR | 64.3% |
| Asthma Care | 466 | 26.09 lakh INR | 58.6% |
| Diabetes Care | 671 | 22.49 lakh INR | 55.6% |
| Thyroid Care | 456 | 22.01 lakh INR | 55.3% |
| Heart Care | 453 | 18.75 lakh INR | 63.4% |

## Segment summary

| Patient Segment | Records | Total value | Outcome rate |
|---|---|---|---|
| Caregiver Order | 786 | 40.01 lakh INR | 60.3% |
| Chronic Care | 764 | 38.60 lakh INR | 58.6% |
| Senior Citizen | 702 | 36.13 lakh INR | 63.1% |
| New Patient | 688 | 35.98 lakh INR | 61.8% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for order_value_inr, days_late_refill and refilled_on_time.
6. Aggregated by therapy_area to compare volume, total value, average value and outcome rate together.
7. Aggregated by patient_segment to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between order_value_inr and days_late_refill and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Georgia style classic serif on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Vitamins leads on total value

It contributes 34.35 lakh INR, which is 22.8% of the total across 2,940 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Vitamins has the strongest outcome rate

Its refilled on time rate is 70.7%, against 55.3% for Thyroid Care.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Caregiver Order is the largest segment

It accounts for 26.5% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was July 2025

Monthly value reached 14.09 lakh INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 5,126 INR and median is 4,814 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.40

Average days late refill is 30.2 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 60.9%

Average rating is 4.05 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/tata1mg_medicine_refill_tableau_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| tableau_build_notes.md | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Georgia style classic serif font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for healthcare pharmacy analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Tableau style.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this healthcare pharmacy project to answer one question: Which therapy areas refill on time and where do reminders need to start earlier?
I prepared 2,940 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Vitamins contributes 22.8% of total value, while
Vitamins reaches a 70.7% outcome rate.
I used Tableau style for the analysis layer and designed the dashboard in Georgia style classic serif
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
