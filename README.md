# 💧 When AI Drank the Water

## Game-Theoretic Analysis of Data Center Water Stress on U.S. Aquifers

AI data centers use evaporative cooling that consumes billions of gallons. This project uses **real USGS groundwater monitoring data** + **EIA electricity data** to prove which aquifers are being depleted and applies **game theory** to find the solution.

---

## 🔑 Setup

You need two free API keys:

1. **USGS Water Data:** https://api.waterdata.usgs.gov/signup/
2. **EIA Energy Data:** https://www.eia.gov/opendata/register.php

Paste both into the first code cell of the notebook.

## Quick Start

```bash
pip install numpy pandas matplotlib seaborn statsmodels pillow
jupyter notebook WhenAI-Drank-the-Water.ipynb
```

## What It Does

| # | Analysis | Data Source |
|---|----------|-------------|
| 1 | Proves groundwater depletion acceleration post-2023 | USGS (daily, 1000s of wells) |
| 2 | Correlates electricity growth with water table decline | USGS + EIA |
| 3 | Nash Bargaining for water rights pricing | Game theory |
| 4 | Optimal DC siting by water sustainability | Multi-criteria |
| 5 | Animated map of water stress spreading | GIF |

## Methods

- **Interrupted Time Series** on groundwater depth (causal identification)
- **Nash Bargaining Solution** for bilateral water rights pricing
- **Shapley Value** for multi-user watershed allocation
- **Quadratic depletion penalty** for over-extraction externality

## Key Finding

Groundwater depletion is accelerating in states with heavy data center presence. The solution isn't banning DCs — it's **pricing water correctly** using game theory so that extraction stays within sustainable yield.

---

*Data: USGS OGC API + EIA API v2 | Code: Python | License: MIT*
