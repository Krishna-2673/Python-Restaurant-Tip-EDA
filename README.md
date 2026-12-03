# Restaurant Tips — Exploratory Data Analysis (EDA)

## Overview
This project presents a comprehensive Exploratory Data Analysis (EDA) of the classic `tips` dataset using Python. The notebook examines customer dining behavior, tipping patterns, party sizes, and demographic trends across different days of the week and meal times.

## Dataset Description
The analysis uses the Seaborn `tips` dataset (244 initial rows, **243 unique records** after deduplication), containing 7 features:

| Feature | Type | Description |
| :--- | :--- | :--- |
| `total_bill` | `float64` | Total bill amount in USD ($3.07 – $50.81) |
| `tip` | `float64` | Tip amount in USD ($1.00 – $10.00) |
| `sex` | `category` | Gender of the bill payer (`Male`, `Female`) |
| `smoker` | `category` | Whether the party included smokers (`Yes`, `No`) |
| `day` | `category` | Day of the week (`Thur`, `Fri`, `Sat`, `Sun`) |
| `time` | `category` | Meal time (`Lunch`, `Dinner`) |
| `size` | `int64` | Number of guests in the party (1 – 6) |

## Project Structure & Workflow
1. **Data Loading & Inspection:** Loaded dataset via `seaborn` / `pandas` and inspected schema, data types, summary statistics, and unique categorical values.
2. **Data Cleaning:** Checked for null values (0 found) and identified/removed 1 duplicate record (`df.drop_duplicates()`).
3. **Statistical & Correlation Analysis:** Computed covariance, Pearson correlation, and Spearman rank correlation matrices, along with group-by aggregations for average bills and smoker ratios by day.
4. **Data Visualization:** Generated univariate, bivariate, and multivariate visualizations using `matplotlib` and `seaborn`:
   - **Distributions:** Histograms with KDE overlays, boxplots, and violin plots for `total_bill` and `tip`.
   - **Categorical Breakdowns:** Count plots segmented by `smoker`, `sex`, `day`, `time`, and `size`.
   - **Relationships:** Scatter plots, linear regression joint plots (`jointplot`), swarm plots, point plots, pair plots, and a correlation heatmap.

## Key Insights
- **Bill vs. Tip Correlation:** Total bill and tip amount exhibit a strong positive correlation ($r = 0.68$), indicating that tip amounts scale consistently with bill size.
- **Peak Operating Windows:** Saturday (87) and Sunday (76) generate the highest customer footfall and highest average total bills (~$20.40–$21.40), driven entirely by Dinner service. Thursday service is almost exclusively Lunch.
- **Customer Segments:** Non-smokers represent ~62% of the clientele (151 vs. 92), though smokers show greater variance in spending during weekend dinners. Male patrons account for a higher share of bills and a slightly higher average check ($20.74 vs. $18.06).
- **Group Dynamics:** Two-person tables are the dominant party size across all days, while larger parties (4–6 guests) occur most frequently on weekends.

## Tech Stack & Prerequisites
- **Python 3.x**
- **JupyterLab / Jupyter Notebook**
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
