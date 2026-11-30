# Mobile Price Regression (demo)

A short scikit-learn walkthrough of a linear regression workflow: split, fit, evaluate and plot predictions.

## Important note on the data
The notebook generates **random synthetic data** (200 rows, `numpy` seed 42) for battery power, RAM, internal memory, weight and price. It does not use a real phone dataset, so the scores below show the workflow, not a real price model.

## Workflow
1. Generate features `battery_power`, `ram`, `internal_memory`, `mobile_wt` and target `price`.
2. 80/20 train/test split.
3. Fit `LinearRegression`.
4. Evaluate with MAE, MSE and R-squared, and plot actual vs predicted prices.

## Output in the notebook
| Metric | Value |
|---|---|
| MAE | 6,942.42 |
| MSE | 62,845,818.01 |
| R-squared | -0.07 |

An R-squared near zero is expected here because the target is random and unrelated to the features.

## How to run
```bash
pip install pandas numpy scikit-learn seaborn matplotlib jupyter
jupyter notebook "Untitled77 (1).ipynb"
```

## Next step
Replace the synthetic frame with a real dataset (for example a mobile phone specifications dataset) and compare against tree-based models.
