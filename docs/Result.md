# Results

This document summarizes the results produced by the churn prediction notebook, [churn_prediction_mlp.ipynb](d:\UTM\Y3S2\CI\Mini_Project\churn_prediction_e_commerce\notebooks\churn_prediction_mlp.ipynb).

## 1. Dataset and Preprocessing Summary

The model was trained using the `E Comm` sheet from `E Commerce Dataset.xlsx`.

- Dataset size: `5,630` rows and `20` columns
- Target variable: `Churn`
  - `0` = retained customer
  - `1` = churned customer
- `CustomerID` was removed from modeling because it is only an identifier

The notebook also standardized inconsistent categorical labels before training:

- `Phone` -> `Mobile Phone`
- `Cash on Delivery` -> `COD`
- `Credit Card` -> `CC`
- `Mobile Phone` in `PreferedOrderCat` -> `Mobile`

### Missing Values

The following columns contained missing values:

| Column | Missing Count |
|---|---:|
| `DaySinceLastOrder` | 307 |
| `OrderAmountHikeFromlastYear` | 265 |
| `Tenure` | 264 |
| `OrderCount` | 258 |
| `CouponUsed` | 256 |
| `HourSpendOnApp` | 255 |
| `WarehouseToHome` | 251 |

### Class Distribution

The dataset is imbalanced:

| Churn Class | Meaning | Percentage |
|---|---|---:|
| `0` | Retained | 83.16% |
| `1` | Churned | 16.84% |

This is why evaluation metrics such as precision, recall, F1-score, and ROC-AUC are important in addition to accuracy.

## 2. Exploratory Data Analysis Findings

The notebook compared several numerical indicators between retained and churned customers.

| Feature | Retained Mean | Churned Mean |
|---|---:|---:|
| `Tenure` | 11.50 | 3.38 |
| `SatisfactionScore` | 3.00 | 3.39 |
| `OrderCount` | 3.05 | 2.82 |
| `DaySinceLastOrder` | 4.81 | 3.24 |
| `CashbackAmount` | 180.64 | 160.37 |

### Key EDA Observations

- Churned customers had much lower average tenure than retained customers.
- Churned customers also showed lower average order count and cashback amount.
- Complaint status had a strong relationship with churn.

### Churn Rate by Complaint Status

| Complaint Status | Churn Rate |
|---|---:|
| No Complaint | 10.93% |
| Complaint | 31.67% |

Customers with complaints had a much higher churn rate than customers without complaints.

### Churn Rate by Preferred Order Category

| Preferred Order Category | Churn Rate |
|---|---:|
| Mobile | 27.40% |
| Fashion | 15.50% |
| Laptop & Accessory | 10.24% |
| Others | 7.58% |
| Grocery | 4.88% |

Among these categories, customers preferring `Mobile` had the highest churn rate.

## 3. Model Training Summary

The notebook used a Multi-Layer Perceptron classifier after preprocessing the data with a `ColumnTransformer`.

### Data Split

- Training rows: `4,504`
- Testing rows: `1,126`
- Split strategy: `80%` training, `20%` testing
- Stratified by: `Churn`
- Random state: `42`

### Feature Types

- Total modeling features: `18`
- Numeric features: `13`
- Categorical features: `5`

### MLP Training Result

- Iterations used: `67`
- Final loss: `0.058068`

## 4. Model Evaluation Results

The model was evaluated on the testing dataset.

### Performance Metrics

| Metric | Value |
|---|---:|
| Accuracy | 0.9396 |
| Precision | 0.8675 |
| Recall | 0.7579 |
| F1-Score | 0.8090 |
| ROC-AUC | 0.9749 |

These results show that the model achieved strong overall performance and very good class separation based on the ROC-AUC score.

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| `0` | 0.9521 | 0.9765 | 0.9641 | 936 |
| `1` | 0.8675 | 0.7579 | 0.8090 | 190 |

Additional averages:

| Average Type | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Macro Avg | 0.9098 | 0.8672 | 0.8866 |
| Weighted Avg | 0.9378 | 0.9396 | 0.9380 |

### Confusion Matrix

| Actual \ Predicted | 0 | 1 |
|---|---:|---:|
| `0` | 914 | 22 |
| `1` | 46 | 144 |

Interpretation:

- `914` retained customers were correctly classified
- `144` churned customers were correctly classified
- `22` retained customers were incorrectly predicted as churned
- `46` churned customers were incorrectly predicted as retained

The model is better at identifying retained customers than churned customers, but it still captures a large portion of churn cases with a recall of `0.7579`.

## 5. Sample Prediction Output

The notebook also demonstrated inference on sample rows from the test set.

Example predicted churn probabilities:

| Sample Row | Predicted Churn | Churn Probability |
|---|---:|---:|
| 1 | 0 | 0.0000 |
| 2 | 0 | 0.0118 |
| 3 | 0 | 0.0001 |
| 4 | 0 | 0.0007 |
| 5 | 0 | 0.0011 |

These example rows were predicted as non-churn, with very low churn probability scores.

## 6. Generated Artifacts

After execution, the notebook generated:

- trained model pipeline: [artifacts/mlp_churn_pipeline.joblib](d:\UTM\Y3S2\CI\Mini_Project\churn_prediction_e_commerce\artifacts\mlp_churn_pipeline.joblib)
- test prediction output: [artifacts/test_predictions.csv](d:\UTM\Y3S2\CI\Mini_Project\churn_prediction_e_commerce\artifacts\test_predictions.csv)

The test prediction file contains:

- actual churn label
- original feature values from the test set
- predicted churn label
- predicted churn probability

## 7. Overall Conclusion

The Multi-Layer Perceptron model performed well on the e-commerce churn prediction task.

Main conclusions:

- the model achieved high accuracy and ROC-AUC
- the model handled the imbalanced dataset reasonably well
- complaint status, tenure, and preferred order category showed useful churn-related patterns
- the trained model is suitable as a decision-support tool for identifying customers with high churn risk

In practice, customers with higher predicted churn probability can be targeted with retention actions such as promotions, complaint resolution, service recovery, and loyalty incentives.
