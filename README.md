# CodeAlpha Task 4: Sales Prediction Using Python

Predict product sales from advertising expenditure on TV, radio, and newspaper channels.

## Dataset
Advertising dataset (200 observations): https://github.com/UCLSPP/datasets/blob/master/data/Advertising.csv
The notebook loads the CSV automatically. If that fails, download `Advertising.csv`, upload it to Colab, and change the loading line to `pd.read_csv('/content/Advertising.csv')`.

## Workflow
Data loading, cleaning, EDA, train/test split, five regression models (Linear, Ridge, Lasso, Random Forest, Gradient Boosting), evaluation with MAE/MSE/RMSE/R², actual-vs-predicted plot, and sample sales prediction.

## Run
Open Google Colab, choose File → Upload notebook, upload `Sales_Prediction.ipynb`, then Runtime → Run all.

## Files
- `Sales_Prediction.ipynb`
- `README.md`
- `requirements.txt`

Do not report a fixed model score until you run the notebook; metrics are calculated from its test split.
