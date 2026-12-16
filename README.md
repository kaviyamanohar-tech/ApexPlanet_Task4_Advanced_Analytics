# ApexPlanet Task 4: Advanced Analytics & Statistical Modeling

## Project Overview
This project applies advanced analytics and statistical techniques to a Superstore dataset to understand sales performance, customer behaviour, and business patterns.

## Objectives
- Perform descriptive statistical analysis.
- Conduct hypothesis testing using t-tests and chi-square tests.
- Calculate confidence intervals.
- Analyse monthly sales trends using time series analysis.
- Perform customer segmentation using K-Means clustering.
- Build and evaluate a Linear Regression model.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas and NumPy
- SciPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels

## Project Workflow

### 1. Statistical Analysis
- Descriptive statistics
- Independent t-test
- Chi-square test
- 95% confidence interval

### 2. Time Series Analysis
- Date-time conversion
- Monthly sales aggregation
- Monthly sales trend visualization
- 3-month moving average
- Time series decomposition

### 3. Customer Segmentation
- Customer-level data aggregation
- Feature scaling using StandardScaler
- Elbow Method
- K-Means clustering
- Customer profiling
- PCA visualization

### 4. Predictive Modeling
- Feature selection and one-hot encoding
- 80:20 train-test split
- Linear Regression
- Model evaluation
- Feature importance analysis

## Key Findings
- No statistically significant difference was detected in average sales between Consumer and Corporate segments.
- No statistically significant association was detected between customer segment and product category.
- K-Means identified four customer groups.
- Cluster 2 showed the highest average sales and profit.
- The Linear Regression model achieved an R² score of approximately 0.074, indicating limited predictive performance with the selected features.

## Model Evaluation
| Metric | Result |
|---|---:|
| MAE | 246.98 |
| MSE | 483571.77 |
| RMSE | 695.39 |
| R² Score | 0.074 |

## Repository Contents
- `Task4_Advanced_Analytics.ipynb` – Complete analysis and implementation.
- `Superstore_Cleaned.csv` – Cleaned dataset used for analysis (if redistribution is permitted).
- `requirements.txt` – Python libraries required.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates the practical application of statistical analysis, time series techniques, clustering, and predictive modeling to derive business insights from retail data.

## Author
Kaviya M
