# Seasonal Agriculture Performance Analysis

An exploratory data analysis of 4,000 farm records across India's three cropping seasons
(**Kharif**, **Rabi** and **Zaid**), comparing yield, weather, resource use, irrigation,
pest risk and profit. Completed as the major project for the VOIS for Tech × AICTE
Data Analytics virtual internship (Edunet Foundation), Batch 1, 2026–27.

> **The data is synthetic.** It was supplied as an internship exercise dataset, not collected
> from real farms. For example, every district appears under every state: Rajkot, a district
> in Gujarat, is listed under all eight states, including Andhra Pradesh and Punjab. The findings
> describe this dataset and the methods used on it, not Indian agriculture.

## Questions

1. How does crop yield vary across Kharif, Rabi and Zaid?
2. How do rainfall and temperature differ between seasons?
3. Which crops achieve the highest yield in each season?
4. How does irrigation method affect yield and water efficiency across seasons?
5. How do revenue, cost and profit vary by season?
6. Which states show the strongest seasonal yield performance?
7. Which numerical factors are most strongly associated with yield?
8. Are the seasonal yield differences statistically significant?
9. Are there outliers that change how the results should be read?

## Key findings

| | Kharif | Rabi | Zaid |
|---|---|---|---|
| Records | 1,779 | 1,627 | 594 |
| Mean yield (t/ha) | 5.63 | 5.04 | 4.64 |
| Mean profit per record (₹) | 178,915 | 87,689 | −24,805 |
| Profitable records | 57.8% | 48.9% | 35.5% |
| Mean rainfall (mm) | 852 | 436 | 299 |
| Mean temperature (°C) | 28.5 | 23.5 | 31.0 |
| Mean disease/pest risk | 54.5% | 40.5% | 38.2% |

- **Kharif performs best** on yield and profit, and also carries the highest disease/pest risk.
- **Zaid is the weakest season economically:** it loses money on average despite using the most water.
- **Seasonal yield distributions differ significantly** (Kruskal-Wallis H = 70.17, p ≈ 5.8 × 10⁻¹⁶).
  A non-parametric test was used because yield is heavily right-skewed by sugarcane.
- **Crop type dominates raw yield.** Sugarcane yields far exceed every other crop, so the notebook
  also compares seasons within each crop rather than relying only on overall averages.
- **The best irrigation method depends on the season:** drip has the highest mean yield in Kharif
  and Rabi, sprinkler in Zaid.
- **Rainfall and temperature correlate only weakly with yield** when all crops and seasons are
  pooled; water efficiency and production correlate most strongly. Correlation is not causation.
- **Regional patterns differ** from the national seasonal pattern (for example, Punjab is strongest
  in Rabi).

The notebook ends with recommendations and a list of limitations (observational data, unequal
season sizes, no year variable, imputed values).

## Method

- **Data quality:** no duplicate rows or Farm IDs. 120 missing values (48 rainfall, 40 soil
  moisture, 32 yield) are filled with the median of the same season, which is less sensitive to
  extreme values than a global mean.
- **Analysis:** grouped summaries, pivot tables and bar/box plots with pandas and matplotlib;
  Pearson correlations with yield; a Kruskal-Wallis test across seasons; an IQR outlier check
  (high sugarcane yields are flagged but deliberately kept, since they are legitimate).

## Dataset

`seasonal_agriculture_performance_dataset.csv`: 4,000 rows × 28 columns.

| Group | Columns |
|---|---|
| Identity and location | `Farm_ID`, `State` (8), `District` (10), `Crop` (8), `Season` (3), `Farm_Area_Hectares` |
| Weather and soil | `Rainfall_mm`, `Avg_Temperature_C`, `Humidity_pct`, `Sunlight_Hours_Day`, `Soil_pH`, `Soil_Moisture_pct`, `Nitrogen_kg_ha`, `Phosphorus_kg_ha`, `Potassium_kg_ha` |
| Inputs | `Irrigation_Method` (4), `Fertilizer_kg_ha`, `Pesticide_Litre_ha`, `Seed_Quality_Score`, `Water_Used_m3` |
| Outcomes | `Yield_Tonnes_Ha`, `Production_Tonnes`, `Water_Efficiency_t_per_1000m3`, `Disease_Pest_Risk_pct` |
| Economics | `Market_Price_INR_Tonne`, `Total_Cost_INR`, `Revenue_INR`, `Profit_INR` |

**Source:** provided by the VOIS for Tech × AICTE internship programme for this project.

## How to run

Requires Python 3.10 or newer.

```bash
git clone https://github.com/ApurvaanshSharma/Seasonal-Agriculture-Performance-Analysis.git
cd Seasonal-Agriculture-Performance-Analysis
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook VOIS_AICTE_Seasonal_Agriculture_Performance_Analysis_Executed.ipynb
```

The notebook expects the CSV in the same folder. It is committed with its outputs, so you can
read the results on GitHub without running it. Use *Kernel → Restart & Run All* to reproduce them.

## Files

| File | Contents |
|---|---|
| `VOIS_AICTE_Seasonal_Agriculture_Performance_Analysis_Executed.ipynb` | The analysis, with outputs |
| `seasonal_agriculture_performance_dataset.csv` | The dataset |
| `requirements.txt` | Python packages needed to rerun the notebook |
