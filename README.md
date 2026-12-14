# Telecom Customer Churn: Data Science Project

A notebook-based analysis of telecom customer churn, covering exploratory data analysis, churn-risk modeling, model evaluation, customer targeting, and campaign profitability under explicit business assumptions.

## Project contents

- `Pa2rickBanda.ipynb` — analysis and modeling workflow.
- PNG files — exported charts from the analysis, including exploratory plots, model diagnostics, feature importance, threshold evaluation, and profit scenarios.

## Data

The source data is not included in this repository. The notebook expects a prepared CSV file named `telecom_clean.csv` in its working directory. Obtain and use the data only where you have permission to do so; do not commit customer-level or otherwise restricted data to the repository.

## Run the notebook

1. Use Python 3.9 or newer.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Place `telecom_clean.csv` beside the notebook, then open and run `Pa2rickBanda.ipynb` in Jupyter or Google Colab. Update the data-loading cell if your file is stored elsewhere.

The notebook also explores campaign economics using adjustable assumptions (including base churn rate, customer volume, contact cost, offer cost, take-up, and customer value). These are scenario inputs, not guaranteed business outcomes.

## Dependencies

See [`requirements.txt`](requirements.txt).
