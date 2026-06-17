# E-Commerce Churn Prediction MLP Deliverables Plan

## Summary
Create an assignment-ready repo centered on a runnable Jupyter notebook that trains and evaluates a Multi-Layer Perceptron churn classifier from `E Commerce Dataset.xlsx`, plus separate Markdown documentation for usage, workflow, and code explanation.

Planned deliverables:
- `notebooks/churn_prediction_mlp.ipynb`
- `README.md`
- `docs/USER_MANUAL.md`
- `docs/FLOWCHART_AND_PSEUDOCODE.md`
- `requirements.txt`

## Key Changes
### Notebook implementation
- Build a single end-to-end notebook that:
  - loads `E Commerce Dataset.xlsx` from the repo root using sheet `E Comm`
  - drops `CustomerID` from modeling
  - standardizes known categorical label inconsistencies before encoding:
    - `Phone` -> `Mobile Phone`
    - `Cash on Delivery` -> `COD`
    - `Credit Card` -> `CC`
    - `Mobile Phone` in `PreferedOrderCat` -> `Mobile`
  - performs brief EDA focused on class balance, missing values, and key churn indicators
  - splits data with `train_test_split(..., test_size=0.2, stratify=y, random_state=42)`
  - uses a `ColumnTransformer` pipeline:
    - numeric columns: median imputation + `StandardScaler`
    - categorical columns: most-frequent fallback if needed + `OneHotEncoder(handle_unknown="ignore")`
  - trains an `MLPClassifier` with fixed, assignment-friendly defaults:
    - `hidden_layer_sizes=(64, 32)`
    - `activation="relu"`
    - `solver="adam"`
    - `alpha=0.0005`
    - `learning_rate_init=0.001`
    - `max_iter=500`
    - `early_stopping=True`
    - `random_state=42`
  - evaluates with accuracy, precision, recall, F1-score, ROC-AUC, classification report, confusion matrix, and ROC curve
  - includes a final inference section that predicts churn labels and probabilities for new rows with the same feature schema
  - saves the fitted pipeline with `joblib` to `artifacts/mlp_churn_pipeline.joblib`
  - optionally exports test-set predictions to `artifacts/test_predictions.csv`

### Interfaces / inputs / outputs
- Primary input: `E Commerce Dataset.xlsx` in repo root.
- Training target: `Churn` where `1 = churn`, `0 = non-churn`.
- Inference input: a DataFrame or Excel file with the same feature columns except `Churn`.
- Runtime outputs:
  - inline notebook charts and metrics
  - trained model artifact
  - optional prediction CSV

### Documentation
- `README.md`
  - project overview
  - dataset summary
  - MLP approach and preprocessing summary
  - repo structure
  - how to run the notebook locally or in Colab
  - expected outputs and interpretation
- `docs/USER_MANUAL.md`
  - step-by-step setup
  - package installation
  - notebook execution order
  - how to change the dataset path
  - how to retrain
  - how to run prediction on new customer data
  - troubleshooting for common issues like missing packages or wrong sheet name
- `docs/FLOWCHART_AND_PSEUDOCODE.md`
  - Mermaid flowchart covering load -> clean -> preprocess -> split -> train -> evaluate -> save -> predict
  - pseudocode matching the final notebook logic, not a generic ML template

### Dependencies
- `requirements.txt` will pin only what is needed:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `openpyxl`
  - `joblib`

## Test Plan
- Verify the notebook runs top-to-bottom from a clean kernel with the provided workbook.
- Confirm it reads sheet `E Comm` and ignores `Data Dict`.
- Confirm missing numeric values are handled without crashing.
- Confirm categorical normalization reduces duplicate synonymous categories before encoding.
- Confirm the trained pipeline outputs all required metrics and both confusion matrix and ROC curve.
- Confirm the saved model can be reloaded and used for inference on sample rows.
- Confirm the manual steps exactly match the final file names and notebook flow.
- Confirm the flowchart and pseudocode mirror the implemented pipeline, metrics, and artifact-saving behavior.

## Assumptions
- Deliverables stay in English.
- Separate documentation files are preferred over a single merged README.
- The notebook should be assignment-ready and readable, not heavily tuned or benchmarked against multiple models.
- No web app, CLI app, or database is included in this scope.
- The notebook will be local-first, with a small optional note for Google Colab compatibility instead of a Colab-specific implementation.
