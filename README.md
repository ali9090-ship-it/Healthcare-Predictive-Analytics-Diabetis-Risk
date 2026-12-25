# Healthcare-Predictive-Analytics-Diabetis-Risk

Estimates who may have diabetes or prediabetes and should be considered for a medical test. **Educational project, not a diagnosis tool.**

## Data
CDC BRFSS 2015 health indicators (Kaggle version): 253,680 self-reported survey responses, 21 features. After removing 24,206 duplicate rows, 229,474 were used; 15.3% are positive.

## Method
Scaled all features to 0-1, split 70/15/15, compared three models, and chose the model and screening threshold on validation data.

## Results on test data
| Model | Accuracy | Recall | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 85.0% | 15.2% | 0.807 |
| Random Forest | 85.3% | 9.6% | 0.814 |
| XGBoost | 85.5% | 17.1% | 0.818 |
| XGBoost, screening threshold | 70.4% | 79.7% | 0.818 |

Predicting "no diabetes" for everyone gives 84.7% accuracy, so recall and ROC-AUC matter more. At the screening threshold about 31.5% of flagged people are true cases.

## Feature importance
The strongest predictors were general health, BMI, age, high blood pressure and high cholesterol. These are associations, not causes.

## Fairness finding
Recall is similar for women (78.4%) and men (81.1%), but differs sharply by age: 10% for ages 18-24 compared with 85% or more for several older bands. The model should not be used to rule out diabetes in younger people.

## Privacy and ethics
- No names or ID numbers in the data; no attempt to re-identify anyone.
- Real patient data needs consent, encryption, access control and legal compliance (such as DPDP or HIPAA).
- US self-reported data may not apply to other populations.
- A clinician makes any medical decision.

## Run
Upload `diabetes_risk_colab.ipynb` to [Google Colab](https://colab.research.google.com) and choose **Runtime > Run all**.
