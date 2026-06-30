# Research Plan: Housing Affordability in the United States

**Course:** AV/DA Workshop — Day 5 Capstone
**Date:** June 2026

---

## 1. Problem Definition

Housing costs across the United States have risen to the point where affordability has become a widespread and measurable crisis — yet proving that from raw listing data is not as simple as looking at prices and drawing a conclusion. The dataset had to be cleaned of null and duplicate values, statistically tested, and translated into visualizations before the true scale of the problem became clear. Without that process, the patterns across zip codes, counties, states, and income levels that expose housing affordability as a genuine crisis would have remained buried in unstructured data.

This project addresses the problem of extracting statistically validated insights from a large, heterogeneous U.S. housing dataset by constructing a normalized relational database and applying a full analytics pipeline: from schema design and ETL, through exploratory visualization, to formal hypothesis testing.

---

## 2. Research Goal

Demonstrate the scope of housing affordability as a nationwide crisis by identifying and statistically validating the property-level and geographic factors — income, location, size, and layout — that drive listing prices using the December 2023 American Housing dataset (39,981 listings, 50 states), and prove those relationships through formal statistical testing rather than visual inspection alone.

**Sub-goals:**

- Quantify the individual contribution of bedrooms, bathrooms, and living space to price.
- Determine whether zip-code-level income and population explain price variation beyond property size.
- Detect statistically significant price differences across geographic units (zip code, city, county, state).
- Compare the pricing effect of spacious-but-sparse layouts versus compact-but-room-rich layouts.

---

## 3. Suggested New Paradigm for Data Analysis

**Proposal: Layered Geo-Economic Analysis with Normalized Relational Backing**

Rather than treating a housing CSV as a flat file and running naive regressions, this project introduces a pipeline paradigm with three layers:

1. **Normalization first** — Lift all zip-code-level geography (city, county, state, income, density, population, lat/lon) into 3NF dimension tables before any analysis. This eliminates transitive dependencies (`listing → zip → city/income`) and makes geographic aggregations join-safe.

2. **Hypothesis-driven EDA** — Every visualization is anchored to a formal null/alternative hypothesis pair rather than produced for exploratory decoration. This keeps analysis decisions defensible.

3. **Statistical gate before conclusion** — Findings are reported only after passing a formal statistical test (ANOVA, Welch's t-test, Pearson correlation with p-value). Visualization confirms; statistics decide.

This tri-layer model (normalize → hypothesize → test) is a departure from the common ad-hoc CSV-analysis approach and produces reproducible, audit-ready conclusions.

---

## 4. Investigation of the Current Dataset

**Dataset:** `American_Housing_Data_December_2023.csv`
**Source:** American Housing market listings, December 2023 snapshot
**Records:** 39,981 property listings
**Columns (14):**

| Column | Type | Description |
|--------|------|-------------|
| Zip Code | Text | 5-digit USPS postal code |
| Price | Integer | Listing price in USD |
| Beds | Integer | Number of bedrooms |
| Baths | Float | Number of bathrooms |
| Living Space | Integer | Interior sqft |
| Address | Text | Street address |
| City | Text | City name |
| State | Text | 2-letter state abbreviation |
| Zip Code Population | Integer | Resident population of zip |
| Zip Code Density | Float | Population density (per sqmi) |
| County | Text | County name |
| Median Household Income | Integer | Zip-code median income (USD) |
| Latitude / Longitude | Float | Centroid coordinates |

**Dataset characteristics found during investigation:**

- Price range spans budget homes to multi-million-dollar estates; distribution is right-skewed with luxury outliers.
- `Median Household Income` contains sparse nulls (~small fraction of zip codes).
- `Living Space` has some missing entries — handled as NULL in the schema.
- Bedrooms cluster at 3–4; bathrooms cluster at 2–3.
- Geographic coverage spans all 50 U.S. states with uneven listing density (CA, TX, FL dominate).

**3NF Schema Summary:**

```
state(state_id, name)
county(county_id, name, state_id → state)
zip_code(zip_code, city, county_id → county, population, density,
         median_household_income, latitude, longitude)
listing(listing_id, zip_code → zip_code, address, price, beds, baths,
        living_space_sqft)
```

---

## 5. New Techniques to Acquire Data Analysis Results

The following techniques were applied beyond basic summary statistics:

| Technique | Purpose | Applied To |
|-----------|---------|------------|
| 3NF Relational Decomposition | Remove transitive dependencies before analysis | All 4 tables |
| Multi-table SQL JOIN | Reconstruct full context for each listing | Master DataFrame |
| ANOVA (one-way) | Test price differences across 3+ groups | Bedrooms, States, CA Counties |
| Welch's t-test (unpaired) | Compare two non-equal-variance groups | Q8 layout comparison |
| Pearson Correlation + p-value | Quantify and test linear relationships | All numeric predictors vs price |
| 95% Confidence Intervals (t-distribution) | Bound mean-price estimates per state | Top 10 states |
| Price-Tier Segmentation | Discretize continuous price into 4 market segments | All listings |
| Seaborn Heatmap on Correlation Matrix | Visually surface multi-feature relationships | 7 numeric features |

The use of formal inferential tests (ANOVA, t-test, Pearson) on a 40K-row dataset is the critical upgrade over visual-only analysis — it replaces "looks like prices differ" with "prices differ at p < 0.001."

---

## 6. New Criteria to Define the Dataset

The following segmentation criteria were derived analytically and not present in the raw CSV:

**Price Tier** (derived column):

| Tier | Range | Market Meaning |
|------|-------|----------------|
| Budget | < $250,000 | Entry-level / rural |
| Mid-Range | $250K – $500K | Suburban standard |
| Premium | $500K – $1M | Urban/coastal move-up |
| Luxury | > $1,000,000 | High-net-worth market |

**Bedroom Group** (derived column):

- Studio/1BR, 2BR, 3BR, 4BR, 5BR+

**Layout Type** (for Q8 T-test):

- Group A: `beds < median AND baths < median AND sqft > median` (spacious, sparse)
- Group B: `beds > median AND baths > median AND sqft < median` (compact, room-rich)

These criteria enable segmentation analysis (Task 3) and the Q8 hypothesis test and are reusable criteria for future automated valuation model (AVM) feature engineering.

---

## 7. State of the Art — Current Issues in the Field

**Current practice** in real estate price modeling relies on:

- Hedonic pricing models (OLS regression on property attributes)
- Automated Valuation Models (AVMs) — Zillow Zestimate, Redfin Estimate
- Machine learning approaches: gradient boosting (XGBoost), neural networks

**Known issues in existing literature and practice:**

1. **Geographic leakage** — Many models use zip code or city as a raw categorical feature, ignoring the hierarchical structure (zip → county → state). This causes data leakage and inflated cross-validation scores.

2. **Income conflation** — Median household income is a zip-level attribute frequently omitted or used incorrectly as a listing-level predictor, inducing ecological fallacy.

3. **Outlier sensitivity** — Luxury listings ($5M+) distort mean-based statistics and regression coefficients if not capped or log-transformed.

4. **Sparse geographic coverage** — Rural zip codes have very few listings, making zip-level averages unreliable; models trained on dense markets perform poorly in rural areas.

5. **Temporal drift** — Housing prices shift rapidly; a December 2023 snapshot captures a specific rate-environment (post-Fed tightening cycle) that may not generalize.

6. **Multicollinearity** — Beds, baths, and sqft are correlated; naively including all three in a regression inflates standard errors and makes individual coefficient interpretation unreliable.

---

## 8. Existing Research — Brief Introduction to Similar Work

| Research | Approach | Key Finding |
|----------|----------|-------------|
| Sirmans, Macpherson & Zietz (2005) — *Journal of Real Estate Literature* | Meta-analysis of hedonic pricing studies | Lot size, square footage, and garage presence are the most replicated positive price predictors |
| Ngai & Tenreyro (2014) — *American Economic Review* | Seasonal/cyclical housing market model | Listing price strongly co-moves with local labor market cycles |
| Glaeser & Gyourko (2018) — *Journal of Economic Perspectives* | Supply constraints and housing affordability | Zoning regulation (a county/city-level attribute) explains more price variance than physical structure |
| Case & Shiller (1989) — *American Economic Review* | Repeat-sales price index | Prices cluster geographically and persist — neighboring zip codes show correlated price paths |
| Mullainathan & Spiess (2017) — *Journal of Economic Perspectives* | ML for economic prediction | Flexible ML methods (random forest) outperform OLS in price prediction but sacrifice interpretability |

**Issues surfaced in existing research:**

- Most studies focus on a single metro market; nationally-representative analyses are rare.
- Geographic hierarchy (zip → county → state) is seldom modeled explicitly.
- The interaction between layout configuration (beds/baths/sqft) and income context is understudied.
- Open, reproducible pipelines with normalized relational schemas are rarely published alongside analyses.

---

## 9. Proposed Ways — Improved Data Analysis and Visualization

**Analysis improvements proposed in this project:**

1. **Normalized relational backing** — All analysis joins from housing.db rather than operating on raw CSV, guaranteeing referential integrity and eliminating duplicated geographic data.

2. **Hypothesis matrix as an organizing structure** — 8 explicit H0/H1 pairs govern which tests are run and what visualizations are produced, preventing p-hacking.

3. **Multi-level geographic drill-down** — Analysis proceeds from national (state-level bar charts) → regional (county-level top-20) → local (within-CA ANOVA) rather than stopping at a single aggregation level.

4. **Segmentation before testing** — Price tiers and bedroom groups isolate sub-markets before statistical tests, reducing noise from heterogeneous groupings.

**Visualization improvements:**

- Boxplots (price vs. beds/baths) replace scatter-only views to expose median and IQR spread.
- Confidence interval error bars on state mean-price bar charts replace raw bar heights.
- Seaborn heatmap on the 7-feature correlation matrix replaces pairwise scatter plots.
- Price-tier color coding on all scatter and box plots to expose segment-level patterns.

---

## 10. Validation of Methods

**Correctness checks:**

1. **Replicate existing findings first:** Run ANOVA on the same dataset and verify that state-level differences surface with F-statistic consistent with prior results (F = 152.11, p < 0.001).
2. **Literature alignment:** Confirm Pearson r (price vs. living space) falls between r = 0.45–0.60 as reported in hedonic pricing literature for comparable datasets.
3. **3NF integrity check:** Verify no listing references a zip code absent from the zip_code table; assert zero orphaned foreign keys after ETL.
4. **Confidence interval sanity:** Confirm that 95% CIs for low-sample states (e.g., VT, WY) are wider than those for high-sample states (CA, TX, FL).
5. **T-test group size check:** Ensure both Layout Type groups (A and B) have n ≥ 30 before interpreting Welch's t-test result.

---

## 11. Biggest Contributions of This Research

1. **Formal hypothesis matrix** — 8 pre-registered H0/H1 pairs prevent post-hoc cherry-picking and make the analysis reproducible and auditable.
2. **3NF relational schema as analysis backbone** — Normalizing geographic hierarchy before analysis eliminates duplicated data and enables clean multi-level aggregation without join artifacts.
3. **Inferential statistics on a 40K-row listing dataset** — Moving beyond descriptive summaries to ANOVA, Welch's t-test, and Pearson with p-values establishes whether observed differences are real or random noise.
4. **Price-tier and layout segmentation** — Derived criteria that did not exist in the raw CSV enable sub-market comparisons that would be masked by aggregate analysis.

---

## 12. Lessons Learned from Research Experiments

- **Pearson correlation alone is insufficient:** r = 0.52 (price vs. sq ft) and r = 0.42 (price vs. income) explain less than 30% of price variance. Multi-factor models and segmentation are necessary.
- **State is a proxy, not a cause:** ANOVA confirms state-level differences (F = 152) but state boundaries are administrative, not economic. Sub-state geographic drill-down (county, zip) better captures real market boundaries.
- **Outliers matter in skewed distributions:** Luxury properties in SF/LA pull county medians upward. Reporting median is correct; price-tier segmentation provides an even fuller picture.
- **Data normalization pays off:** The 3NF SQLite schema enabled clean GROUP BY aggregation without data quality issues, confirming that schema design is analytically valuable, not just administrative.
- **Pre-registering hypotheses prevents drift:** Defining H0/H1 before running tests kept the analysis focused and prevented ad-hoc exploration from inflating false-positive risk.

---

## 13. Further Research Directions

1. **Time-series extension:** Acquire ACS data for 2018–2024 to compute year-over-year price change and identify accelerating vs. stabilizing markets.
2. **Rental affordability layer:** Merge HUD Fair Market Rent data to extend the framework to renters — a dimension absent from the current dataset.
3. **Zoning and supply constraints:** Integrate NLCD land use data or local zoning APIs to test whether supply-constrained markets have higher prices independent of income.
4. **Predictive affordability modeling:** Train a regression or gradient-boosting model on 2018–2022 data to predict 2023–2024 prices; evaluate RMSE against the baseline.
5. **Equity analysis:** Disaggregate by race/ethnicity using Census demographic data to measure the racial price gap — a dimension absent from the current dataset.
6. **Interactive public dashboard:** Deploy a Plotly Dash or Streamlit app allowing users to explore zip-code-level metrics without requiring SQL or Python knowledge.

---

## References

1. Sirmans, G. S., Macpherson, D. A., & Zietz, E. N. (2005). The composition of hedonic pricing models. *Journal of Real Estate Literature, 13*(1), 3–43.
2. Ngai, L. R., & Tenreyro, S. (2014). Hot and cold seasons in the housing market. *American Economic Review, 104*(12), 3991–4026.
3. Glaeser, E. L., & Gyourko, J. (2018). The economic implications of housing supply. *Journal of Economic Perspectives, 32*(1), 3–30.
4. Case, K. E., & Shiller, R. J. (1989). The efficiency of the market for single-family homes. *American Economic Review, 79*(1), 125–137.
5. Mullainathan, S., & Spiess, J. (2017). Machine learning: An applied econometric approach. *Journal of Economic Perspectives, 31*(2), 87–106.
6. Rohe, W. M. (2017). Tackling the housing affordability crisis. *Housing Policy Debate, 27*(3), 490–494.
7. Airgood-Obrycki, W., Hermann, A., & Wedeen, S. (2023). "The rent eats first": Rental housing unaffordability in the United States. *Housing Policy Debate, 33*(6), 1272–1292.
8. Iqbal, J., Bredthauer, J., & Decker, C. S. (2025). Determinants of housing affordability in the USA. *International Journal of Housing Markets and Analysis, 18*(1), 158–177.
9. Anacker, K. B. (2019). Introduction: Housing affordability and affordable housing. *International Journal of Housing Policy, 19*(1), 1–16.
10. Petach, L. (2022). Income stagnation and housing affordability in the United States. *Review of Social Economy, 80*(3), 359–386.
