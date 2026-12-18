# What Drives the Price of a Car?

### Predictive Modeling and Commercial Insights into the US Used-Vehicle Market

**UC Berkeley — Machine Learning and Artificial Intelligence**

**Practical Application II — Required Assignment 11.1**

Author: Maria Vinogradova

---

## 1. Project Overview

This project investigates the characteristics associated with
used-vehicle listed prices in the United States and develops
a machine learning model to support dealership pricing
and inventory decisions.

The analysis combines business understanding, statistical
exploration, feature engineering, regression modeling,
and commercial recommendations.

A particular focus is placed on identifying distinct
pricing patterns across recent, older ordinary, and
potential classic vehicles.

## 2. Executive Summary

The original dataset contains 426,880 vehicle listings.
Following data cleaning and conservative deduplication,
258,624 observations are retained.

The selected model combines Ridge regression, logarithmic
target transformation, nonlinear numerical features,
detailed vehicle-model information, and segment-specific
interactions.

### Final Model Performance

| Metric | Result |
|---|---:|
| Test MAE | $4,489 |
| Test RMSE | $8,611 |
| Test R-squared | 0.649 |
| Cross-validated MAE reduction vs. reference model | 54.52% |
| Cross-validated MAE reduction vs. baseline Ridge | 33.05% |

Business-driven feature engineering delivers substantially
greater predictive improvements than changing the
regression algorithm alone.

The results support the use of differentiated pricing
strategies across vehicle market segments.

The model is intended as a commercial decision-support
tool rather than an autonomous valuation system.

## 3. Dataset and Market Coverage

### 3.1. Data Source

The analysis uses the educational used-vehicle dataset
provided as part of the UC Berkeley practical assignment,
apparently derived from the Craigslist vehicle listings
dataset published by Austin Reese on Kaggle.

Original dataset:
[Used Cars Dataset — Austin Reese, Kaggle](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)

| Dataset Characteristic | Description |
|---|---|
| Original source | Craigslist vehicle advertisements |
| Geographic market | United States |
| Geographic coverage | 51 state-level categories, including Washington, DC |
| Regional coverage | 404 recorded advertising regions |
| Original observations | 426,880 |
| Original variables | 18 |
| Prepared observations | 258,624 |
| Validation groups | 219,082 |
| Data retention | 60.58% |
| Recorded model-year range | 1900–2022, before cleaning |
| Currency | US dollars (USD) |
| Mileage unit | Miles (assumed) |
| Target variable | Listed vehicle price |

### 3.2. Market Representativeness

The dataset represents online vehicle advertisements
rather than the entire US used-vehicle market.

It includes passenger cars, SUVs, pickups, trucks,
potential collectible vehicles, and some heavy
commercial vehicles.

The dataset contains historical asking prices rather
than confirmed transaction prices.

The exact collection period and version of the original
source have not been independently established.

The findings should not be directly generalized to
current market conditions, other geographic markets,
or actual consumer purchasing behavior without
additional validation.

## 4. Key Findings

### 4.1. Distinct Vehicle Market Segments

Three provisional commercial segments exhibit
different pricing patterns.

| Market Segment | Model Years | Prepared Observations | Median Listed Price |
|---|---|---:|---:|
| Potential classic | Before 1990 | 11,638 | $10,578 |
| Older ordinary | 1990–2010 | 100,372 | $5,999 |
| Recent | 2011 onward | 145,916 | $17,981 |

An additional 698 observations have unknown model years.

Newer vehicles generally exhibit higher prices within
the ordinary used-car market.

Among potential classic vehicles, the direction of
this association reverses, potentially reflecting
collectible value, scarcity, and historical significance.

These underlying economic mechanisms are plausible
explanations rather than empirically established causes.

### 4.2. Segment-Specific Price Relationships

| Spearman Correlation | Potential Classic | Older Ordinary | Recent |
|---|---:|---:|---:|
| Model year vs. price | -0.304 | 0.249 | 0.545 |
| Mileage vs. price | -0.326 | -0.307 | -0.501 |

These exploratory results support the investigation
of nonlinear relationships and segment-specific
regression models.

The reported correlations are based on the exploratory
dataset before final deduplication.

### 4.3. Predictive Contribution of Feature Engineering

| Model Configuration | Cross-Validated MAE |
|---|---:|
| Median reference model | $9,949 |
| Baseline Ridge regression | $6,759 |
| Nonlinear numerical features | $6,008 |
| Detailed vehicle-model information | $5,246 |
| Market segmentation and interactions | $5,010 |
| Ridge with logarithmic target | $4,525 |

Nonlinear numerical features and detailed vehicle-model
information provide substantial predictive improvements.

Market segmentation and numerical interactions reduce
MAE by an additional 4.50% relative to the preceding
feature configuration.

The logarithmic target transformation provides a
further 9.68% reduction in MAE.

The individual contributions of segment membership
and interaction features have not been isolated.

### 4.4. Commercial Price Associations

Multiple regression reveals that several price
relationships differ substantially from unadjusted
descriptive comparisons.

Selected model-based conditional differences include:

| Vehicle Characteristic Comparison | Predicted Relative Difference |
|---|---:|
| Like new vs. fair condition | +122.50% |
| Diesel vs. gasoline | +78.44% |
| Clean vs. salvage title | +34.42% |
| Excellent vs. good condition | +20.18% |
| Clean vs. rebuilt title | +17.13% |
| Four-wheel vs. front-wheel drive | +11.38% |
| Pickup vs. sedan | +8.37% |
| SUV vs. sedan | +1.10% |
| Automatic vs. manual | -7.58% |

These estimates represent conditional predictive
associations, holding other model inputs constant.

They should not be interpreted as causal effects,
universal price premiums, or independent measures
of feature importance.

Strictly, the percentage contrasts apply to predicted
price plus one dollar because of the logarithmic
target transformation.

### 4.5. Prediction Reliability Across Market Segments

| Market Segment | Test MAE | MAE / Median Price | Test R-squared |
|---|---:|---:|---:|
| Recent | $5,273 | 29.46% | 0.63 |
| Older ordinary | $2,809 | 46.83% | 0.43 |
| Potential classic | $8,814 | 73.51% | 0.14 |

The model performs best for recent vehicles in
relative terms.

Potential classic vehicles exhibit substantially
lower predictive performance, supporting the need
for additional valuation information and specialist
expertise.

### 4.6. Prediction Reliability Across Price Ranges

| Actual Price Range | MAE | MAE / Median Price |
|---|---:|---:|
| Below $5,000 | $2,882 | 82.57% |
| $5,000–10,000 | $1,865 | 24.88% |
| $10,000–20,000 | $3,249 | 21.80% |
| $20,000–40,000 | $6,740 | 24.12% |
| Above $40,000 | $18,939 | 37.88% |

The model tends to overestimate inexpensive vehicles
and underestimate expensive vehicles when evaluated
across actual price ranges.

Vehicles priced between $5,000 and $40,000 exhibit
comparatively lower relative prediction errors.

These findings are diagnostic and should not be
directly applied as price correction rules.

## 5. Business Recommendations

### 5.1. Adopt Segment-Specific Valuation Strategies

| Market Segment | Recommended Approach |
|---|---|
| Recent vehicles | Use model-assisted pricing benchmarks, supported by current comparable vehicles and human review. |
| Older ordinary vehicles | Focus on affordability, remaining utility, verified condition, and expected repair costs. |
| Potential classic vehicles | Apply specialist valuation incorporating rarity, originality, restoration quality, and documented vehicle history. |

### 5.2. Prioritize Reliable Vehicle Information

Systematically collect and validate:

- Manufacturer, model, and trim.
- Model year and verified mileage.
- Mechanical and cosmetic condition.
- Vehicle type and technical configuration.
- Legal title status.
- Service, accident, and ownership history.

### 5.3. Use Adjusted Price Comparisons

Avoid assuming that unadjusted price differences
represent independent contributions of individual
vehicle characteristics.

Use multivariate model estimates alongside comparable
vehicle information to support pricing decisions.

### 5.4. Integrate Profitability and Demand Information

Combine predicted prices with additional commercial
information, including:

- Vehicle acquisition costs.
- Reconditioning and maintenance costs.
- Expected inventory turnover.
- Local customer demand.
- Historical transaction prices.
- Expected profit margins.

Higher listed prices do not necessarily imply
higher profitability or stronger consumer demand.

Inventory acquisition decisions should therefore
not be based exclusively on predicted listed prices.

### 5.5. Maintain Human Oversight

Use the model for preliminary valuation and pricing
consistency checks rather than autonomous pricing.

Specialist review is particularly important for
classic vehicles, incomplete vehicle descriptions,
and unusually inexpensive or expensive vehicles.

## 6. Methodology

The project follows all six phases of the CRISP-DM
framework:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

### Technical Approach

- Exploratory statistical analysis and visualization.
- Data quality and missingness assessment.
- Numerical and categorical data cleaning.
- Conservative VIN-based deduplication.
- Vehicle-level validation grouping.
- Group-based training and test splitting.
- Reusable preprocessing pipelines.
- Numerical and categorical feature engineering.
- Linear, Ridge, and Lasso regression.
- Five-fold group-based cross-validation.
- Hyperparameter optimization using grid search.
- Logarithmic target transformation.
- Segment-level performance evaluation.
- Residual analysis.
- Regression coefficient interpretation.

### Selected Model

Ridge regression with alpha = 1, logarithmic target
transformation, nonlinear numerical features,
detailed vehicle-model information, market
segmentation, and segment-specific numerical
interaction features.

MAE is selected as the primary evaluation metric
because it expresses prediction errors in
commercially interpretable monetary units.

## 7. Model Generalization

| Metric | Training | Cross-Validation | Test |
|---|---:|---:|---:|
| MAE | $4,311 | $4,525 | $4,489 |
| RMSE | $8,270 | $8,660 | $8,611 |
| R-squared | 0.675 | 0.644 | 0.649 |

The dataset is divided into:

- Training: 206,962 observations.
- Test: 51,662 observations.

No overlap exists between the constructed training
and test validation groups.

Learned preprocessing transformations are fitted
within the training folds during cross-validation.

Test performance remains consistent with
cross-validation performance.

Initial exploratory analysis used the full dataset,
which limits the independence of the final test
evaluation from earlier analytical decisions.

## 8. Project Notebook

[View the complete Jupyter Notebook](prompt_II.ipynb)

The notebook contains the full methodology, Python
implementation, statistical analysis, visualizations,
research hypothesis assessment, model evaluation,
and business recommendations.

## 9. Reproducibility

### 9.1. Dataset

The dataset is not redistributed in this repository.

Authorized users can reproduce the analysis by placing
the original educational dataset at:

    data/vehicles.csv

### 9.2. Software Environment

The analysis was developed using the following
software environment:

| Technology | Version |
|---|---|
| Python | 3.12.10 |
| pandas | 3.1.2 |
| NumPy | 2.5.5 |
| Matplotlib | 3.11.2 |
| Seaborn | 0.13.2 |
| scikit-learn | 1.9.1 |
| Jupyter Notebook | 7.6.6 |

The principal Python dependencies are documented in
[requirements.txt](requirements.txt).

### 9.3. Execution Instructions

1. Install Python 3.12.10.
2. Create and activate a Python virtual environment.
3. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Place the original dataset in the data directory.
5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open prompt_II.ipynb and execute all cells sequentially.

A fixed random state of 42 is used for reproducible
sampling and group-based data splitting.

Exact numerical reproducibility may depend on the
operating system, hardware architecture, and versions
of indirect software dependencies.

## 10. Limitations and Future Research

### Principal Limitations

- Listed prices rather than confirmed transaction prices.
- Missing and potentially unreliable vehicle information.
- Residual repeated and non-vehicle advertisements.
- Geographic cross-posting.
- Incomplete information about collectible vehicle value.
- Systematic prediction errors at price extremes.
- Limited independence of the test set from initial
  exploratory decisions.
- Absence of temporal and external market validation.

### Future Research

- Collect actual transaction prices, inventory costs,
  turnover, profitability, and demand information.
- Improve vehicle-model and trim normalization.
- Improve identification of unique vehicles and
  individual selling occasions.
- Develop specialized classic-vehicle valuation models.
- Investigate alternative regression architectures.
- Improve prediction calibration and uncertainty
  estimation.
- Validate the model on newly collected market data.
- Evaluate the commercial impact of model-assisted
  pricing through controlled experiments.

## 11. Conclusion

The study demonstrates the value of combining business
understanding, statistical analysis, feature engineering,
and machine learning.

The selected model reduces cross-validated MAE by
54.52% relative to the reference model.

The identification of heterogeneous pricing patterns
across vehicle segments provides commercially relevant
insights and supports differentiated valuation strategies.

The proposed model provides a foundation for
human-supervised pricing decision support.

It is not a production-validated autonomous valuation
system and does not directly predict transaction
prices, consumer demand, or profitability.

---

**Author:** Maria Vinogradova

**Academic Project:** UC Berkeley — Machine Learning and Artificial Intelligence

