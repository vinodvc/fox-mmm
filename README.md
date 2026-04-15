# Fox Corporation — Media Mix Modeling & Budget Optimization

![Python](https://img.shields.io/badge/Python-3.10-blue) ![Snowflake](https://img.shields.io/badge/Snowflake-ETL-29B5E8) ![OLS](https://img.shields.io/badge/Model-OLS%20Regression-green) ![Status](https://img.shields.io/badge/Status-Production-brightgreen)

## Overview

End-to-end Marketing Mix Model (MMM) built for Fox Corporation across 8 TV properties. The project spans the full Medallion Architecture workflow — from raw daily campaign data through a clean Gold-layer dataset to model-driven budget recommendations across a **$13.9M total media spend**.

**Key Result:** Delivered a channel ROI optimization framework recommending a 39/38/22 Network-Cable-Digital budget allocation, shifting **$2M+** toward highest-elasticity channels.

---

## Problem Statement

Fox's raw campaign data contained daily repeated entries for the same episode-week — inflating weekly metrics by **7x**. Standard regression on this data masked individual channel contributions due to multicollinearity between impressions and spend variables. The goal was to:

1. Clean and restructure data into a reliable weekly grain
2. Build a statistically sound MMM with adstock transformations
3. Simulate spend scenarios and recommend optimal budget allocation

---

## Methodology

### 1. Data Pipeline — Medallion Architecture

```
Raw (Bronze) → Cleaned (Silver) → Aggregated (Gold)
```

- **Bronze:** Raw daily records across 8 shows, multiple seasons
- **Silver:** De-duplicated at `(Show, Season, Week_Number, Episode_Number)` grain — reducing 3,143 rows to **420 unique episode-week records**
- **Gold:** Aggregated weekly spend, impressions, viewership, and revenue

### 2. Exploratory Data Analysis

- Identified 7x data inflation from duplicate daily placeholders
- Correlation heatmap revealed impressions-spend multicollinearity (r=0.76)
- Scatter analysis identified high-ROI shows (Shows 6 & 8) vs low-efficiency (Show 2)

### 3. Modeling

| Model | R² | Notes |
|---|---|---|
| Baseline OLS | 0.51 | Dominated by impressions |
| Adstock (decay=0.3) | 0.61 | Under-captures carryover |
| **Adstock (decay=0.7)** | **0.655** | **Best fit — final model** |
| Adstock + Power Saturation | 0.63 | Less stable |
| Adstock + Log Saturation | 0.58 | Reduced explanatory power |

Adstock transformation formula:
```
Adstock_t = Spend_t + decay × Adstock_{t-1}
```

### 4. Simulation

- Simulated +20% Digital spend increase across full dataset
- Projected **3.38M total incremental viewers** (~8,000/week lift)
- Confirmed Digital has lowest elasticity vs Network and Cable

### 5. Optimization

Using channel elasticity coefficients from the final model:

| Channel | Current Spend | Optimized Spend | Allocation |
|---|---|---|---|
| Network-TV | $4.4M | $5.47M | 39% |
| Cable-TV | $4.4M | $5.30M | 38% |
| Digital | $5.1M | $3.10M | 22% |

---

## Results

- **R² = 0.655** on adstock-only model
- **$2M+ spend reallocation** recommended toward higher-elasticity channels
- **3.38M incremental viewers** projected from Digital simulation
- Clear evidence Network and Cable generate highest viewership lift per dollar

---

## Tech Stack

| Component | Tool |
|---|---|
| Language | Python 3.10 |
| Data Processing | Pandas, NumPy |
| Modeling | Statsmodels (OLS), Scikit-learn |
| ETL Architecture | Medallion (Bronze/Silver/Gold) |
| Visualization | Plotly, Matplotlib |
| Data Warehouse | Snowflake |

---

## Project Structure

```
fox-mmm/
├── data/
│   ├── bronze/          # Raw daily campaign data (simulated)
│   ├── silver/          # Deduplicated weekly grain
│   └── gold/            # Final aggregated modeling dataset
├── notebooks/
│   ├── 01_eda.ipynb     # Exploratory data analysis
│   ├── 02_modeling.ipynb # OLS + adstock modeling
│   └── 03_optimization.ipynb # Simulation & budget optimization
├── src/
│   ├── etl.py           # Medallion architecture pipeline
│   ├── adstock.py       # Adstock transformation functions
│   ├── model.py         # OLS regression wrapper
│   └── optimizer.py     # Budget optimization framework
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/vinodvc/fox-mmm
cd fox-mmm
pip install -r requirements.txt

# Run ETL pipeline
python src/etl.py

# Run modeling notebook
jupyter notebook notebooks/02_modeling.ipynb
```

---

## Author

**Vinod Kunapuli** — Data Scientist  
[LinkedIn](https://www.linkedin.com/in/vc55) | [GitHub](https://github.com/vinodvc)
