# petra-ignjatovic-ominimo-application

My solution for the Ominimo Data Science assignment: pricing rules enforcement (Exercise 1) and claims forecasting (Exercise 2).

## Repository structure

```
README.md
requirements.txt
business-assignment/
    business_assignment.ipynb
claims-forecasting/
    01_data_preparation.ipynb
    02_exploration.ipynb
    03_modelling.ipynb
```

## Exercise 1: Business assignment

`business-assignment/business_assignment.ipynb` contains one function, `pricing_enforcement`. It groups prices into chains (for example the same product and variant with different deductibles) and fixes a chain only if the gap between prices is below 70% of the suggested gap. For each such chain it tries every price as an anchor and picks the one that changes the original prices the least. The function repeats this until nothing changes, and returns the corrected prices together with a list of changes (old price, new price, reason).

## Exercise 2: Claims forecasting

The notebooks in `claims-forecasting/` should be run in order:

1. `01_data_preparation.ipynb`: loading, checks and cleaning of the data
2. `02_exploration.ipynb`: distributions, claim rates by variable, interactions and conclusions
3. `03_modelling.ipynb`: Poisson GLM and XGBoost with cross-validated tuning, error analysis and recommendations

The target is the claim rate per year (ClaimNb / Exposure), and Exposure is used as a weight, because a policy that was active for a few weeks carries much less information than one active for a full year. XGBoost performed slightly better than the GLM on the test set, and both beat a baseline model with a constant rate.

## How to run

Tested with Python 3.12.

1. Install the packages: `pip install -r requirements.txt`
2. Download `ml_claims_forecasting.zip` from the ds-careers-ominimo repository and put `freMTPL2freq.csv` into the `claims-forecasting/` folder. The dataset is not included in this repository.
3. Run the notebooks of Exercise 2 in order. The first notebook creates `claims_clean.csv`, which the next two read.
4. The notebook of Exercise 1 is independent.
