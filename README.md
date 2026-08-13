# Venice Airbnb Pricing Analysis

Exploratory data analysis and price modelling on 8,590 Airbnb listings in Venice, Italy (data current to 2025-09-11, source: [Inside Airbnb](https://insideairbnb.com/get-the-data/)).

The analysis examines what drives Airbnb prices in Venice — location, room type, host characteristics, review activity — and tests how well those characteristics predict price using a Linear Regression baseline and a Random Forest Regressor.

**Key results:** island listings price roughly double mainland listings; entire-home listings command the highest prices; capping price at its 99th percentile to remove luxury outliers raises the Random Forest's R² from 0.17 to 0.50.

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate   # .venv\Scripts\activate on Windows
pip install -r requirements.txt
jupyter notebook venice_airbnb_pricing_analysis.ipynb
```

Run all cells top to bottom — later sections depend on the DataFrame built up by earlier ones. The notebook reads `data/venice_listings.csv` and writes a cleaned dataset to `data/venice_listings_cleaned.csv` partway through.

## Structure

1. **Setup, load, and data dictionary** — column types and expected ranges.
2. **Cleaning and logical checks** — type conversion, missing-value analysis.
3. **Univariate / bivariate EDA** — distributions, correlations, groupby analysis by neighbourhood, room type, and host response time.
4. **Feature engineering** — six derived columns (host experience, capacity group, review recency/activity bins, host-listings-count group, missing-rating flag).
5. **Cleaned dataset** — column removal, missing-value imputation, renaming/reordering; written to `data/venice_listings_cleaned.csv`.
6. **Modelling** — Linear Regression and Random Forest, evaluated before and after capping price at the 99th percentile, with feature importance and a model comparison table.
7. **Summary and recommendations** — findings translated into guidance for investors, hosts, renters, and analysts.
