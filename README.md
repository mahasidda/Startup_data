# Startup Data — Notebook README

Repository: mahasidda/Startup_data
Notebook: Startup_data.ipynb
Source: https://github.com/mahasidda/Startup_data/blob/main/Startup_data.ipynb

## Summary
This Jupyter notebook performs an end-to-end exploratory data analysis (EDA), preprocessing, feature engineering, class balancing, and baseline modeling workflow on a synthetic startup dataset (startup_data.csv). It demonstrates common data-science steps: data loading, inspection, cleaning, encoding, visualizations, feature engineering (log transforms, profit), resampling with SMOTE, training Random Forests (including GridSearchCV), and building preprocessing + modeling pipelines.

The notebook expects a dataset with columns similar to:
- Startup Name, Industry, Funding Rounds, Funding Amount (M USD), Valuation (M USD), Revenue (M USD), Employees, Market Share (%), Profitable, Year Founded, Region, Exit Status

## Key findings & examples (from notebook outputs)
- Dataset shape: 500 rows × 12 columns
- No missing values & no duplicate rows in provided file
- Industry distribution (top categories): EdTech (74), FinTech (71), E-Commerce (70), Gaming (62), AI (62), IoT (61), Cybersecurity (51), HealthTech (49)
- Summary statistics: Valuation mean ≈ 1371.81 M USD; Revenue mean ≈ 49.32 M USD; Employees mean ≈ 2532
- Correlation: Funding Amount strongly correlated with Valuation (~0.795)
- After one-hot encoding one example: shape became (500, 520)
- Feature engineering added log-transformed numeric features (e.g., log_Funding Amount (M USD))
- SMOTE balanced multiclass target (Industry) from uneven counts to equalized class counts
- RandomForest GridSearch best params example: {'n_estimators': 300, 'max_depth': None} and example best_score ≈ 0.380

## Who is this for
- Data scientists learning EDA and preprocessing workflows
- Practitioners wanting a baseline classification pipeline for categorical targets (e.g., industry/exit status)
- Educators demonstrating SMOTE, feature engineering and model selection

## Requirements
Minimum Python packages used in the notebook (install via pip):

pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost openpyxl jupyter

- pandas, numpy — data handling
- matplotlib, seaborn — plotting
- scikit-learn — preprocessing, models, GridSearchCV, metrics
- imbalanced-learn — SMOTE
- xgboost — XGBClassifier used in pipelines
- openpyxl — reading/writing Excel files (if converting)
- jupyter / notebook or colab — run the notebook

## How to run
1. Clone the repository or download the notebook and dataset:
   git clone https://github.com/mahasidda/Startup_data.git

2. Install dependencies (see requirements above).

3. Start Jupyter and open the notebook:
   jupyter notebook Startup_data.ipynb

4. Or run in Google Colab:
   - Upload the notebook and dataset to Colab or mount Google Drive
   - Ensure you pip install missing packages at the top of the Colab runtime

5. If you only have CSV and want Excel used by the notebook:
   - The notebook contains a small cell to convert startup_data.csv to startup_data.xlsx.

## Notebook structure (high-level)
- Convert CSV to Excel (convenience)
- Load Excel and basic dataset inspection:
  - shape, info(), head(), missing values, duplicates
- Summary statistics and value counts for categorical columns
- Correlation matrix
- Data cleaning:
  - drop_duplicates()
  - fill numeric NaNs with mean
  - fill categorical NaNs with mode
  - one-hot encoding (pd.get_dummies)
- Visualizations:
  - Histograms (numeric)
  - Countplots (categorical)
  - Correlation heatmap
- Feature engineering:
  - Create profit if revenue & expenses exist
  - Apply log1p transform to positive numeric columns
  - Add logs to dataset and re-encode
- Target selection heuristics:
  - Auto-selects a categorical target using priority names (industry/status/exit status/etc.)
- Handling class imbalance:
  - Demonstrates SMOTE on the chosen target and prints before/after distributions
- Modeling:
  - Fit a RandomForestClassifier on SMOTE-resampled data and plot feature importances
  - GridSearchCV example tuning n_estimators and max_depth (scoring f1_weighted)
  - Demonstrates building a full preprocessing pipeline using ColumnTransformer + OneHotEncoder + StandardScaler and models including LogisticRegression, RandomForest, HistGradientBoosting, XGBoost
  - Example train/test split with stratification and SMOTE applied to training set
- Additional heuristics:
  - Grouping rare classes (< threshold) into "Other"
  - Multiple code blocks repeat similar steps with slight variations for demonstration

## Reproducing model training & evaluation
- Notebook demonstrates splitting X/y, preprocessing via ColumnTransformer, applying SMOTE on training set, training models, and printing performance metrics (accuracy, precision, recall, f1). To reproduce:
  - Ensure consistent seed (random_state=42 used in notebook)
  - Use the preprocessing pipeline defined in the notebook before training
  - Use stratified splits to preserve class distribution in the test set

## Suggestions & improvements
- Use consistent column names: some cells check lowercase "revenue" and "expenses" while dataset uses "Revenue (M USD)" — update to match exact column names or normalize column names at the start.
- Replace pd.get_dummies with ColumnTransformer + OneHotEncoder for more controlled preprocessing (which the later cells already demonstrate).
- For multiclass classification consider metrics beyond f1_weighted (per-class F1, confusion matrix).
- Consider dimensionality reduction or feature selection before one-hot encoding to limit explosion of features.
- When using SMOTE for multiclass, consider class-specific strategies and avoid introducing artificial samples for small classes if duplicates/overlap occur.
- Validate model stability via cross-validation and report confidence intervals for metrics.
- Consider regression tasks (valuation/revenue prediction) if target is numeric.

## Caveats and notes
- The notebook contains multiple duplicated/near-duplicate code blocks demonstrating similar operations; you may want to refactor to functions or a single consistent pipeline.
- Some cells assume specific column name casings (e.g., "revenue" vs "Revenue (M USD)"). Normalize column names early (e.g., df.columns = df.columns.str.strip().str.lower().str.replace(' ', '_')) to avoid conditional issues.
- The example best_score reported (~0.38) is a baseline — tune features, sampling strategy, and model hyperparameters to improve.
- When running in different environments (Colab vs local), ensure the correct Excel engine (openpyxl) is available.

## File & version info
- Notebook path: Startup_data.ipynb (main)
- Source URL: https://github.com/mahasidda/Startup_data/blob/main/Startup_data.ipynb
- Commit OID (from user): da3c38e889d62c62388fd38b040200ea5ba7c582

## License
- No license specified in the notebook. If you want to reuse or share, consider adding a license (MIT recommended for examples/tutorials).

## Contact / attribution
- Repository owner: mahasidda — https://github.com/mahasidda
- For questions or requested changes to this README, open an issue or edit the repository's README.md.

If you want, I can:
- Produce a concise README.md file ready to commit to the repo.
- Normalize the notebook code (fix column-name inconsistencies and consolidate duplicate cells).
- Extract a requirements.txt or environment.yml from the notebook. Which would you prefer?
