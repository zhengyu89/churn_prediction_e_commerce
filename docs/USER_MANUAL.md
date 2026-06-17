# User Manual

This manual explains how to set up, run, retrain, and reuse the churn prediction solution.

## 1. Prerequisites

Before running the solution, make sure you have:

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab
- the provided dataset file `E Commerce Dataset.xlsx`
- the project files in the same folder structure

## 2. Project Files

The key files are:

- `notebooks/churn_prediction_mlp.ipynb`: main implementation notebook
- `E Commerce Dataset.xlsx`: input dataset
- `requirements.txt`: required Python packages
- `artifacts/`: output folder created after execution

## 3. Install Required Packages

Open a terminal in the project folder and run:

```bash
pip install -r requirements.txt
```

This installs:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `openpyxl`
- `joblib`

If you are using a virtual environment for the notebook, also install `ipykernel` so Jupyter can use that environment:

```bash
python -m pip install ipykernel
```

Then register the virtual environment as a notebook kernel:

```bash
python -m ipykernel install --user --name churn-venv --display-name "Python (.venv)"
```

## 4. Launch the Notebook

Use one of the following commands:

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Then open:

```text
notebooks/churn_prediction_mlp.ipynb
```

After opening the notebook, make sure the selected kernel is the one from your virtual environment, such as `Python (.venv)`.

If you are using VS Code:

1. click the kernel name at the top right of the notebook
2. choose `Python (.venv)` or the interpreter inside `.venv\Scripts\python.exe`
3. if needed, run `Python: Select Interpreter` from the Command Palette and choose the project virtual environment

You can confirm the active notebook interpreter with:

```python
import sys
print(sys.executable)
```

The result should point to your project virtual environment, for example:

```text
...churn_prediction_e_commerce\.venv\Scripts\python.exe
```

## 5. Run the Notebook in Order

Run the notebook cells from top to bottom.

The notebook will:

1. locate the dataset file
2. load the `E Comm` sheet
3. clean inconsistent category labels
4. perform exploratory analysis
5. split the data into training and testing sets
6. preprocess the features
7. train the MLP model
8. evaluate the model
9. save the model and predictions
10. show an inference example

## 6. Change the Dataset Path

The notebook includes configuration variables near the top:

```python
DATASET_FILENAME = "E Commerce Dataset.xlsx"
DATASET_SHEET = "E Comm"
```

If your dataset file name changes, update `DATASET_FILENAME`.

If the sheet name changes, update `DATASET_SHEET`.

The notebook automatically searches for the dataset in the current folder and parent folders, so the default setup should work in most local and Colab cases.

## 7. Retrain the Model

To retrain the model:

1. keep the dataset file in the project
2. open the notebook
3. restart the kernel
4. run all cells again

The notebook will create a fresh trained pipeline and overwrite:

- `artifacts/mlp_churn_pipeline.joblib`
- `artifacts/test_predictions.csv`

## 8. Predict Churn for New Customer Data

The notebook includes a final inference section.

### Option A: Use sample rows

By default, the notebook scores a small sample of customer rows so you can confirm the prediction flow works.

### Option B: Use your own Excel file

Prepare a new Excel file with the same feature columns used during training, except `Churn` is optional. The file should include the same column names, for example:

- `CustomerID`
- `Tenure`
- `PreferredLoginDevice`
- `CityTier`
- `WarehouseToHome`
- `PreferredPaymentMode`
- `Gender`
- `HourSpendOnApp`
- `NumberOfDeviceRegistered`
- `PreferedOrderCat`
- `SatisfactionScore`
- `MaritalStatus`
- `NumberOfAddress`
- `Complain`
- `OrderAmountHikeFromlastYear`
- `CouponUsed`
- `OrderCount`
- `DaySinceLastOrder`
- `CashbackAmount`

In the notebook, update:

```python
EXTERNAL_PREDICTION_FILE = None
```

Replace `None` with the path to your Excel file, for example:

```python
EXTERNAL_PREDICTION_FILE = PROJECT_ROOT / "new_customers.xlsx"
```

Then rerun the inference section.

The notebook will output:

- predicted churn class
- churn probability for each customer

## 9. Output Files

After a successful run, the notebook saves:

- `artifacts/mlp_churn_pipeline.joblib`: trained preprocessing and MLP pipeline
- `artifacts/test_predictions.csv`: predictions for the testing split

## 10. Troubleshooting

### Problem: `ModuleNotFoundError`

Cause:
- one or more required packages are not installed
- or the notebook is using the wrong Python interpreter instead of your virtual environment

Fix:

```bash
pip install -r requirements.txt
```

If the packages are already installed in `.venv`, make sure the notebook kernel is also using `.venv`.

Install and register the kernel if needed:

```bash
python -m pip install ipykernel
python -m ipykernel install --user --name churn-venv --display-name "Python (.venv)"
```

Then select `Python (.venv)` in the notebook kernel picker.

### Problem: `FileNotFoundError` for the dataset

Cause:
- the Excel file is missing or the file name does not match

Fix:

- make sure `E Commerce Dataset.xlsx` exists in the project
- check the value of `DATASET_FILENAME`

### Problem: wrong sheet name

Cause:
- the notebook expects the sheet `E Comm`

Fix:

- confirm the workbook contains `E Comm`
- update `DATASET_SHEET` if the sheet name was changed

### Problem: prediction file has different columns

Cause:
- the new data does not match the training feature names

Fix:

- make sure the new file uses the same feature columns as the training dataset
- keep the same spelling, including `PreferedOrderCat`

### Problem: notebook cells fail after editing earlier cells

Cause:
- variables may be out of sync

Fix:

1. restart the kernel
2. run all cells again in order

## 11. Recommended Submission Use

For presentation or submission:

1. run the notebook completely
2. capture the model metrics and plots
3. include the README, user manual, and flowchart file
4. keep the dataset in the project folder for reproducibility
