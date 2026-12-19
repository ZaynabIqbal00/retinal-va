# retinal-va: visual acuity group prediction in wet AMD
Machine Learning Lab project, Bahria University, Islamabad.

## Task
Predict the visual acuity group (0-35, 36-52, 53-69, 70+) of eyes with wet AMD from retinal OCT biomarkers and demographics.

## Data
Longitudinal AMD dataset (AMD_longitudinal_MEH_v4.csv): 169,716 rows; 115,332 after removing missing values, from 3,212 patient IDs. The dataset is not included in this repo.

## Method
- Split by patient ID (no ID overlap between train and test)
- 5-fold patient-grouped cross-validation
- Models: majority baseline, Logistic Regression, Random Forest, KNN, Naive Bayes, Decision Tree
- Metric: macro-F1

## Results

Cross-validation on the training set (macro-F1):

| Model | Macro-F1 |
|---|---|
| Majority baseline | 0.16 |
| Logistic Regression | 0.45 |
| Random Forest | 0.44 |
| Decision Tree | 0.455 |

Held-out test set: macro-F1 0.468. This is modest but well above the baseline, and the middle acuity groups are the hardest to separate.

## Run
Open `retinal.ipynb` in Colab and upload the dataset.
