# Flowchart and Pseudocode

## Flowchart

```mermaid
flowchart TD
    A[Start] --> B[Locate E Commerce Dataset.xlsx]
    B --> C[Load E Comm sheet into DataFrame]
    C --> D[Standardize inconsistent category labels]
    D --> E[Drop CustomerID column]
    E --> F[Explore class balance, missing values, and churn indicators]
    F --> G[Split features X and target y]
    G --> H[Train-test split with stratification]
    H --> I[Build preprocessing pipeline]
    I --> J[Median imputation and scaling for numeric features]
    I --> K[Most-frequent imputation and one-hot encoding for categorical features]
    J --> L[Combine preprocessing with MLPClassifier]
    K --> L
    L --> M[Train model on training data]
    M --> N[Predict classes and probabilities on test data]
    N --> O[Evaluate metrics, confusion matrix, and ROC curve]
    O --> P[Save model pipeline and test predictions]
    P --> Q{External prediction file provided?}
    Q -- Yes --> R[Load new customer data]
    R --> S[Apply same cleaning and preprocessing]
    S --> T[Generate churn predictions and probabilities]
    Q -- No --> U[Run sample inference from existing rows]
    T --> V[Display results]
    U --> V
    V --> W[End]
```

## Pseudocode

```text
BEGIN

SET DATASET_FILENAME = "E Commerce Dataset.xlsx"
SET DATASET_SHEET = "E Comm"
SET EXTERNAL_PREDICTION_FILE = None

LOCATE the dataset file in the current folder or parent folders
LOAD the E Comm sheet into a DataFrame

STANDARDIZE category values:
    replace PreferredLoginDevice "Phone" with "Mobile Phone"
    replace PreferredPaymentMode "Cash on Delivery" with "COD"
    replace PreferredPaymentMode "Credit Card" with "CC"
    replace PreferedOrderCat "Mobile Phone" with "Mobile"

CREATE a cleaned copy of the dataset
DROP CustomerID from the modeling dataset

DISPLAY dataset shape, preview, class distribution, and missing values
COMPUTE selected churn indicators for quick exploratory analysis

SET target y = Churn
SET features X = all remaining columns except Churn

IDENTIFY numeric feature columns
IDENTIFY categorical feature columns

SPLIT X and y into train and test sets
    use test_size = 0.2
    use stratify = y
    use random_state = 42

BUILD numeric preprocessing pipeline:
    median imputation
    standard scaling

BUILD categorical preprocessing pipeline:
    most-frequent imputation
    one-hot encoding with unknown categories ignored

COMBINE preprocessing pipelines with ColumnTransformer

CREATE MLP classifier with:
    hidden layers = (64, 32)
    activation = relu
    solver = adam
    alpha = 0.0005
    learning rate = 0.001
    max_iter = 500
    early_stopping = True
    random_state = 42

BUILD full pipeline:
    preprocessing
    MLP classifier

FIT the pipeline using X_train and y_train

PREDICT class labels for X_test
PREDICT churn probabilities for X_test

CALCULATE accuracy
CALCULATE precision
CALCULATE recall
CALCULATE F1-score
CALCULATE ROC-AUC
DISPLAY classification report
PLOT confusion matrix
PLOT ROC curve

CREATE artifacts folder if it does not exist
SAVE trained pipeline to artifacts/mlp_churn_pipeline.joblib
SAVE test-set predictions to artifacts/test_predictions.csv

DEFINE a prediction function for new customer data
    load Excel file or accept DataFrame input
    drop Churn if present
    keep CustomerID for reporting if available
    standardize category labels
    generate predicted class and probability
    return prediction table

IF EXTERNAL_PREDICTION_FILE is provided THEN
    LOAD the new customer data
    RUN the prediction function
    DISPLAY external prediction results
ELSE
    TAKE a small sample from existing features
    RUN the prediction function
    DISPLAY sample prediction results
END IF

END
```
