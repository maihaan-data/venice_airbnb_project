# Venice Airbnb Pricing Analysis

This project explores the dynamics of Airbnb pricing in Venice, Italy, using a real-world dataset of 8,590 listings (data current to 2025-09-11, source: [Inside Airbnb])(https://insideairbnb.com/get-the-data/) covering host characteristics, property attributes, pricing, and guest reviews.

The analysis begins with a thorough data preparation process, including cleaning, type correction, and missing value handling, followed by the creation of six additional features to better capture host experience, listing capacity, activity signals, and overall data completeness. The exploratory analysis reveals several defining characteristics of the Venice market. 
- First, prices are heavily right-skewed, indicating the presence of a small number of high-end listings. 
- Second, a clear structural divide emerges between island and mainland properties, with island listings commanding roughly double the mean and median price. 
- Third, room type is a strong pricing factor with entire home/apartment having the highest average price and median price compared to other groups.
- Fourth, supply is highly concentrated, with 78% of all listings being on the island and 87.45% of listings located in just 10 neighborhoods, suggesting intense local competition and potential market saturation. 

 The modeling phase focuses on evaluating how well listing characteristics can predict prices. Two models are developed: a Multiple Linear Regression as a baseline and a Random Forest Regressor to capture more complex, non-linear relationships. A critical decision is to cap prices at the 99th percentile (~€1,344), which significantly improves model stability and performance, raising the Random Forest R² from 0.17 to 0.50 and confirming that luxury listings behave as a distinct segment rather than part of the general market. Despite these improvements, a meaningful portion of variance remains unexplained, highlighting opportunities for further feature enrichment. 

Finally, the project translates these findings into practical recommendations for investors, hosts, renters, and analysts, providing data-driven insights that support informed real-world decision-making. 

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate   # .venv\Scripts\activate on Windows
pip install -r requirements.txt
jupyter notebook venice_airbnb_pricing_analysis.ipynb
```

Run all cells top to bottom — later sections depend on the DataFrame built up by earlier ones. The notebook reads `data/venice_listings.csv` and writes a cleaned dataset to `data/venice_listings_cleaned.csv` partway through.

## Structure

1. **Setup, load, and data dictionary** - column types and expected ranges.
2. **Cleaning and logical checks** - type conversion, logical checks, missing-value analysis.
3. **Univariate / bivariate EDA** - distributions, correlations, groupby analysis by neighbourhood, room type, and host response time.
4. **Feature engineering** - six derived columns (host experience, capacity group, review recency/activity bins, host-listings-count group, missing-rating flag).
5. **Cleaned dataset** - column removal, missing-value imputation, renaming/reordering; written to `data/venice_listings_cleaned.csv`.
6. **Modelling** - Linear Regression and Random Forest, evaluated before and after capping price at the 99th percentile, with feature importance and a model comparison table.
7. **Summary and recommendations** - findings translated into recommendations for investors, hosts, renters, and analysts.
