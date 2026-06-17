# E-Commerce Customer Churn Prediction with MLP

This project predicts whether an e-commerce customer is likely to churn by using a Multi-Layer Perceptron (MLP) neural network in Python. The solution uses the provided `E Commerce Dataset.xlsx` workbook and follows the mini project proposal requirements: data preprocessing, model training, evaluation, artifact saving, and inference on new customer data.

## Project Overview

The model is trained on the `E Comm` sheet from `E Commerce Dataset.xlsx`, which contains 5,630 customer records and 20 columns. The target variable is `Churn`, where:

- `1` means the customer churned
- `0` means the customer was retained

The notebook cleans the data, normalizes inconsistent categorical labels, applies preprocessing with a `ColumnTransformer`, and trains an `MLPClassifier` to predict churn probability and class labels.

## Dataset Summary

The dataset includes customer demographic, behavioral, service, and transaction features such as:

- `Tenure`
- `PreferredLoginDevice`
- `PreferredPaymentMode`
- `HourSpendOnApp`
- `PreferedOrderCat`
- `SatisfactionScore`
- `Complain`
- `OrderCount`
- `DaySinceLastOrder`
- `CashbackAmount`

`CustomerID` is removed from modeling because it is only an identifier and does not describe customer behavior.

## Modeling Approach

The notebook implements the following workflow:

1. Load the `E Comm` sheet from the Excel file.
2. Standardize inconsistent category labels:
   - `Phone` -> `Mobile Phone`
   - `Cash on Delivery` -> `COD`
   - `Credit Card` -> `CC`
   - `Mobile Phone` in `PreferedOrderCat` -> `Mobile`
3. Drop `CustomerID`.
4. Perform brief exploratory analysis for:
   - class balance
   - missing values
   - selected churn indicators
5. Split the data into training and testing sets with stratification.
6. Apply preprocessing:
   - numeric columns: median imputation + standard scaling
   - categorical columns: most-frequent imputation + one-hot encoding
7. Train an `MLPClassifier`.
8. Evaluate the model using:
   - accuracy
   - precision
   - recall
   - F1-score
   - ROC-AUC
   - confusion matrix
   - ROC curve
9. Save the trained pipeline and test predictions.
10. Demonstrate inference on sample or new customer data.

## Repo Structure

```text
churn_prediction_e_commerce/
|-- E Commerce Dataset.xlsx
|-- README.md
|-- requirements.txt
|-- docs/
|   |-- USER_MANUAL.md
|   `-- FLOWCHART_AND_PSEUDOCODE.md
`-- notebooks/
    `-- churn_prediction_mlp.ipynb
```

After the notebook runs successfully, it also creates:

```text
artifacts/
|-- mlp_churn_pipeline.joblib
`-- test_predictions.csv
```

## How to Run

### Local Jupyter

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. If you are using a virtual environment, install and register a Jupyter kernel for that environment:

   ```bash
   python -m pip install ipykernel
   python -m ipykernel install --user --name churn-venv --display-name "Python (.venv)"
   ```

3. Launch Jupyter Notebook or JupyterLab from the project folder.
4. Open `notebooks/churn_prediction_mlp.ipynb`.
5. In the notebook kernel picker, choose `Python (.venv)` or the interpreter that points to your virtual environment.
6. Run the notebook from top to bottom.

If the notebook cannot detect installed packages, it usually means the notebook is using the global Python interpreter instead of `.venv`. You can confirm the active interpreter with:

```python
import sys
print(sys.executable)
```

The output should point to your project virtual environment, for example:

```text
...churn_prediction_e_commerce\.venv\Scripts\python.exe
```

### Google Colab

1. Upload the project notebook and dataset to Colab.
2. Install dependencies in a Colab cell if needed:

   ```python
   !pip install -r requirements.txt
   ```

3. Make sure `E Commerce Dataset.xlsx` is available in the runtime or mounted drive.
4. Run the notebook cells in order.

## Expected Outputs

When the notebook finishes, you should see:

- dataset overview tables
- missing-value summary
- class distribution plot
- selected churn indicator plots
- evaluation metrics table
- classification report
- confusion matrix
- ROC curve
- saved model pipeline in `artifacts/mlp_churn_pipeline.joblib`
- saved test predictions in `artifacts/test_predictions.csv`

## Interpretation

The model outputs:

- a predicted class: churn or non-churn
- a churn probability between `0` and `1`

Customers with higher predicted probability can be prioritized for retention actions such as promotions, loyalty rewards, or service recovery.

## Additional Documentation

- Detailed usage guide: [docs/USER_MANUAL.md](docs/USER_MANUAL.md)
- Workflow flowchart and pseudocode: [docs/FLOWCHART_AND_PSEUDOCODE.md](docs/FLOWCHART_AND_PSEUDOCODE.md)
