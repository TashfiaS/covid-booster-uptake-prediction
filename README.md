# COVID-19 Booster Uptake Prediction

Predicting which Canadian survey respondents had not received a COVID-19 booster (about 37% of the training set).

## Business context

Booster outreach budgets are limited, and messaging everyone the same way spends much of them on people who are already boosted. Identifying who is likely to be unboosted helps public health teams target outreach, and the link with vaccine trust suggests that messages should address trust, not only access. Missing an unboosted person means a lost chance to reach them, so the lower threshold trades some precision for higher recall.

## Approach
- Data cleaning, missing-value analysis and EDA
- k-nearest neighbours with imputation, scaling and one-hot encoding, tuned by 5-fold stratified cross-validation
- Comparison of 5- and 6-feature models, then decision threshold tuning

## Results
The 6-feature model (k = 73, distance-weighted) had a test ROC-AUC of 0.771.

| Test metric | Threshold 0.50 | Threshold 0.425 |
|---|---|---|
| Accuracy | 72.3% | 72.5% |
| Precision | 65.0% | 61.5% |
| Recall | 54.2% | 68.0% |
| F1 | 0.591 | 0.646 |

Vaccine trust was the strongest individual predictor.

## Run it

The data is not included. Put `COVID-19BehaviorData_CAN2022.csv` next to the notebook, then:

```bash
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn
jupyter notebook covid-booster-uptake-prediction.ipynb
```
