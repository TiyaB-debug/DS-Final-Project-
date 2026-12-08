# Predicting Child Survival

Steffina Jerald and Tiya Bordia · CS 439 final project

This notebook analyzes country-year under-five mortality and compares how well economic, healthcare, and environmental indicators predict it.

## Run the notebook

1. Clone this repository and open a terminal in the repository folder.
2. With Python 3.12, run `python -m pip install -r requirements.txt`.
3. Run `python -m jupyter notebook Child_Mortality_Prediction.ipynb`.
4. Select **Restart Kernel and Run All Cells**. Model tuning may take a few minutes.

The notebook uses the included `child_mortality_raw.csv` by default, so running the analysis requires no API key or internet connection after installation. Move the CSV out of the folder to fetch a new snapshot through the World Bank API. Updated source data can change the results.

## Data and evaluation

Each record represents one country and year. The notebook lists the World Bank indicator codes and credits the UN Inter-agency Group for Child Mortality Estimation for the mortality series. See the [World Bank dataset terms](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets) and each indicator’s metadata for attribution and usage conditions.

Models are selected through expanding-window validation within 2000–2014. The notebook evaluates the selected configurations on 2015–2022 with same-year predictors. Run all cells to generate the figures and updated conclusions.
