# Predicting Child Survival Through Poverty, Healthcare, and Environmental Inequality

**Authors:** Steffina Jerald and Tiya Bordia
**Course project:** CS439 – Introduction to Data Science

---

## Background

Every year, millions of children die before their fifth birthday, and many of these deaths are preventable. According to the World Health Organization, approximately 4.9 million children under five died in 2024. Whether a child survives early childhood depends heavily on where they are born: access to clean water, sanitation, vaccination, and healthcare varies enormously between and within countries.

Organizations such as UNICEF, WHO, and UN IGME have studied child mortality extensively, but information about poverty, healthcare, and environmental conditions is spread across different datasets. This project brings these sources together in one place and uses machine learning to see which factors best explain differences in child survival across countries.

## Research Question

> To what extent can poverty, healthcare access, and environmental conditions predict under-five mortality rates across countries, and which factors contribute most strongly to differences in child survival?

## Main Objectives

1. **Collect and merge** publicly available country-level data on child mortality, poverty, healthcare, and environmental conditions (World Bank Open Data, which republishes data from UNICEF, WHO, and UN IGME).
2. **Clean and explore** the data, visualizing mortality trends across years, regions, and income groups.
3. **Compare machine learning models** (linear regression, decision tree, random forest, gradient boosting) on three sets of predictors to see whether healthcare and environmental variables improve predictions beyond economic indicators alone:
   - Economic only (GDP per capita, poverty rate)
   - Economic + healthcare (health spending, measles and DPT immunization)
   - Economic + healthcare + environment and nutrition (clean water, sanitation, stunting)
4. **Evaluate fairly** by training on earlier years (2000–2014), testing on later years (2015–2022), and selecting models with time-ordered cross-validation on the training years only.
5. **Identify the most influential factors** using feature importance and permutation importance.
6. **Examine where the models struggle** by comparing error across world regions, and ask why countries with similar incomes can have very different mortality rates.
7. **Find country profiles** using K-means clustering.
8. **Discuss limitations**, including missing data, bias, multicollinearity, and why correlation does not imply causation.

## Repository Contents

| File | Description |
|---|---|
| `Child_Mortality_Prediction.ipynb` | The main notebook containing the full analysis, from data collection to conclusions. |
| `child_mortality_raw.csv` | Merged raw dataset (country-year rows, 2000–2022) downloaded from the World Bank API. Included so the notebook can run offline. |
| `README.md` | This file. |

## Data

All indicators come from the [World Bank Open Data API](https://data.worldbank.org/indicator). No API key is required.

| Variable | World Bank code | Category |
|---|---|---|
| Under-five mortality rate (**target**, deaths per 1,000 live births) | `SH.DYN.MORT` | Outcome |
| GDP per capita (current US$) | `NY.GDP.PCAP.CD` | Economic |
| Poverty headcount ratio | `SI.POV.DDAY` | Economic |
| Health expenditure per capita (current US$) | `SH.XPD.CHEX.PC.CD` | Healthcare |
| Measles immunization (% of children) | `SH.IMM.MEAS` | Healthcare |
| DPT immunization (% of children) | `SH.IMM.IDPT` | Healthcare |
| Basic drinking water services (% of population) | `SH.H2O.BASW.ZS` | Environmental |
| Basic sanitation services (% of population) | `SH.STA.BASS.ZS` | Environmental |
| Stunting prevalence (% of children under 5) | `SH.STA.STNT.ZS` | Child malnutrition |

Country region and income group classifications are also taken from the World Bank API. See each indicator's metadata page for its original provider and any indicator-specific terms. Because the World Bank revises its data, results from a fresh download may differ slightly.

## How to Run

### 1. Requirements

- Python 3.11 or 3.12 (the notebook was verified with Python 3.12)
- An internet connection for the first run, unless you use the included CSV (see below)

### 2. Get the code

```bash
git clone https://github.com/TiyaB-debug/DS-Final-Project-.git
cd DS-Final-Project-
```

### 3. Install the dependencies

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Open the notebook

```bash
jupyter notebook Child_Mortality_Prediction.ipynb
```

You can also open the notebook directly in VS Code, or upload it to Google Colab.

### 5. Run all cells

Restart the kernel and run all cells from top to bottom (in VS Code: **Run All**). Model tuning may take a few minutes.

**About the data file:** if `child_mortality_raw.csv` is in the same folder as the notebook, the notebook loads it and skips the download, so it works offline. If the file is missing, the notebook downloads everything from the World Bank API and saves a new copy. Delete the CSV if you want to re-download fresh data.

## Methodology Summary

1. **Data collection and merging:** each indicator is downloaded and merged by country and year; aggregate regions such as "World" are removed.
2. **Cleaning:** duplicates and rows without a mortality value are removed, GDP and health spending are log-transformed, and percentage variables are clipped to 0–100. Remaining missing predictor values are filled with the training-set median inside each model pipeline, so no test information leaks into training.
3. **Exploratory analysis:** trends over time, distributions, comparisons by income group and region, scatterplots, and a correlation heatmap.
4. **Modeling:** four regression models across three feature sets, with hyperparameters tuned by grid search using expanding-window, time-ordered validation. Models are chosen on validation error only, then evaluated once on the held-out later years.
5. **Metrics:** MAE (main metric), RMSE, and R², compared against a simple baseline that always predicts the training average.
6. **Interpretation:** built-in and permutation feature importance, regional error analysis, a residual analysis of countries that do better or worse than their income predicts, and K-means clustering with PCA visualization.
