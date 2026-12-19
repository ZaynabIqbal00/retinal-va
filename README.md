# retinal-va: visual acuity group prediction in wet AMD
Machine Learning Lab project, Bahria University, Islamabad.

## Task
Predict the visual acuity group (0-35, 36-52, 53-69, 70+) of eyes with wet AMD from retinal OCT biomarkers and demographics.

## Data
AMD_longitudinal_MEH_v4.csv ([source and terms of use]). 169,716 rows; 115,332 after removing missing values, from 3,212 patient IDs. The data is not included in this repo.

## Method
- Split by patient ID (no ID overlap between train and test)
- 5-fold patient-grouped cross-validation
- Models: majority baseline, Logistic Regression, Random Forest, KNN, Naive Bayes, Decision Tree
- Metric: macro-F1

## Results (cross-validation, macro-F1)
| Model | Macro-F1 |
| Baseline | 0.16 |
| Logistic Regression | 0.45 |
| Random Forest | 0.44 |
| Decision Tree | 0.455 |
Test-set result: [from final cell]. Modest but well above baseline; the middle VA groups are the hardest.

## Run
Open `retinal.ipynb` in Colab and upload the dataset.
